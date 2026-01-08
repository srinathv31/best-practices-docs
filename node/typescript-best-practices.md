# TypeScript Best Practices

Patterns and conventions for writing type-safe TypeScript code.

## Table of Contents

- [1. Type Imports](#1-type-imports)
- [2. Interface vs Type](#2-interface-vs-type)
- [3. Strict Mode Patterns](#3-strict-mode-patterns)
- [4. Generics](#4-generics)
- [5. Utility Types](#5-utility-types)
- [6. API Type Contracts](#6-api-type-contracts)
- [7. Error Handling](#7-error-handling)
- [8. Database Types](#8-database-types)

---

## 1. Type Imports

Always use `import type` when importing types, interfaces, or type aliases that are only used for type checking.

**Why it matters**:
- Types are completely removed at compile time
- Using `import type` makes this explicit
- Helps bundlers tree-shake more effectively
- Clarifies intent: "this is only for types"

```tsx
// ✅ Good: Type import
import type { User, Post, Comment } from "@/types";
import type { ReactNode, ComponentProps } from "react";

// ✅ Good: Mixed import (values and types)
import { formatDate } from "@/lib/utils";
import type { DateFormat } from "@/lib/utils";

// ✅ Good: Inline type import
import { useState, type Dispatch, type SetStateAction } from "react";
```

```tsx
// ❌ Bad: Regular import for types
import { User, Post } from "@/types"; // These are only types!

// ❌ Bad: Importing type and value together when only type is used
import { User } from "@/models/user"; // If User is just a type
```

---

## 2. Interface vs Type

Both `interface` and `type` can define object shapes, but use them differently.

### Use `interface` for:
- Object shapes (props, API responses, database models)
- When you might extend or implement the type
- Public API contracts

```tsx
// ✅ Interface for object shapes
interface User {
  id: string;
  name: string;
  email: string;
  createdAt: Date;
}

// ✅ Interface for component props
interface ButtonProps {
  variant: "primary" | "secondary";
  size: "sm" | "md" | "lg";
  onClick?: () => void;
  children: React.ReactNode;
}

// ✅ Extending interfaces
interface AdminUser extends User {
  role: "admin";
  permissions: string[];
}
```

### Use `type` for:
- Union types
- Intersection types
- Mapped types
- Utility type operations
- Tuple types

```tsx
// ✅ Type for unions
type Status = "pending" | "active" | "completed" | "cancelled";

type Result<T> = { success: true; data: T } | { success: false; error: string };

// ✅ Type for intersections
type UserWithPosts = User & { posts: Post[] };

// ✅ Type for utility operations
type PartialUser = Partial<User>;
type UserKeys = keyof User;
type ReadonlyUser = Readonly<User>;

// ✅ Type for tuples
type Coordinates = [number, number];
type RGB = [red: number, green: number, blue: number];
```

```tsx
// ❌ Bad: Using type for simple object shapes
type User = {
  id: string;
  name: string;
}; // Use interface instead

// ❌ Bad: Using interface for unions
interface Status {  // Can't do this with interfaces
  kind: "pending" | "active";
}
```

---

## 3. Strict Mode Patterns

TypeScript's strict mode catches many bugs. Here's how to work with it effectively.

### Avoid `any`

The `any` type disables type checking. Use `unknown` instead when the type is truly unknown.

```tsx
// ✅ Good: Use unknown for truly unknown types
function parseJSON(json: string): unknown {
  return JSON.parse(json);
}

// Then narrow the type before using
const data = parseJSON(input);
if (isUser(data)) {
  console.log(data.name); // Now TypeScript knows it's a User
}

// ✅ Good: Type guard function
function isUser(value: unknown): value is User {
  return (
    typeof value === "object" &&
    value !== null &&
    "id" in value &&
    "name" in value
  );
}
```

```tsx
// ❌ Bad: Using any
function parseJSON(json: string): any {
  return JSON.parse(json);
}

const data = parseJSON(input);
console.log(data.name); // No type checking! Could crash at runtime
```

### Type Narrowing with `instanceof`

Use `instanceof` to narrow types in error handling.

```tsx
// ✅ Good: Narrow error type before accessing properties
try {
  await riskyOperation();
} catch (error) {
  if (error instanceof Error) {
    console.error("Error message:", error.message);
    console.error("Stack trace:", error.stack);
  } else {
    console.error("Unknown error:", error);
  }
}
```

```tsx
// ❌ Bad: Assuming error shape
try {
  await riskyOperation();
} catch (error) {
  console.error(error.message); // TypeScript error: Object is of type 'unknown'
}

// ❌ Bad: Type assertion without checking
try {
  await riskyOperation();
} catch (error) {
  console.error((error as Error).message); // Dangerous if error isn't an Error
}
```

### Explicit Validation at Boundaries

Validate data at system boundaries (API responses, user input).

```tsx
// ✅ Good: Validate API response
import { z } from "zod";

const UserSchema = z.object({
  id: z.string().uuid(),
  name: z.string().min(1),
  email: z.string().email(),
});

type User = z.infer<typeof UserSchema>;

async function fetchUser(id: string): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  const data = await response.json();

  // Validate the response matches expected shape
  return UserSchema.parse(data);
}
```

---

## 4. Generics

Generics enable reusable, type-safe code.

### Function Generics

```tsx
// ✅ Generic function
function first<T>(array: T[]): T | undefined {
  return array[0];
}

const num = first([1, 2, 3]); // type: number | undefined
const str = first(["a", "b"]); // type: string | undefined

// ✅ Generic with constraints
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { name: "Alice", age: 30 };
const name = getProperty(user, "name"); // type: string
const age = getProperty(user, "age"); // type: number
// getProperty(user, "invalid"); // Error: not a key of user
```

### Generic Interfaces

```tsx
// ✅ Generic interface for API responses
interface ApiResponse<T> {
  data: T;
  status: number;
  timestamp: Date;
}

interface PaginatedResponse<T> {
  items: T[];
  total: number;
  page: number;
  pageSize: number;
  hasMore: boolean;
}

// Usage
type UsersResponse = PaginatedResponse<User>;
type PostResponse = ApiResponse<Post>;
```

### ORM-Generated Types

Use your ORM's type utilities to generate types from your schema.

```tsx
// ✅ Drizzle ORM
import type { InferSelectModel, InferInsertModel } from "drizzle-orm";
import { users } from "./schema";

type User = InferSelectModel<typeof users>;
type NewUser = InferInsertModel<typeof users>;

// ✅ Prisma
import type { User, Post } from "@prisma/client";

// Types are auto-generated from your schema
```

---

## 5. Utility Types

TypeScript provides built-in utility types for common transformations.

### Common Utility Types

```tsx
interface User {
  id: string;
  name: string;
  email: string;
  password: string;
  createdAt: Date;
}

// Partial<T> - Makes all properties optional
type UserUpdate = Partial<User>;
// { id?: string; name?: string; ... }

// Required<T> - Makes all properties required
type RequiredUser = Required<Partial<User>>;

// Pick<T, K> - Select specific properties
type UserPreview = Pick<User, "id" | "name">;
// { id: string; name: string }

// Omit<T, K> - Exclude specific properties
type PublicUser = Omit<User, "password">;
// { id: string; name: string; email: string; createdAt: Date }

// Readonly<T> - Make all properties readonly
type FrozenUser = Readonly<User>;

// Record<K, V> - Create object type with specific key/value types
type UserRoles = Record<string, "admin" | "user" | "guest">;
// { [key: string]: "admin" | "user" | "guest" }
```

### NonNullable

```tsx
// ✅ Remove null and undefined from type
type MaybeString = string | null | undefined;
type DefinitelyString = NonNullable<MaybeString>;
// type: string

// ✅ Useful in function parameters
function processValue<T>(value: NonNullable<T>): void {
  // value is guaranteed to not be null or undefined
}
```

### When to Use Utility Types vs Explicit Types

```tsx
// ✅ Good: Use utility types for transformations
type CreateUserInput = Omit<User, "id" | "createdAt">;
type UpdateUserInput = Partial<Omit<User, "id">>;

// ✅ Good: Use explicit types for domain-specific shapes
interface CreateUserInput {
  name: string;
  email: string;
  password: string;
}
// More readable, self-documenting, easier to extend
```

---

## 6. API Type Contracts

Export types from API routes so consumers can use them.

### Server-Side Type Export

```tsx
// ✅ API route with exported types
// app/api/users/route.ts
import { NextResponse } from "next/server";

// Export the response type
export interface UserResponse {
  id: string;
  name: string;
  email: string;
  createdAt: string; // ISO string in JSON
}

export interface UsersListResponse {
  users: UserResponse[];
  total: number;
}

export async function GET(): Promise<NextResponse<UsersListResponse>> {
  const users = await db.users.findMany();

  return NextResponse.json({
    users: users.map(u => ({
      id: u.id,
      name: u.name,
      email: u.email,
      createdAt: u.createdAt.toISOString(),
    })),
    total: users.length,
  });
}
```

### Client-Side Type Import

```tsx
// ✅ Client component using API types
"use client";

import type { UsersListResponse } from "@/app/api/users/route";

export function UsersList() {
  const [data, setData] = useState<UsersListResponse | null>(null);

  useEffect(() => {
    fetch("/api/users")
      .then(r => r.json())
      .then((data: UsersListResponse) => setData(data));
  }, []);

  // TypeScript knows the shape of data
}
```

### Validation Before Type Assertions

Never trust external data without validation.

```tsx
// ❌ Bad: Trusting external data
const response = await fetch("/api/users");
const data = await response.json() as UsersListResponse; // Dangerous!

// ✅ Good: Validate then use
import { z } from "zod";

const UsersListSchema = z.object({
  users: z.array(z.object({
    id: z.string(),
    name: z.string(),
    email: z.string().email(),
    createdAt: z.string().datetime(),
  })),
  total: z.number(),
});

type UsersListResponse = z.infer<typeof UsersListSchema>;

const response = await fetch("/api/users");
const json = await response.json();
const data = UsersListSchema.parse(json); // Validated!
```

---

## 7. Error Handling

### Type-Safe Error Narrowing

```tsx
// ✅ Safe error handling
function handleError(error: unknown): string {
  // Check for Error instance
  if (error instanceof Error) {
    return error.message;
  }

  // Check for error-like object
  if (
    typeof error === "object" &&
    error !== null &&
    "message" in error &&
    typeof error.message === "string"
  ) {
    return error.message;
  }

  // Check for string
  if (typeof error === "string") {
    return error;
  }

  // Fallback
  return "An unknown error occurred";
}
```

### Discriminated Unions for Results

```tsx
// ✅ Result type for operations that can fail
type Result<T, E = Error> =
  | { success: true; data: T }
  | { success: false; error: E };

// ✅ Usage in functions
async function createUser(input: CreateUserInput): Promise<Result<User, string>> {
  try {
    // Validation
    if (!input.email.includes("@")) {
      return { success: false, error: "Invalid email format" };
    }

    const user = await db.users.create({ data: input });
    return { success: true, data: user };
  } catch (error) {
    return {
      success: false,
      error: error instanceof Error ? error.message : "Unknown error"
    };
  }
}

// ✅ Consumer code
const result = await createUser({ name: "Alice", email: "alice@example.com" });

if (result.success) {
  console.log("Created user:", result.data.id);
  // TypeScript knows result.data is User
} else {
  console.error("Failed:", result.error);
  // TypeScript knows result.error is string
}
```

### Never Assume Error Shape

```tsx
// ❌ Bad: Assuming error has message property
try {
  await someOperation();
} catch (error) {
  return { error: error.message }; // TypeScript error!
}

// ❌ Bad: Casting without checking
try {
  await someOperation();
} catch (error) {
  return { error: (error as Error).message }; // Might crash!
}

// ✅ Good: Check before accessing
try {
  await someOperation();
} catch (error) {
  return {
    error: error instanceof Error
      ? error.message
      : "An unknown error occurred"
  };
}
```

---

## 8. Database Types

### Infer Types from Schema

Never manually duplicate your database schema as TypeScript types.

```tsx
// ✅ Drizzle ORM: Infer from schema
import type { InferSelectModel, InferInsertModel } from "drizzle-orm";
import { pgTable, text, timestamp, uuid } from "drizzle-orm/pg-core";

// Schema definition
export const users = pgTable("users", {
  id: uuid("id").primaryKey().defaultRandom(),
  name: text("name").notNull(),
  email: text("email").notNull().unique(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
});

// Inferred types - always in sync with schema
export type User = InferSelectModel<typeof users>;
export type NewUser = InferInsertModel<typeof users>;
```

```tsx
// ✅ Prisma: Types auto-generated
// Types come from @prisma/client after running prisma generate
import type { User, Post, Comment } from "@prisma/client";

// Types with relations
import type { Prisma } from "@prisma/client";

type UserWithPosts = Prisma.UserGetPayload<{
  include: { posts: true };
}>;
```

### Separate Select vs Insert Types

```tsx
// ✅ Different types for reading vs writing
type User = InferSelectModel<typeof users>;
// Has all fields including id, createdAt

type NewUser = InferInsertModel<typeof users>;
// Only writable fields, id and createdAt are optional

// ✅ Use in functions
async function createUser(data: NewUser): Promise<User> {
  const [user] = await db.insert(users).values(data).returning();
  return user;
}

async function getUser(id: string): Promise<User | null> {
  const [user] = await db.select().from(users).where(eq(users.id, id));
  return user ?? null;
}
```

```tsx
// ❌ Bad: Manual type definition
interface User {
  id: string;
  name: string;
  email: string;
  createdAt: Date;
}
// This can drift from actual schema!
```

---

## Summary

| Pattern | When to Use |
|---------|-------------|
| `import type` | Importing types only (not runtime values) |
| `interface` | Object shapes, component props, API contracts |
| `type` | Unions, intersections, utility type operations |
| `unknown` | When type is truly unknown (instead of `any`) |
| Type narrowing | Before accessing properties on unknown types |
| Generics | Reusable functions/interfaces with type parameters |
| Utility types | Type transformations (`Partial`, `Omit`, `Pick`) |
| Discriminated unions | Result types with success/error variants |
| Schema inference | Generate types from ORM schemas |
