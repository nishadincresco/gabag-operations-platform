---
name: auth
description: Use this skill whenever working with authentication or authorisation — adding login/logout, protecting a page or API route, reading the current user session, adding a new auth provider (Google, GitHub), implementing role-based access control, or extending the JWT token with custom fields. Read this before touching auth.ts, auth.config.ts, middleware.ts, or any session-related code.
---

# Skill: Authentication & Authorisation

## 1. How the auth system is structured

This project uses **NextAuth v5** with a **JWT strategy** and a **Credentials provider** (email + bcrypt password). The implementation is split across three files to satisfy Next.js Edge runtime constraints:

```
apps/web/
├── auth.config.ts    — Edge-safe config: no Prisma, no Node.js modules
├── auth.ts           — Full Node.js config: Prisma adapter + Credentials provider
└── middleware.ts     — Edge runtime: imports auth.config only, never auth.ts
```

### Why the split exists

`middleware.ts` runs on the **Edge runtime** (V8 isolate, no Node.js APIs). Prisma and `bcryptjs` are Node.js-only — importing them in middleware causes a build error. The fix:

- `auth.config.ts` — shared config with no Node.js imports (safe for Edge)
- `auth.ts` — extends `auth.config.ts`, adds Prisma adapter + Credentials provider (Node.js only)
- `middleware.ts` — creates its own `NextAuth(authConfig)` instance using `auth.config.ts` only

**Rule:** Never import from `@/auth` (which exports from `auth.ts`) inside `middleware.ts`. Always import from `@/auth.config`.

### Why JWT strategy with PrismaAdapter

This project uses `session: { strategy: "jwt" }` alongside `PrismaAdapter`. This combination is deliberate:

- **PrismaAdapter** is required so that OAuth providers (e.g. Google, GitHub added later) can persist `Account` records to the database.
- **JWT strategy** is chosen because Amplify's WEB_COMPUTE model is serverless with no session affinity — reading session from a cookie JWT avoids a database round-trip on every request.
- **`session: { strategy: "jwt" }` must be explicitly set** in `auth.config.ts`. When PrismaAdapter is used without this setting, NextAuth defaults to database sessions — every unauthenticated request hits the DB to check the `Session` table, and the `Session` table accumulates rows that must be pruned. With JWT, the `Session` table stays empty.

If you see the `Session` table filling up unexpectedly, `strategy: "jwt"` has been removed or overridden.

---

## 2. Reading the session

### In a Server Component (recommended)

```tsx
import { auth } from "@/auth";
import { redirect } from "next/navigation";

export default async function DashboardPage() {
  const session = await auth();
  if (!session) redirect("/login");

  return <h1>Welcome, {session.user?.name}</h1>;
}
```

### In an API route

```typescript
import { auth } from "@/auth";
import { NextResponse } from "next/server";

export async function GET() {
  const session = await auth();
  if (!session) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  // session.user.id, session.user.email, session.user.name are available
  return NextResponse.json({ userId: session.user.id });
}
```

### In a Client Component

```tsx
"use client";
import { useSession } from "next-auth/react";

export function UserMenu() {
  const { data: session, status } = useSession();
  if (status === "loading") return <Spinner />;
  if (!session) return null;
  return <span>{session.user?.name}</span>;
}
```

`useSession()` is Client-only. Prefer `auth()` in Server Components — it avoids the client bundle cost.

### In a Server Action

```typescript
"use server";
import { auth } from "@/auth";

export async function createInvoiceAction(data: FormData) {
  const session = await auth();
  if (!session?.user?.id) throw new Error("Unauthorized");
  // proceed with session.user.id
}
```

---

## 3. What middleware protects

`middleware.ts` runs on every request matched by `config.matcher`. Current logic:

| Request type | Behaviour |
|---|---|
| `/login` + already logged in | Redirects to `/` |
| `/login` + not logged in | Allows through |
| `/api/auth/**` | Allows through (NextAuth own routes) |
| `/api/health` | Allows through (public health check) |
| `/api/cron` | Allows through (EventBridge, validates its own secret) |
| Any other `/api/**` | Allows through (API routes handle their own `auth()` check) |
| Any other route + not logged in | Redirects to `/login` |
| Any other route + logged in | Allows through |

The `matcher` excludes static assets: `_next/static`, `_next/image`, `favicon.ico`, and common image extensions.

### Adding a new public route

To make a route accessible without login, add it to the `isPublicRoute` check in `middleware.ts`:

```typescript
const isPublicRoute =
  req.nextUrl.pathname === "/" ||
  req.nextUrl.pathname.startsWith("/api/health") ||
  req.nextUrl.pathname.startsWith("/api/cron") ||
  req.nextUrl.pathname.startsWith("/api/auth") ||
  req.nextUrl.pathname.startsWith("/pricing");   // ← add here
```

---

## 4. Adding an OAuth provider (Google, GitHub, etc.)

OAuth providers need DB access for the `Account` model — they go in `auth.ts` only, not `auth.config.ts`.

### Step 1 — Install the provider package (if needed)

NextAuth v5 bundles Google, GitHub, and many others. Check before installing:

```typescript
import Google from "next-auth/providers/google";
import GitHub from "next-auth/providers/github";
```

### Step 2 — Add to `auth.ts`

```typescript
// auth.ts
import Google from "next-auth/providers/google";

export const { handlers, auth, signIn, signOut } = NextAuth({
  ...authConfig,
  adapter: PrismaAdapter(prisma),
  providers: [
    Google({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    }),
    Credentials({ /* existing */ }),
  ],
});
```

### Step 3 — Add the env vars

Add to `.env.example`, `.env`, `turbo.json` globalEnv, `amplify.yml` keys array, and Terraform `amplify_env`. See [[env-config]] for the full checklist.

### Step 4 — The `Account` model is already in the schema

The Prisma schema includes the `Account` model required by NextAuth's Prisma adapter. No schema change needed for standard OAuth providers.

---

## 5. Extending the JWT — adding custom fields

To add a field (e.g. `role`) to the session token and make it available in `session.user.role`:

### Step 1 — Add `role` to the Prisma `User` model

```prisma
model User {
  id           String   @id @default(cuid())
  email        String   @unique
  role         String   @default("user")  // ← add this
  // ...
}
```

Run `bun run db:migrate` to create the migration. See [[db-migrations]].

### Step 2 — Add JWT and session callbacks to `auth.ts`

```typescript
export const { handlers, auth, signIn, signOut } = NextAuth({
  ...authConfig,
  adapter: PrismaAdapter(prisma),
  providers: [...],
  callbacks: {
    async jwt({ token, user }) {
      // `user` is only present on first sign-in
      if (user) {
        const dbUser = await prisma.user.findUnique({ where: { id: user.id } });
        token.role = dbUser?.role ?? "user";
        token.id = user.id;
      }
      return token;
    },
    async session({ session, token }) {
      if (session.user) {
        session.user.role = token.role as string;
        session.user.id = token.id as string;
      }
      return session;
    },
  },
});
```

### Step 3 — Extend the TypeScript types

Create `apps/web/types/next-auth.d.ts`:

```typescript
import type { DefaultSession } from "next-auth";

declare module "next-auth" {
  interface Session {
    user: DefaultSession["user"] & {
      id: string;
      role: string;
    };
  }
}

declare module "next-auth/jwt" {
  interface JWT {
    id: string;
    role: string;
  }
}
```

After this, `session.user.id` and `session.user.role` will be typed everywhere.

---

## 6. Implementing RBAC (role-based access control)

### Checking role in a Server Component

```tsx
import { auth } from "@/auth";
import { redirect } from "next/navigation";

export default async function AdminPage() {
  const session = await auth();
  if (!session) redirect("/login");
  if (session.user.role !== "admin") redirect("/");   // not authorised

  return <AdminDashboard />;
}
```

### Checking role in an API route

```typescript
export async function DELETE(req: NextRequest) {
  const session = await auth();
  if (!session) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  if (session.user.role !== "admin") {
    return NextResponse.json({ error: "Forbidden" }, { status: 403 });
  }
  // proceed
}
```

### Checking role in middleware (for route-level protection)

```typescript
// middleware.ts
export default auth((req) => {
  const session = req.auth;
  const isAdminRoute = req.nextUrl.pathname.startsWith("/admin");

  if (isAdminRoute && session?.user?.role !== "admin") {
    return NextResponse.redirect(new URL("/", req.nextUrl));
  }

  // ... rest of middleware logic
});
```

Note: `req.auth` in middleware only contains what is in the JWT token. Make sure `role` is added to the token in the `jwt` callback (see section 5).

---

## 7. Signing in and out

### Sign in (Client Component)

```tsx
"use client";
import { signIn } from "next-auth/react";

// Credentials
await signIn("credentials", { email, password, redirect: false });

// OAuth (redirects to provider)
await signIn("google");
await signIn("github", { callbackUrl: "/dashboard" });
```

### Sign out (Client Component)

```tsx
"use client";
import { signOut } from "next-auth/react";

await signOut({ callbackUrl: "/login" });
```

### Sign out (Server Action)

```typescript
"use server";
import { signOut } from "@/auth";

export async function logoutAction() {
  await signOut({ redirectTo: "/login" });
}
```

---

## 8. The Credentials provider — how it works

The scaffold Credentials provider in `auth.ts`:

1. Receives `email` + `password` from the login form
2. Looks up the user by email in the DB via `prisma.user.findUnique`
3. Compares the submitted password against `user.passwordHash` using `bcrypt.compare`
4. Returns the user object on success, `null` on failure

The seed script (`bun run db:seed`) creates the initial admin user using `SEED_ADMIN_EMAIL` and `SEED_ADMIN_PASSWORD` from `.env`.

### Changing the password

There is no built-in password reset flow. To change a password:

```typescript
import bcrypt from "bcryptjs";
const newHash = await bcrypt.hash(newPassword, 10);
await prisma.user.update({ where: { email }, data: { passwordHash: newHash } });
```

---

## 9. Do not

| Antipattern | Why |
|-------------|-----|
| Import `@/auth` (from `auth.ts`) in `middleware.ts` | `auth.ts` imports Prisma which is Node.js only — crashes the Edge runtime at build time |
| Import `@/auth.config` in `auth.ts` and re-define providers there without spreading | You'll lose `session.strategy`, `trustHost`, and `pages` settings; always spread `...authConfig` |
| Call `auth()` in a Client Component | `auth()` is a server-side function — use `useSession()` from `next-auth/react` on the client |
| Remove `trustHost: true` from `auth.config.ts` | Amplify sits behind a load balancer and forwards the host header; without this, NextAuth rejects the host as untrusted |
| Store passwords in plaintext | Always hash with `bcryptjs` at cost factor 10 before storing |
| Return the full user object from `authorize()` | Only return `{ id, email, name }` — the full object gets embedded in the JWT; keep it small |
| Check `session.user.role` without adding it in the JWT callback | The session object only contains what the `session` callback puts there; roles are not automatic |
| Protect an API route only in middleware | Middleware runs before the route but is a defence-in-depth layer only — always call `auth()` inside the route handler too |
| Add providers to `auth.config.ts` | Providers that use the Prisma adapter (all OAuth providers) must only be in `auth.ts` — `auth.config.ts` must stay Edge-safe |
