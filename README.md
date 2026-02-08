# Discord Clone - Real-Time Communication Platform Foundation

A Next.js-based communication platform built to learn modern real-time application architecture, authentication systems, and database design patterns inspired by Discord's server and channel structure.

> **Learning Project:** Built to understand authentication flows with Clerk, database relationships with Prisma, file upload systems, and real-time application architecture. This project represents focused learning on specific technical patterns that were later applied in production projects.

---

## 📋 Overview

This project was built to gain hands-on experience with modern authentication systems, complex database relationships, and real-time communication architecture. The focus was on understanding the foundational patterns used in large-scale communication platforms before applying these concepts to production client work.

### Learning Objectives Achieved

✅ **Clerk Authentication:** Complete auth flow with sign-in, sign-up, and profile management  
✅ **Prisma ORM:** Complex relational database design with MySQL  
✅ **Database Relationships:** One-to-many and many-to-many patterns  
✅ **File Upload System:** UploadThing integration for image handling  
✅ **TypeScript:** Strict typing with Zod validation  
✅ **Modern UI Components:** Radix UI primitives with Tailwind CSS  
✅ **Form Management:** React Hook Form with validation  
✅ **Server Architecture:** Next.js 13 App Router patterns

---

## ✨ Core Concepts Implemented

### Authentication & Authorization

- **Clerk Integration:** Production-grade authentication
- **User Profiles:** Automatic profile creation on signup
- **Protected Routes:** Middleware-based route protection
- **Session Management:** Secure user sessions

### Database Architecture

- **Relational Design:** Complex multi-table relationships
- **Prisma Schema:** Type-safe database queries
- **Role-Based Access:** Admin, Moderator, Guest roles
- **Channel Types:** Text, Audio, Video distinctions

### UI/UX Patterns

- **Modal System:** Dialog-based workflows
- **File Upload:** Drag-and-drop image handling
- **Form Validation:** Zod schema validation
- **Dark Mode:** Theme switching with next-themes
- **Responsive Design:** Mobile-first layouts

---

## 🛠️ Tech Stack

### Core Framework

- **Next.js 13.4** - React framework with App Router
- **TypeScript 5.2** - Type safety throughout
- **React 18** - Latest React features

### Authentication & Database

- **Clerk** - Authentication and user management
- **Prisma** - Type-safe ORM
- **MySQL** - Relational database

### UI & Styling

- **Tailwind CSS** - Utility-first styling
- **Radix UI** - Accessible component primitives
  - Dialog, Dropdown Menu, Label, Slot
- **Lucide React** - Icon library
- **next-themes** - Dark mode support
- **shadcn/ui** - Component system

### Forms & Validation

- **React Hook Form** - Form state management
- **Zod** - Schema validation
- **@hookform/resolvers** - Zod integration

### File Management

- **UploadThing** - File upload service
- **@uploadthing/react** - React components

---

## 📁 Project Architecture

```
discord-clone/
├── app/
│   ├── (auth)/              # Authentication routes
│   │   ├── sign-in/         # Clerk sign-in
│   │   ├── sign-up/         # Clerk sign-up
│   │   ├── login/           # Custom login
│   │   ├── register/        # Custom register
│   │   └── layout.tsx       # Auth layout
│   │
│   ├── (setup)/             # Initial setup flow
│   │   └── page.tsx         # Setup page with modals
│   │
│   ├── api/
│   │   └── uploadthing/     # File upload API
│   │       ├── core.ts      # Upload configuration
│   │       └── route.ts     # API route handler
│   │
│   ├── layout.tsx           # Root layout
│   ├── globals.css          # Global styles
│   └── favicon.ico
│
├── components/
│   ├── modals/
│   │   └── initial-modals.tsx    # Server creation modal
│   │
│   ├── providers/
│   │   └── theme-provider.tsx    # Dark mode provider
│   │
│   ├── ui/                   # Shadcn/ui components
│   │   ├── button.tsx
│   │   ├── dialog.tsx
│   │   ├── dropdown-menu.tsx
│   │   ├── form.tsx
│   │   ├── input.tsx
│   │   └── label.tsx
│   │
│   ├── FileUpload.tsx        # File upload component
│   └── ModeToggle.tsx        # Theme switcher
│
├── lib/
│   ├── db.ts                 # Prisma client
│   ├── initial-profile.ts    # Profile setup
│   ├── uploadthing.ts        # Upload config
│   └── utils.ts              # Utility functions
│
├── prisma/
│   └── schema.prisma         # Database schema
│
├── middleware.ts             # Auth middleware
├── components.json           # Shadcn config
├── tailwind.config.js
└── tsconfig.json
```

---

## 🎨 Key Implementations

### 1. Clerk Authentication Flow

Integrated production-grade authentication with automatic profile creation:

```typescript
// lib/initial-profile.ts
import { currentUser, redirectToSignIn } from "@clerk/nextjs";
import { db } from "@/lib/db";

export const initialProfile = async () => {
  const user = await currentUser();

  if (!user) {
    return redirectToSignIn();
  }

  const profile = await db.profile.findUnique({
    where: {
      userId: user.id,
    },
  });

  if (profile) {
    return profile;
  }

  const newProfile = await db.profile.create({
    data: {
      userId: user.id,
      name: `${user.firstName} ${user.lastName}`,
      imageUrl: user.imageUrl,
      email: user.emailAddresses[0].emailAddress,
    },
  });

  return newProfile;
};
```

**Learning Points:**

- Clerk SDK integration
- Automatic profile creation
- Redirect handling
- User data synchronization

### 2. Complex Database Schema

Designed relational database with multiple entity types:

```prisma
// prisma/schema.prisma

model Profile {
  id       String   @id @default(uuid())
  userId   String   @unique
  name     String
  imageUrl String   @db.Text
  email    String   @db.Text

  servers  Server[]
  members  Member[]
  channels Channel[]

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Server {
  id         String  @id @default(uuid())
  name       String
  imageUrl   String  @db.Text
  inviteCode String  @db.Text

  profileId String
  profile   Profile @relation(fields: [profileId], references: [id], onDelete: Cascade)

  members  Member[]
  channels Channel[]

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([profileId])
}

enum MemberRole {
  ADMIN
  MODERATOR
  GUEST
}

model Member {
  id   String     @id @default(uuid())
  role MemberRole @default(GUEST)

  profileId String
  profile   Profile @relation(fields: [profileId], references: [id], onDelete: Cascade)

  serverId String
  server   Server  @relation(fields: [serverId], references: [id], onDelete: Cascade)

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([profileId])
  @@index([serverId])
}

enum ChannelType {
  TEXT
  AUDIO
  VIDEO
}

model Channel {
  id   String      @id @default(uuid())
  name String
  type ChannelType @default(TEXT)

  profileId String
  profile   Profile @relation(fields: [profileId], references: [id], onDelete: Cascade)

  serverId String
  server   Server  @relation(fields: [serverId], references: [id], onDelete: Cascade)

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([profileId])
  @@index([serverId])
}
```

**Learning Points:**

- One-to-many relationships
- Foreign key constraints
- Cascade deletion
- Enum types
- Database indexing
- UUID generation

### 3. File Upload System

Implemented drag-and-drop file upload with preview:

```typescript
// components/FileUpload.tsx
"use client";

import { X } from "lucide-react";
import Image from "next/image";
import { UploadDropzone } from "@/lib/uploadthing";

interface FileUploadProps {
  onChange: (url?: string) => void;
  value: string;
  endpoint: "messageFile" | "serverImage";
}

export const FileUpload = ({ onChange, value, endpoint }: FileUploadProps) => {
  const fileType = value?.split(".").pop();

  if (value && fileType !== "pdf") {
    return (
      <div className="relative h-20 w-20">
        <Image
          fill
          src={value}
          alt="Upload"
          className="rounded-full"
        />
        <button
          onClick={() => onChange("")}
          className="bg-rose-500 text-white p-1 rounded-full absolute top-0 right-0 shadow-sm"
          type="button"
        >
          <X className="h-4 w-4" />
        </button>
      </div>
    );
  }

  return (
    <UploadDropzone
      endpoint={endpoint}
      onClientUploadComplete={(res) => {
        onChange(res?.[0].fileUrl);
      }}
      onUploadError={(error: Error) => {
        console.error("Upload error:", error);
      }}
    />
  );
};
```

**Learning Points:**

- UploadThing integration
- File type handling
- Image preview
- Remove functionality
- Error handling

### 4. Form Validation with Zod

Type-safe form validation:

```typescript
// components/modals/initial-modals.tsx
import * as z from "zod";
import { zodResolver } from "@hookform/resolvers/zod";
import { useForm } from "react-hook-form";

const formSchema = z.object({
  name: z.string().min(1, {
    message: "Server name is required.",
  }),
  imageUrl: z.string().min(1, {
    message: "Server image is required.",
  }),
});

export const InitialModal = () => {
  const form = useForm({
    resolver: zodResolver(formSchema),
    defaultValues: {
      name: "",
      imageUrl: "",
    },
  });

  const isLoading = form.formState.isSubmitting;

  const onSubmit = async (values: z.infer<typeof formSchema>) => {
    // Server creation logic
    console.log(values);
  };

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)}>
        {/* Form fields */}
      </form>
    </Form>
  );
};
```

**Learning Points:**

- Zod schema definition
- React Hook Form integration
- Type inference
- Form state management
- Validation messages

### 5. Protected Route Pattern

Middleware for authentication:

```typescript
// middleware.ts
import { authMiddleware } from "@clerk/nextjs";

export default authMiddleware({
  publicRoutes: ["/api/uploadthing"],
});

export const config = {
  matcher: ["/((?!.*\\..*|_next).*)", "/", "/(api|trpc)(.*)"],
};
```

**Learning Points:**

- Clerk middleware
- Public route configuration
- Route matching patterns
- API route protection

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18.0 or higher
- MySQL database
- Clerk account ([Get one free](https://clerk.dev))
- UploadThing account ([Get one free](https://uploadthing.com))

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/yourusername/discord-clone
cd discord-clone
```

2. **Install dependencies**

```bash
npm install
```

3. **Set up environment variables**

Create `.env` file:

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/

# Database
DATABASE_URL=mysql://user:password@localhost:3306/discord_clone

# UploadThing
UPLOADTHING_SECRET=your_uploadthing_secret
UPLOADTHING_APP_ID=your_uploadthing_app_id
```

4. **Set up database**

```bash
npx prisma generate
npx prisma db push
```

5. **Run development server**

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## 🎓 What I Learned

### Technical Skills

**Authentication Patterns:**

- OAuth integration with Clerk
- Session management
- Protected routes with middleware
- User profile synchronization
- Redirect flows

**Database Design:**

- Complex relationships (one-to-many, many-to-many)
- Cascade deletion strategies
- Database indexing for performance
- Enum types for constrained values
- UUID vs auto-increment IDs

**TypeScript Patterns:**

- Zod for runtime validation
- Type inference from schemas
- Interface definitions
- Generic components
- Type-safe database queries with Prisma

**Modern React:**

- React Hook Form patterns
- Server vs Client Components
- useEffect for mounting checks
- Controlled components
- Form state management

**File Handling:**

- Third-party upload services
- File type detection
- Image preview implementation
- Upload progress handling

---

## 🔮 Concepts Applied to Production Projects

### From Discord Clone → To Client Work:

**1. Authentication Patterns**

- Discord Clone: Clerk integration
- SERC: Custom auth flows
- Madeira: Strapi authentication
- Marn Payload: Payload CMS auth

**2. Database Relationships**

- Discord Clone: Prisma with MySQL
- Madeira: Strapi relational data
- Marn Payload: PostgreSQL with Drizzle ORM

**3. File Upload Systems**

- Discord Clone: UploadThing integration
- SERC: Next.js Image optimization
- Marn Payload: S3 storage integration

**4. Form Validation**

- Discord Clone: Zod + React Hook Form
- All Production Projects: Applied these patterns consistently

**5. TypeScript**

- Discord Clone: Learning strict typing
- All Production Projects: Full TypeScript implementation

---

## 💡 Architecture Lessons

### What This Project Taught Me

**Scalable Database Design:**

- Understanding relational patterns
- Planning for growth (servers → channels → messages)
- Cascade deletion strategies
- Indexing for query performance

**Authentication Best Practices:**

- Never roll your own auth
- Use production-grade services (Clerk)
- Separate user identity from profile data
- Handle redirects gracefully

**Type Safety:**

- Zod for runtime validation
- Prisma for compile-time safety
- TypeScript interfaces throughout
- End-to-end type safety

**Component Architecture:**

- Separation of concerns (UI vs logic)
- Reusable component patterns
- Provider pattern for global state
- Modal-based workflows

---

## 🌐 Deployment Considerations

### Production Deployment Strategy

**Database:**

```bash
# Production database setup
npx prisma migrate deploy
```

**Environment Variables:**

- Clerk production keys
- Production database URL
- UploadThing production credentials

**Vercel Deployment:**

1. Connect GitHub repository
2. Add environment variables
3. Deploy with automatic Prisma migration

---

## 🐛 Technical Challenges Solved

### Challenge 1: Profile Synchronization

**Problem:** Keep Clerk user data in sync with database profile  
**Solution:** Automatic profile creation on first sign-in with `initial-profile.ts`

### Challenge 2: File Upload Integration

**Problem:** Secure file uploads without building infrastructure  
**Solution:** UploadThing service with React components

### Challenge 3: Type-Safe Forms

**Problem:** Validate form data at runtime and compile-time  
**Solution:** Zod schemas with TypeScript inference

### Challenge 4: Database Relationships

**Problem:** Model complex server/channel/member structure  
**Solution:** Prisma schema with proper foreign keys and cascade rules

---

## 📚 Technologies Deep Dive

### Why These Choices?

**Clerk over NextAuth:**

- Production-ready UI components
- Managed user management
- Built-in social auth
- Better developer experience

**Prisma over Raw SQL:**

- Type-safe queries
- Migration system
- Schema visualization
- Auto-generated types

**UploadThing over S3:**

- React components included
- No infrastructure setup
- Automatic optimization
- Free tier available

**Zod over Yup:**

- Better TypeScript integration
- Smaller bundle size
- More intuitive syntax
- Schema inference

---

## 🎯 Skills Demonstrated

### Technical Capabilities

✅ **Next.js 13 App Router** - Modern routing patterns  
✅ **TypeScript** - Strict typing throughout  
✅ **Prisma ORM** - Database management  
✅ **Clerk Auth** - Production authentication  
✅ **React Hook Form** - Complex form handling  
✅ **Zod Validation** - Schema validation  
✅ **Radix UI** - Accessible components  
✅ **Tailwind CSS** - Utility styling  
✅ **File Uploads** - Third-party integration

### Professional Skills

✅ **Architecture Planning** - Database design  
✅ **Third-Party Integration** - Clerk, UploadThing  
✅ **Type Safety** - End-to-end TypeScript  
✅ **Component Design** - Reusable patterns  
✅ **Best Practices** - Modern React patterns

---

## 👤 Author

**Ayham Mesho**  
Full-Stack Developer

- **Portfolio:** [ayhammesho.com](https://www.ayhammesho.com)
- **LinkedIn:** [linkedin.com/in/ayhammesho](https://www.linkedin.com/in/ayhammesho/)
- **GitHub:** [github.com/yourusername](https://github.com/yourusername)
- **Email:** ayham.mesho.dev@gmail.com

---

## 🙏 Acknowledgments

- **Clerk** - For excellent authentication service
- **Prisma** - For type-safe database access
- **UploadThing** - For file upload infrastructure
- **shadcn/ui** - For component system
- **Radix UI** - For accessible primitives

---

## 📄 Project Context

**Type:** Learning Project - Architecture Study  
**Focus:** Authentication, database design, real-time patterns  
**Timeline:** Built to understand complex application architecture

**What This Project Is:**

- Hands-on learning with production-grade tools
- Study of Discord's architectural patterns
- Foundation for understanding real-time applications
- Practice with modern React/Next.js patterns

**Skills Gained:**
These patterns and technologies were directly applied to:

- **SERC** (Next.js + TypeScript production site)
- **Madeira** (Authentication and database patterns)
- **Marn Payload CMS** (Advanced database relationships)

---

## 🌟 Learning Journey

**Why I Built This:**

To understand the architecture behind large-scale communication platforms before building production applications. The concepts learned here - authentication flows, complex database relationships, and file handling - became foundational knowledge for client projects.

**What I Focused On:**

- Clerk authentication integration
- Prisma database relationships
- TypeScript type safety
- Modern form patterns
- File upload systems

**Where It Led:**

The patterns learned here were immediately applicable:

- **Authentication:** Applied Clerk learnings to custom auth in later projects
- **Database Design:** Prisma patterns influenced all subsequent database work
- **TypeScript:** Strict typing became standard in production projects
- **Forms:** React Hook Form + Zod became my go-to pattern

---

**Built With:** Next.js 13, TypeScript, Prisma, Clerk, UploadThing, Tailwind CSS

**Note:** This project represents focused learning on specific technical patterns - authentication systems, database relationships, and file handling - that were later applied in production projects. The goal was understanding architecture and patterns rather than building a complete application.

---

> "I learn by building. This project taught me the patterns I use in production every day."

The authentication, database, and TypeScript patterns learned here are now standard in all my production work.
