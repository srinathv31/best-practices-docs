# React & Next.js Patterns

Best practices for building React applications with Next.js App Router.

## Table of Contents

- [1. Server vs Client Components](#1-server-vs-client-components)
- [2. App Router Patterns](#2-app-router-patterns)
- [3. Data Fetching Strategies](#3-data-fetching-strategies)
- [4. Component Organization](#4-component-organization)
- [5. Suspense and Streaming](#5-suspense-and-streaming)
- [6. Custom Hooks](#6-custom-hooks)

---

## 1. Server vs Client Components

Next.js App Router uses React Server Components by default. Components only become Client Components when you add `"use client"` at the top of the file.

**Rule of thumb**: Keep components as Server Components unless they need interactivity, hooks, or browser APIs.

### When to Use Server Components

Server Components are ideal for:
- Fetching data from databases or APIs
- Accessing backend resources directly
- Keeping sensitive logic (API keys, auth) on the server
- Reducing client-side JavaScript bundle

```tsx
// ✅ Server Component (default) - no directive needed
// Can directly access database, no client JS shipped
export default async function UserProfile({ userId }: { userId: string }) {
  const user = await db.users.findUnique({ where: { id: userId } });

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}
```

### When to Use Client Components

Add `"use client"` when your component needs:
- React hooks (`useState`, `useEffect`, `useContext`)
- Event handlers (`onClick`, `onChange`, `onSubmit`)
- Browser APIs (`window`, `localStorage`, `navigator`)
- Third-party libraries that use hooks

```tsx
// ✅ Client Component - needs useState and onClick
"use client";

import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

### Common Patterns

```tsx
// ✅ Good: Server Component fetches, passes data to Client Component
// page.tsx (Server Component)
export default async function Page() {
  const posts = await fetchPosts();

  return <PostList initialPosts={posts} />;
}

// post-list.tsx (Client Component)
"use client";

export function PostList({ initialPosts }: { initialPosts: Post[] }) {
  const [posts, setPosts] = useState(initialPosts);
  // Can now add interactivity, filters, etc.
}
```

```tsx
// ❌ Bad: Fetching data in Client Component
"use client";

export function PostList() {
  const [posts, setPosts] = useState([]);

  useEffect(() => {
    fetch("/api/posts").then(r => r.json()).then(setPosts);
  }, []);
  // Unnecessary client-side fetch, slower, exposes API
}
```

---

## 2. App Router Patterns

### Dynamic Route Segments

Use square brackets for dynamic segments in folder names.

```
app/
├── blog/
│   └── [slug]/
│       └── page.tsx      # /blog/my-post
├── users/
│   └── [id]/
│       └── page.tsx      # /users/123
└── products/
    └── [...categories]/
        └── page.tsx      # /products/a/b/c (catch-all)
```

```tsx
// ✅ Accessing dynamic params (Next.js 15+)
// Params are now promises and must be awaited
export default async function BlogPost({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const post = await getPost(slug);

  return <article>{post.content}</article>;
}
```

```tsx
// ❌ Bad: Not awaiting params (Next.js 15+)
export default async function BlogPost({
  params,
}: {
  params: { slug: string }; // Wrong type
}) {
  const post = await getPost(params.slug); // Will fail
}
```

### Route Groups

Use parentheses to organize routes without affecting the URL structure.

```
app/
├── (marketing)/
│   ├── about/page.tsx     # /about
│   └── pricing/page.tsx   # /pricing
├── (dashboard)/
│   ├── settings/page.tsx  # /settings
│   └── profile/page.tsx   # /profile
└── layout.tsx
```

Route groups are useful for:
- Applying different layouts to route subsets
- Organizing related routes logically
- Keeping the URL structure clean

### Layouts

Layouts wrap pages and preserve state during navigation.

```tsx
// ✅ Root layout (required)
// app/layout.tsx
export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <Header />
        <main>{children}</main>
        <Footer />
      </body>
    </html>
  );
}
```

```tsx
// ✅ Nested layout for dashboard routes
// app/(dashboard)/layout.tsx
export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div className="flex">
      <Sidebar />
      <div className="flex-1">{children}</div>
    </div>
  );
}
```

---

## 3. Data Fetching Strategies

### Server Actions

Server Actions run on the server and can be called from Client Components. Use them for mutations (create, update, delete).

```tsx
// ✅ Server Action definition
// actions/posts.ts
"use server";

import { revalidatePath } from "next/cache";

export async function createPost(formData: FormData) {
  const title = formData.get("title") as string;
  const content = formData.get("content") as string;

  // Validate input
  if (!title || title.length < 3) {
    return { error: "Title must be at least 3 characters" };
  }

  try {
    await db.posts.create({ data: { title, content } });
    revalidatePath("/posts");
    return { success: true };
  } catch (error) {
    return {
      error: error instanceof Error ? error.message : "Failed to create post"
    };
  }
}
```

### useActionState Hook

Use `useActionState` to handle form submissions with server actions.

```tsx
// ✅ Form with useActionState
"use client";

import { useActionState } from "react";
import { createPost } from "@/actions/posts";

export function CreatePostForm() {
  const [state, formAction, isPending] = useActionState(createPost, null);

  return (
    <form action={formAction}>
      {state?.error && (
        <div className="text-red-500">{state.error}</div>
      )}

      <input name="title" placeholder="Title" required />
      <textarea name="content" placeholder="Content" required />

      <button type="submit" disabled={isPending}>
        {isPending ? "Creating..." : "Create Post"}
      </button>
    </form>
  );
}
```

### API Routes

Use Route Handlers for REST APIs, webhooks, or when you need more control.

```tsx
// ✅ API Route with proper patterns
// app/api/posts/route.ts
import { NextResponse } from "next/server";

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  const page = parseInt(searchParams.get("page") ?? "1");

  try {
    const posts = await db.posts.findMany({
      skip: (page - 1) * 10,
      take: 10,
    });

    return NextResponse.json(posts);
  } catch (error) {
    console.error("Error fetching posts:", error);
    return NextResponse.json(
      { error: "Failed to fetch posts" },
      { status: 500 }
    );
  }
}

export async function POST(request: Request) {
  try {
    const body = await request.json();

    // Validate required fields
    if (!body.title) {
      return NextResponse.json(
        { error: "Title is required" },
        { status: 400 }
      );
    }

    const post = await db.posts.create({ data: body });
    return NextResponse.json(post, { status: 201 });
  } catch (error) {
    console.error("Error creating post:", error);
    return NextResponse.json(
      { error: "Failed to create post" },
      { status: 500 }
    );
  }
}
```

### Data Layer Separation

Keep database queries in a dedicated `data/` directory for reusability.

```tsx
// ✅ Reusable data functions
// data/posts.ts
export async function getPosts(options?: { limit?: number }) {
  return db.posts.findMany({
    take: options?.limit ?? 10,
    orderBy: { createdAt: "desc" },
  });
}

export async function getPost(slug: string) {
  return db.posts.findUnique({ where: { slug } });
}

// ✅ Used in pages
// app/blog/page.tsx
import { getPosts } from "@/data/posts";

export default async function BlogPage() {
  const posts = await getPosts({ limit: 20 });
  return <PostGrid posts={posts} />;
}
```

---

## 4. Component Organization

### Colocating Components

Keep page-specific components close to the pages that use them.

```
app/
├── blog/
│   ├── [slug]/
│   │   ├── page.tsx
│   │   └── _components/        # Page-specific components
│   │       ├── blog-header.tsx
│   │       ├── blog-content.tsx
│   │       └── comment-section.tsx
│   └── page.tsx
└── components/                  # Shared components
    ├── ui/
    │   ├── button.tsx
    │   └── card.tsx
    └── header.tsx
```

**Conventions**:
- `_components/` - Prefix with underscore for private/page-specific components
- `components/` at root - For shared, reusable components
- `components/ui/` - For design system primitives

### Display vs Interactive Components

Separate pure display components from interactive ones.

```tsx
// ✅ Display component (can be server or client)
// Pure presentation, receives data as props
interface UserCardProps {
  name: string;
  email: string;
  avatarUrl: string;
}

export function UserCard({ name, email, avatarUrl }: UserCardProps) {
  return (
    <div className="flex items-center gap-4 p-4 border rounded">
      <img src={avatarUrl} alt={name} className="w-12 h-12 rounded-full" />
      <div>
        <p className="font-bold">{name}</p>
        <p className="text-gray-500">{email}</p>
      </div>
    </div>
  );
}
```

```tsx
// ✅ Interactive component (must be client)
"use client";

import { useState } from "react";
import { UserCard } from "./user-card";

export function UserCardEditable({ user }: { user: User }) {
  const [isEditing, setIsEditing] = useState(false);

  if (isEditing) {
    return <UserEditForm user={user} onCancel={() => setIsEditing(false)} />;
  }

  return (
    <div>
      <UserCard {...user} />
      <button onClick={() => setIsEditing(true)}>Edit</button>
    </div>
  );
}
```

---

## 5. Suspense and Streaming

### Suspense Boundaries

Use Suspense to show loading states while content streams in.

```tsx
// ✅ Streaming with Suspense
import { Suspense } from "react";

export default async function Page() {
  // This renders immediately
  return (
    <div>
      <h1>Dashboard</h1>

      {/* These stream in as they complete */}
      <Suspense fallback={<StatsSkeleton />}>
        <StatsSection />
      </Suspense>

      <Suspense fallback={<ChartSkeleton />}>
        <ChartSection />
      </Suspense>
    </div>
  );
}

// Each section fetches its own data
async function StatsSection() {
  const stats = await fetchStats(); // Slow query
  return <Stats data={stats} />;
}
```

### Passing Promises to Client Components

Pass promises from Server Components to Client Components for streaming.

```tsx
// ✅ Server Component starts fetch, Client Component unwraps
// page.tsx (Server Component)
export default async function Page() {
  // Start fetching but don't await
  const commentsPromise = getComments();

  return (
    <div>
      <Article />

      <Suspense fallback={<CommentsSkeleton />}>
        <CommentsSection commentsPromise={commentsPromise} />
      </Suspense>
    </div>
  );
}

// comments-section.tsx (Client Component)
"use client";

import { use } from "react";

interface Props {
  commentsPromise: Promise<Comment[]>;
}

export function CommentsSection({ commentsPromise }: Props) {
  // React.use() unwraps the promise
  const comments = use(commentsPromise);

  return (
    <div>
      {comments.map(comment => (
        <CommentCard key={comment.id} comment={comment} />
      ))}
    </div>
  );
}
```

---

## 6. Custom Hooks

### When to Create Custom Hooks

Create custom hooks to:
- Encapsulate reusable stateful logic
- Abstract complex state management
- Share behavior between components

```tsx
// ✅ Custom hook for form state
"use client";

import { useState, useCallback } from "react";

export function useForm<T>(initialValues: T) {
  const [values, setValues] = useState<T>(initialValues);
  const [errors, setErrors] = useState<Partial<Record<keyof T, string>>>({});

  const handleChange = useCallback((
    field: keyof T,
    value: T[keyof T]
  ) => {
    setValues(prev => ({ ...prev, [field]: value }));
    setErrors(prev => ({ ...prev, [field]: undefined }));
  }, []);

  const reset = useCallback(() => {
    setValues(initialValues);
    setErrors({});
  }, [initialValues]);

  return { values, errors, setErrors, handleChange, reset };
}
```

### Cleanup Patterns

Always clean up side effects in `useEffect`.

```tsx
// ✅ Proper cleanup in useEffect
"use client";

import { useState, useEffect } from "react";

export function useWindowSize() {
  const [size, setSize] = useState({ width: 0, height: 0 });

  useEffect(() => {
    const handleResize = () => {
      setSize({
        width: window.innerWidth,
        height: window.innerHeight,
      });
    };

    // Set initial size
    handleResize();

    // Add listener
    window.addEventListener("resize", handleResize);

    // Cleanup on unmount
    return () => {
      window.removeEventListener("resize", handleResize);
    };
  }, []);

  return size;
}
```

### Performance Hooks

Use throttling/debouncing for expensive operations.

```tsx
// ✅ Debounced search input
"use client";

import { useState, useEffect, useMemo } from "react";
import debounce from "lodash.debounce";

export function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value);

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(timer);
    };
  }, [value, delay]);

  return debouncedValue;
}

// Usage
export function SearchInput() {
  const [query, setQuery] = useState("");
  const debouncedQuery = useDebounce(query, 300);

  useEffect(() => {
    if (debouncedQuery) {
      // Fetch search results
      searchApi(debouncedQuery);
    }
  }, [debouncedQuery]);

  return (
    <input
      value={query}
      onChange={(e) => setQuery(e.target.value)}
      placeholder="Search..."
    />
  );
}
```

```tsx
// ✅ Throttled scroll handler
"use client";

import { useEffect, useRef, useCallback } from "react";
import throttle from "lodash.throttle";

export function useThrottledCallback<T extends (...args: any[]) => any>(
  callback: T,
  delay: number
) {
  const callbackRef = useRef(callback);
  callbackRef.current = callback;

  const throttledFn = useMemo(
    () => throttle((...args: Parameters<T>) => callbackRef.current(...args), delay),
    [delay]
  );

  // Cleanup on unmount
  useEffect(() => {
    return () => {
      throttledFn.cancel();
    };
  }, [throttledFn]);

  return throttledFn;
}
```

---

## Summary

| Pattern | When to Use |
|---------|-------------|
| Server Component | Data fetching, database access, sensitive logic |
| Client Component | Hooks, event handlers, browser APIs |
| Dynamic Routes | Variable URL segments (`[id]`, `[slug]`) |
| Route Groups | Organize routes without changing URLs |
| Server Actions | Mutations (create, update, delete) |
| useActionState | Forms that call server actions |
| API Routes | REST APIs, webhooks, third-party integrations |
| Suspense | Progressive loading, streaming |
| Custom Hooks | Reusable stateful logic |
