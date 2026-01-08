# Node.js Server Patterns

Best practices for building server-side code in Node.js, including Next.js API routes, server actions, and standalone APIs.

## Table of Contents

- [1. API Route Structure](#1-api-route-structure)
- [2. Input Validation](#2-input-validation)
- [3. Authentication & Authorization](#3-authentication--authorization)
- [4. Database Access Patterns](#4-database-access-patterns)
- [5. Error Handling](#5-error-handling)
- [6. Async Patterns](#6-async-patterns)
- [7. Environment Variables](#7-environment-variables)
- [8. Logging](#8-logging)

---

## 1. API Route Structure

### Request/Response Pattern

Every API route should follow a consistent structure: parse input, validate, execute, respond.

```tsx
// ✅ Well-structured API route
import { NextResponse } from "next/server";

export async function GET(request: Request) {
  // 1. Parse input
  const { searchParams } = new URL(request.url);
  const page = searchParams.get("page");
  const limit = searchParams.get("limit");

  // 2. Validate input
  const pageNum = parseInt(page ?? "1");
  const limitNum = parseInt(limit ?? "10");

  if (isNaN(pageNum) || pageNum < 1) {
    return NextResponse.json(
      { error: "Invalid page parameter" },
      { status: 400 }
    );
  }

  // 3. Execute business logic
  try {
    const items = await db.items.findMany({
      skip: (pageNum - 1) * limitNum,
      take: limitNum,
    });

    // 4. Return success response
    return NextResponse.json({
      items,
      page: pageNum,
      limit: limitNum,
    });
  } catch (error) {
    // 5. Handle errors
    console.error("Error fetching items:", error);
    return NextResponse.json(
      { error: "Failed to fetch items" },
      { status: 500 }
    );
  }
}
```

### HTTP Status Codes

Use appropriate status codes for different scenarios.

```tsx
// ✅ Correct status codes
return NextResponse.json(data);                           // 200 OK
return NextResponse.json(created, { status: 201 });       // 201 Created
return NextResponse.json(null, { status: 204 });          // 204 No Content
return NextResponse.json({ error: "..." }, { status: 400 }); // 400 Bad Request
return NextResponse.json({ error: "..." }, { status: 401 }); // 401 Unauthorized
return NextResponse.json({ error: "..." }, { status: 403 }); // 403 Forbidden
return NextResponse.json({ error: "..." }, { status: 404 }); // 404 Not Found
return NextResponse.json({ error: "..." }, { status: 500 }); // 500 Server Error
```

### Query Parameter Extraction

```tsx
// ✅ Extract and parse query parameters
export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);

  // String parameters
  const search = searchParams.get("search"); // string | null

  // Number parameters (with defaults)
  const page = parseInt(searchParams.get("page") ?? "1");
  const limit = Math.min(parseInt(searchParams.get("limit") ?? "10"), 100);

  // Boolean parameters
  const includeDeleted = searchParams.get("includeDeleted") === "true";

  // Array parameters
  const tags = searchParams.getAll("tag"); // string[]

  // ...
}
```

---

## 2. Input Validation

### Schema Validation with Zod

Use a schema validation library for complex input validation.

```tsx
// ✅ Zod validation in API route
import { z } from "zod";
import { NextResponse } from "next/server";

const CreatePostSchema = z.object({
  title: z.string().min(1, "Title is required").max(200),
  content: z.string().min(1, "Content is required"),
  tags: z.array(z.string()).max(10).optional(),
  publishedAt: z.string().datetime().optional(),
});

export async function POST(request: Request) {
  try {
    const body = await request.json();

    // Validate with detailed error messages
    const result = CreatePostSchema.safeParse(body);

    if (!result.success) {
      return NextResponse.json(
        {
          error: "Validation failed",
          details: result.error.issues,
        },
        { status: 400 }
      );
    }

    // Use validated data
    const post = await db.posts.create({ data: result.data });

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

### Multi-Parameter Validation

Validate relationships between parameters.

```tsx
// ✅ Validate parameter relationships
const DateRangeSchema = z.object({
  startDate: z.string().datetime(),
  endDate: z.string().datetime(),
}).refine(
  (data) => new Date(data.startDate) <= new Date(data.endDate),
  { message: "startDate must be before endDate" }
);

const WeekRangeSchema = z.object({
  startWeek: z.number().int().min(1).max(18),
  endWeek: z.number().int().min(1).max(18),
}).refine(
  (data) => data.startWeek <= data.endWeek,
  { message: "startWeek must be <= endWeek" }
);
```

### FormData Validation

For form submissions via server actions.

```tsx
// ✅ Server action with FormData validation
"use server";

export async function createPost(formData: FormData) {
  const title = formData.get("title");
  const content = formData.get("content");

  // Type and presence validation
  if (typeof title !== "string" || title.trim().length === 0) {
    return { error: "Title is required" };
  }

  if (typeof content !== "string" || content.trim().length === 0) {
    return { error: "Content is required" };
  }

  // Length validation
  if (title.length > 200) {
    return { error: "Title must be 200 characters or less" };
  }

  // Proceed with validated data
  const post = await db.posts.create({
    data: {
      title: title.trim(),
      content: content.trim(),
    },
  });

  return { success: true, id: post.id };
}
```

---

## 3. Authentication & Authorization

### Session Retrieval Pattern

```tsx
// ✅ Get session at the start of protected operations
"use server";

import { auth } from "@/lib/auth";
import { headers } from "next/headers";

export async function protectedAction() {
  // Get current session
  const session = await auth.api.getSession({
    headers: await headers(),
  });

  // Check authentication
  if (!session?.user) {
    return { error: "Unauthorized" };
  }

  // Session is now available
  const userId = session.user.id;
  // ...
}
```

### Ownership Verification

Always verify the user owns the resource before modifying it.

```tsx
// ✅ Verify ownership before update/delete
"use server";

export async function updatePost(postId: string, data: UpdatePostData) {
  // 1. Get session
  const session = await auth.api.getSession({ headers: await headers() });

  if (!session?.user?.id) {
    return { error: "Unauthorized" };
  }

  // 2. Fetch resource
  const post = await db.posts.findUnique({ where: { id: postId } });

  if (!post) {
    return { error: "Post not found" };
  }

  // 3. Verify ownership
  if (post.authorId !== session.user.id) {
    return { error: "Forbidden" };
  }

  // 4. Perform update
  const updated = await db.posts.update({
    where: { id: postId },
    data,
  });

  return { success: true, post: updated };
}
```

### Multi-Step Authorization

For complex operations, check multiple conditions.

```tsx
// ✅ Multi-step authorization
"use server";

export async function createComment(postId: string, content: string) {
  // Step 1: Check authentication
  const session = await auth.api.getSession({ headers: await headers() });

  if (!session?.user) {
    return { error: "You must be logged in to comment" };
  }

  // Step 2: Check user has a profile
  const profile = await db.profiles.findUnique({
    where: { userId: session.user.id },
  });

  if (!profile) {
    return {
      error: "You must create a profile before commenting",
      redirectTo: "/profile/create",
    };
  }

  // Step 3: Verify post exists
  const post = await db.posts.findUnique({ where: { id: postId } });

  if (!post) {
    return { error: "Post not found" };
  }

  // Step 4: Check if comments are allowed
  if (post.commentsDisabled) {
    return { error: "Comments are disabled for this post" };
  }

  // Step 5: Create comment
  const comment = await db.comments.create({
    data: {
      postId,
      content,
      authorId: profile.id,
    },
  });

  return { success: true, comment };
}
```

---

## 4. Database Access Patterns

### Server-Only Database Clients

Prevent database clients from being imported on the client side.

```tsx
// ✅ Server-only database client
// lib/db/client.ts
import "server-only"; // Throws error if imported on client

import { drizzle } from "drizzle-orm/neon-http";
import { neon } from "@neondatabase/serverless";
import * as schema from "./schema";

const sql = neon(process.env.DATABASE_URL!);

export const db = drizzle({ client: sql, schema });
```

### Singleton Pattern

Export a single database instance to reuse connections.

```tsx
// ✅ Singleton database client
// lib/db/client.ts
import "server-only";
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const db = globalForPrisma.prisma ?? new PrismaClient();

if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = db;
}
```

### Parallel Queries

Use `Promise.all` for independent queries.

```tsx
// ✅ Parallel database queries
export async function getDashboardData(userId: string) {
  // These queries don't depend on each other
  const [user, posts, comments, stats] = await Promise.all([
    db.users.findUnique({ where: { id: userId } }),
    db.posts.findMany({ where: { authorId: userId }, take: 5 }),
    db.comments.findMany({ where: { authorId: userId }, take: 10 }),
    db.stats.findUnique({ where: { userId } }),
  ]);

  return { user, posts, comments, stats };
}
```

```tsx
// ❌ Bad: Sequential queries when parallel is possible
export async function getDashboardData(userId: string) {
  const user = await db.users.findUnique({ where: { id: userId } });
  const posts = await db.posts.findMany({ where: { authorId: userId } });
  const comments = await db.comments.findMany({ where: { authorId: userId } });
  // Each query waits for the previous one to complete!
}
```

### Read vs Write Separation

Separate clients for read-only and read-write operations.

```tsx
// ✅ Separate database clients
// lib/db/write-client.ts
import "server-only";
const sql = neon(process.env.DATABASE_URL!); // Read-write connection
export const writeDb = drizzle({ client: sql, schema });

// lib/db/read-client.ts
import "server-only";
const sql = neon(process.env.READ_REPLICA_URL!); // Read-only replica
export const readDb = drizzle({ client: sql, schema });

// Usage
import { writeDb } from "@/lib/db/write-client";
import { readDb } from "@/lib/db/read-client";

// Mutations use write client
await writeDb.insert(posts).values(data);

// Reads can use replica
const posts = await readDb.select().from(posts);
```

---

## 5. Error Handling

### Type-Safe Error Narrowing

Always narrow error types before accessing properties.

```tsx
// ✅ Safe error handling
function getErrorMessage(error: unknown): string {
  if (error instanceof Error) {
    return error.message;
  }

  if (typeof error === "string") {
    return error;
  }

  if (
    typeof error === "object" &&
    error !== null &&
    "message" in error &&
    typeof error.message === "string"
  ) {
    return error.message;
  }

  return "An unknown error occurred";
}

// Usage
try {
  await riskyOperation();
} catch (error) {
  return { error: getErrorMessage(error) };
}
```

### Discriminated Union Returns

Return typed success/error objects from operations.

```tsx
// ✅ Discriminated union for results
type Result<T> =
  | { success: true; data: T }
  | { success: false; error: string };

export async function createUser(input: CreateUserInput): Promise<Result<User>> {
  try {
    // Validation
    if (!input.email.includes("@")) {
      return { success: false, error: "Invalid email format" };
    }

    const user = await db.users.create({ data: input });
    return { success: true, data: user };
  } catch (error) {
    return { success: false, error: getErrorMessage(error) };
  }
}

// Consumer gets type safety
const result = await createUser(input);

if (result.success) {
  console.log(result.data.id); // TypeScript knows data exists
} else {
  console.error(result.error); // TypeScript knows error exists
}
```

### Silent Catch with Logging (Data Layer)

For data access functions, return null instead of throwing.

```tsx
// ✅ Data layer with silent catch
// data/posts.ts
export async function getPost(slug: string): Promise<Post | null> {
  try {
    const post = await db.posts.findUnique({ where: { slug } });
    return post;
  } catch (error) {
    console.error("Error fetching post:", error);
    return null; // Caller handles null case
  }
}

// Usage in page
const post = await getPost(slug);

if (!post) {
  notFound(); // Next.js 404
}
```

### Graceful Fallbacks for External APIs

Don't let external API failures break your application.

```tsx
// ✅ Graceful fallback for external APIs
interface WeatherData {
  temperature: number;
  conditions: string;
  error?: boolean;
}

export async function getWeather(city: string): Promise<WeatherData> {
  const fallback: WeatherData = {
    temperature: 0,
    conditions: "Unknown",
    error: true,
  };

  try {
    const response = await fetch(
      `https://api.weather.com/v1/${city}`,
      { signal: AbortSignal.timeout(5000) } // 5s timeout
    );

    if (!response.ok) {
      console.error(`Weather API error: ${response.status}`);
      return fallback;
    }

    const data = await response.json();
    return {
      temperature: data.temp,
      conditions: data.conditions,
    };
  } catch (error) {
    console.error("Weather API error:", error);
    return fallback; // Return fallback, don't throw
  }
}
```

---

## 6. Async Patterns

### Timeout with AbortSignal

Always set timeouts for external requests.

```tsx
// ✅ Fetch with timeout
const response = await fetch(url, {
  signal: AbortSignal.timeout(10000), // 10 second timeout
});

// ✅ Custom timeout with AbortController
async function fetchWithTimeout(url: string, timeoutMs: number) {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), timeoutMs);

  try {
    const response = await fetch(url, { signal: controller.signal });
    return response;
  } finally {
    clearTimeout(timeoutId);
  }
}
```

### Parallel Operations with Promise.all

Run independent operations in parallel.

```tsx
// ✅ Parallel operations
export async function enrichUserData(userId: string) {
  const [
    profile,
    preferences,
    recentActivity,
    notifications,
  ] = await Promise.all([
    getProfile(userId),
    getPreferences(userId),
    getRecentActivity(userId),
    getUnreadNotifications(userId),
  ]);

  return { profile, preferences, recentActivity, notifications };
}
```

### Promise.allSettled for Fault Tolerance

When some operations can fail without affecting others.

```tsx
// ✅ Handle partial failures
export async function sendNotifications(userIds: string[]) {
  const results = await Promise.allSettled(
    userIds.map(id => sendNotification(id))
  );

  const succeeded = results.filter(r => r.status === "fulfilled").length;
  const failed = results.filter(r => r.status === "rejected").length;

  console.log(`Notifications: ${succeeded} sent, ${failed} failed`);

  return { succeeded, failed };
}
```

### Optimistic Concurrency Control

Prevent race conditions in concurrent updates.

```tsx
// ✅ Optimistic concurrency with version check
export async function updateDocument(
  id: string,
  data: UpdateData,
  expectedVersion: number
) {
  // Check current version matches expected
  const current = await db.documents.findUnique({ where: { id } });

  if (!current) {
    return { error: "Document not found" };
  }

  if (current.version !== expectedVersion) {
    return { error: "Document has been modified by another user" };
  }

  // Update with version increment
  const updated = await db.documents.update({
    where: { id, version: expectedVersion }, // Version in WHERE clause
    data: {
      ...data,
      version: expectedVersion + 1,
    },
  });

  return { success: true, document: updated };
}
```

---

## 7. Environment Variables

### Server-Only Secrets

Never expose secrets to the client.

```tsx
// ✅ Server-side environment variables
// These are only available on the server
const databaseUrl = process.env.DATABASE_URL;
const apiSecret = process.env.API_SECRET;
const encryptionKey = process.env.ENCRYPTION_KEY;

// ❌ Bad: Exposing secrets to client
// NEXT_PUBLIC_API_SECRET is visible in browser!
```

### Non-Null Assertions for Required Variables

Fail fast if required variables are missing.

```tsx
// ✅ Fail fast on missing required env vars
// lib/env.ts
function requireEnv(name: string): string {
  const value = process.env[name];
  if (!value) {
    throw new Error(`Missing required environment variable: ${name}`);
  }
  return value;
}

export const env = {
  DATABASE_URL: requireEnv("DATABASE_URL"),
  AUTH_SECRET: requireEnv("AUTH_SECRET"),
  REDIS_URL: requireEnv("REDIS_URL"),
} as const;

// Usage
import { env } from "@/lib/env";
const db = createClient(env.DATABASE_URL); // Guaranteed to exist
```

### Optional Variables with Fallbacks

Handle optional variables gracefully.

```tsx
// ✅ Optional env vars with fallbacks
const config = {
  // Required
  databaseUrl: process.env.DATABASE_URL!,

  // Optional with defaults
  port: parseInt(process.env.PORT ?? "3000"),
  logLevel: process.env.LOG_LEVEL ?? "info",
  maxConnections: parseInt(process.env.MAX_CONNECTIONS ?? "10"),

  // Optional features (disabled if not set)
  analyticsKey: process.env.ANALYTICS_KEY, // undefined if not set
  enableDebug: process.env.DEBUG === "true",
};

// ✅ Conditional feature usage
if (config.analyticsKey) {
  initAnalytics(config.analyticsKey);
}
```

---

## 8. Logging

### Context-Aware Error Logging

Include relevant context with every error log.

```tsx
// ✅ Logging with context
export async function processOrder(orderId: string, userId: string) {
  try {
    const order = await db.orders.findUnique({ where: { id: orderId } });
    // ... process order
  } catch (error) {
    // Include context: what operation, what data, what error
    console.error("Error processing order:", {
      orderId,
      userId,
      error: error instanceof Error ? error.message : error,
      stack: error instanceof Error ? error.stack : undefined,
    });

    return { error: "Failed to process order" };
  }
}
```

### Structured Logging Pattern

```tsx
// ✅ Structured logging helper
function log(
  level: "info" | "warn" | "error",
  message: string,
  context?: Record<string, unknown>
) {
  const logFn = level === "error" ? console.error
    : level === "warn" ? console.warn
    : console.log;

  logFn(JSON.stringify({
    timestamp: new Date().toISOString(),
    level,
    message,
    ...context,
  }));
}

// Usage
log("info", "Order created", { orderId: order.id, userId });
log("error", "Payment failed", { orderId, error: getErrorMessage(error) });
```

### Request/Response Logging

Log incoming requests and outgoing responses for debugging.

```tsx
// ✅ API route with request logging
export async function POST(request: Request) {
  const startTime = Date.now();

  try {
    const body = await request.json();

    console.log("Incoming request:", {
      method: "POST",
      path: "/api/orders",
      body: JSON.stringify(body).slice(0, 200), // Truncate for safety
    });

    const result = await processOrder(body);

    console.log("Request completed:", {
      path: "/api/orders",
      status: 200,
      durationMs: Date.now() - startTime,
    });

    return NextResponse.json(result);
  } catch (error) {
    console.error("Request failed:", {
      path: "/api/orders",
      status: 500,
      durationMs: Date.now() - startTime,
      error: getErrorMessage(error),
    });

    return NextResponse.json(
      { error: "Internal server error" },
      { status: 500 }
    );
  }
}
```

---

## Summary

| Pattern | When to Use |
|---------|-------------|
| Structured API routes | All API endpoints (parse, validate, execute, respond) |
| Zod validation | Complex input validation with detailed errors |
| Session check | Start of every protected operation |
| Ownership verification | Before any update/delete operation |
| `server-only` import | Database clients and sensitive code |
| `Promise.all` | Independent parallel operations |
| Discriminated unions | Function results that can succeed or fail |
| `AbortSignal.timeout` | All external fetch requests |
| Environment validation | Application startup |
| Structured logging | Error handling and debugging |
