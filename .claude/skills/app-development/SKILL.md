---
name: app-development
description: Use this skill whenever building or extending the Next.js application — adding a new page, route group, API endpoint, UI component, server action, cron job, S3 upload, or any feature inside apps/web. Read this before creating any .tsx, .ts, or .css file inside the app.
---

# Skill: Application Development

## 1. File placement — where everything goes

```
apps/web/
├── app/
│   ├── (auth)/              — Route group: unauthenticated pages (login)
│   ├── (dashboard)/         — Route group: authenticated pages (create this)
│   ├── api/
│   │   ├── auth/[...nextauth]/route.ts  — NextAuth handler (do not edit)
│   │   ├── cron/route.ts    — EventBridge scheduled jobs
│   │   ├── health/route.ts  — Uptime / DB health check
│   │   └── <feature>/route.ts  — Your API endpoints go here
│   ├── layout.tsx           — Root layout (font, global CSS)
│   ├── page.tsx             — Landing page
│   ├── error.tsx            — Error boundary (must be "use client")
│   └── not-found.tsx        — 404 page
├── components/
│   ├── ui/                  — shadcn/ui managed components (never edit manually)
│   └── <domain>/            — Feature components (e.g. components/customers/)
├── hooks/                   — Custom React hooks ("use client" only)
├── lib/
│   ├── utils.ts             — cn() helper (do not add other utilities here)
│   └── services/            — Server-side service modules (API calls, DB queries)
└── middleware.ts             — Auth guard (Edge runtime)
```

**Rules:**
- `app/**/page.tsx` — data fetching + layout composition only; no component definitions inside
- `components/<domain>/` — feature components; one folder per domain (e.g. `invoices/`, `users/`)
- `components/ui/` — shadcn only; add with `bunx shadcn@latest add <name>`, never hand-edit
- `lib/services/` — all external API calls and complex DB queries; never call APIs directly from components
- `hooks/` — only client-side hooks; anything with `useState`, `useEffect`, `useRef`

---

## 2. Server Components vs Client Components

**Default: Server Component.** Every file in `app/` is a Server Component unless it has `"use client"` at the top.

| Use Server Component when | Use Client Component when |
|--------------------------|--------------------------|
| Fetching data from DB or external API | Using `useState`, `useReducer`, `useEffect` |
| Reading environment variables | Handling browser events (`onClick`, `onChange`) |
| Accessing `auth()` session on server | Using browser APIs (`localStorage`, `window`) |
| Rendering static or data-driven UI | Using React hooks (`useRouter`, `usePathname`) |
| Calling service modules | Animating with `useRef` |

```tsx
// Server Component — fetch data and pass down
export default async function CustomersPage() {
  const session = await auth();
  const customers = await prisma.customer.findMany({ where: { userId: session!.user!.id } });
  return <CustomerList customers={customers} />;
}

// Client Component — interactive table with local state
"use client";
export function CustomerList({ customers }: { customers: Customer[] }) {
  const [filter, setFilter] = useState("");
  // ...
}
```

**Never** put `"use client"` on a page that only needs to display data. Push interactivity down to the leaf component that actually needs it.

---

## 3. Tailwind 4 — CSS-first configuration

This project uses Tailwind 4's CSS-first config. **There is no `tailwind.config.ts` file.**

### How it works

All theme tokens live in `app/globals.css`:

```css
@import "tailwindcss";

@theme inline {
  --color-primary: var(--primary);
  --color-muted-foreground: var(--muted-foreground);
  /* ... */
}

:root {
  --primary: oklch(0.205 0 0);
  --muted-foreground: oklch(0.556 0 0);
  /* ... */
}
```

### Adding a custom token

To add a new colour or spacing token, add it to `globals.css` — not to a config file:

```css
@theme inline {
  --color-brand: var(--brand);
}
:root {
  --brand: oklch(0.6 0.2 250);
}
```

Then use it as a Tailwind class: `className="text-brand bg-brand/10"`.

### PostCSS

`postcss.config.mjs` uses `@tailwindcss/postcss` — the Tailwind 4 PostCSS plugin. Never replace it with `tailwindcss` (the v3 plugin) or add `autoprefixer`.

---

## 4. shadcn/ui — adding and using components

### Config (`components.json`)
- Style: `new-york`
- Base colour: `zinc`
- Icon library: `lucide-react`
- CSS variables: enabled
- Path alias: `@/components/ui`

### Adding a component

```bash
bunx shadcn@latest add <component-name>
# Examples:
bunx shadcn@latest add dialog
bunx shadcn@latest add data-table
bunx shadcn@latest add form
```

This writes to `apps/web/components/ui/`. Never manually edit these files.

### Using components

```tsx
import { Button } from "@/components/ui/button";
import { Card, CardHeader, CardContent } from "@/components/ui/card";
import { Dialog, DialogTrigger, DialogContent } from "@/components/ui/dialog";
```

### Composing with `cn()`

```tsx
import { cn } from "@/lib/utils";

// Merge conditional classes safely
<div className={cn("rounded-md border p-4", isActive && "border-primary bg-primary/5")} />
```

### Custom variants with `cva`

```tsx
import { cva } from "class-variance-authority";

const statusBadge = cva("inline-flex items-center rounded-full px-2 py-0.5 text-xs font-medium", {
  variants: {
    status: {
      active: "bg-green-100 text-green-700",
      inactive: "bg-gray-100 text-gray-600",
      pending: "bg-yellow-100 text-yellow-700",
    },
  },
});
```

### Icons

Use `lucide-react` exclusively:

```tsx
import { Plus, Trash2, ChevronRight } from "lucide-react";
<Button><Plus className="size-4" /> Add item</Button>
```

---

## 5. Available packages

All packages below are already installed in `apps/web/package.json`. Do not install alternatives.

| Package | Use for | Import |
|---------|---------|--------|
| `zod` | Schema validation and form types | `import { z } from "zod"` |
| `date-fns` | Date formatting and arithmetic | `import { format, addDays } from "date-fns"` |
| `uuid` | Generating unique IDs | `import { v4 as uuidv4 } from "uuid"` |
| `lucide-react` | Icons | `import { Plus } from "lucide-react"` |
| `sonner` | Toast notifications | `import { toast } from "sonner"` |
| `cmdk` | Command palette / search | `import { Command } from "cmdk"` |
| `next-themes` | Dark/light mode | `import { ThemeProvider } from "next-themes"` |
| `@aws-sdk/client-s3` | S3 operations | `import { S3Client } from "@aws-sdk/client-s3"` |
| `@aws-sdk/s3-request-presigner` | Presigned URLs | `import { getSignedUrl } from "@aws-sdk/s3-request-presigner"` |
| `@repo/db` | Prisma client + all Prisma types | `import { prisma } from "@repo/db"` |
| `@repo/logger` | Structured logging | `import { createLogger } from "@repo/logger"` |
| `@repo/types` | Shared TypeScript types | `import type { Paginated } from "@repo/types"` |

Never add a package that duplicates one of these (e.g. `moment` when `date-fns` exists, `axios` when `fetch` is native, `nanoid` when `uuid` is installed).

---

## 6. Structured logging with `@repo/logger`

Use `@repo/logger` for all server-side logging. Never use `console.log` directly in production code paths — the logger emits structured JSON in production (required for CloudWatch metric filters) and human-readable output in dev.

```typescript
import { createLogger } from "@repo/logger";

const logger = createLogger("invoice-service");  // service name appears in every log line

// Info with context
logger.info({ invoiceId, userId }, "Invoice created");

// Warning
logger.warn({ attempt, maxAttempts }, "Retry attempt");

// Error — accepts Error object or context object
logger.error(error, "Failed to send invoice email");
logger.error({ invoiceId, reason }, "Payment declined");
```

The structured output (`{ level, time, service, ...context, msg }`) is what CloudWatch metric filters match against (`"level":"error"` → `AppErrorCount`, `"statusCode":5` → `Http5xxCount` — see [[observability]] section 1).

**Do not** use `console.log` for application events. Use `console.log` only inside `amplify.yml` build scripts.

---

## 7. Adding a new page

### Step 1 — Create the route file

```
app/(dashboard)/invoices/page.tsx         — list page
app/(dashboard)/invoices/[id]/page.tsx    — detail page
app/(dashboard)/invoices/new/page.tsx     — creation form
```

### Step 2 — Fetch data in the Server Component

```tsx
import { auth } from "@/auth";
import { prisma } from "@repo/db";
import { redirect } from "next/navigation";

export default async function InvoicesPage() {
  const session = await auth();
  if (!session) redirect("/login");

  const invoices = await prisma.invoice.findMany({
    where: { userId: session.user.id },
    orderBy: { createdAt: "desc" },
  });

  return <InvoiceList invoices={invoices} />;
}
```

### Step 3 — Create the feature component

```
components/invoices/invoice-list.tsx
components/invoices/invoice-card.tsx
components/invoices/invoice-form.tsx
```

Components never fetch data themselves — they receive it as props from the Server Component page.

---

## 8. Adding a new API endpoint

All API routes are Server-only. Never import API routes into client components.

```typescript
// app/api/invoices/route.ts
import { NextRequest, NextResponse } from "next/server";
import { auth } from "@/auth";
import { prisma } from "@repo/db";
import { createLogger } from "@repo/logger";
import { z } from "zod";

const logger = createLogger("api-invoices");

const createInvoiceSchema = z.object({
  amount: z.number().positive(),
  customerId: z.string().cuid(),
});

export async function GET(req: NextRequest) {
  const session = await auth();
  if (!session) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const invoices = await prisma.invoice.findMany({ where: { userId: session.user.id } });
  return NextResponse.json(invoices);
}

export async function POST(req: NextRequest) {
  const session = await auth();
  if (!session) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const body = await req.json().catch(() => null);
  const parsed = createInvoiceSchema.safeParse(body);
  if (!parsed.success) {
    return NextResponse.json({ error: "Invalid request", issues: parsed.error.issues }, { status: 400 });
  }

  const invoice = await prisma.invoice.create({
    data: { ...parsed.data, userId: session.user.id },
  });

  logger.info({ invoiceId: invoice.id }, "Invoice created");
  return NextResponse.json(invoice, { status: 201 });
}
```

**Pattern rules:**
- Always call `auth()` first and return 401 if no session (for protected endpoints)
- Always validate the request body with `zod` before touching the database
- Always use `@repo/logger` for significant events
- Always return typed JSON with appropriate HTTP status codes
- Never use `try/catch` around Prisma queries unless you need to handle specific errors — let Next.js catch unhandled exceptions

---

## 9. Server Actions (form mutations)

Server Actions are the recommended pattern for form mutations in this project. Use them instead of API routes when the mutation is triggered directly from a form or button.

### Basic pattern

```typescript
// lib/services/invoice-actions.ts
"use server";

import { auth } from "@/auth";
import { prisma } from "@repo/db";
import { createLogger } from "@repo/logger";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";
import { z } from "zod";

const logger = createLogger("invoice-actions");

const createInvoiceSchema = z.object({
  amount: z.coerce.number().positive(),
  customerId: z.string().cuid(),
});

export async function createInvoice(formData: FormData) {
  const session = await auth();
  if (!session) redirect("/login");

  const parsed = createInvoiceSchema.safeParse({
    amount: formData.get("amount"),
    customerId: formData.get("customerId"),
  });
  if (!parsed.success) {
    return { error: "Invalid input", issues: parsed.error.issues };
  }

  const invoice = await prisma.invoice.create({
    data: { ...parsed.data, userId: session.user.id },
  });

  logger.info({ invoiceId: invoice.id }, "Invoice created");
  revalidatePath("/invoices");
  redirect(`/invoices/${invoice.id}`);
}
```

### Wire to a shadcn Form

```tsx
// components/invoices/invoice-form.tsx
"use client";
import { useActionState } from "react";
import { createInvoice } from "@/lib/services/invoice-actions";

export function InvoiceForm() {
  const [state, action, pending] = useActionState(createInvoice, null);
  return (
    <form action={action}>
      <input name="amount" type="number" required />
      <input name="customerId" type="text" required />
      {state?.error && <p className="text-destructive text-sm">{state.error}</p>}
      <Button type="submit" disabled={pending}>
        {pending ? "Creating…" : "Create Invoice"}
      </Button>
    </form>
  );
}
```

### Rules
- Always call `auth()` as the first line — redirect to `/login` if no session
- Always validate with Zod before touching the database
- Call `revalidatePath()` or `revalidateTag()` after a mutation so the page data refreshes
- Do not use `redirect()` inside a `try/catch` block — it throws internally and the catch will swallow it
- Do not call `redirect()` inside a `try/catch` block in a Server Action — Next.js implements `redirect()` via a thrown error, which catch blocks intercept
- Keep Server Actions in `lib/services/` (not inline in components or page files)

---

## 10. Cron jobs (`/api/cron`)

EventBridge calls `POST /api/cron` on a schedule, sending `Authorization: Bearer <CRON_SECRET>`. The handler is already wired — add jobs inside the `try` block.

```typescript
// app/api/cron/route.ts — add your job inside the try block
try {
  // Each job should be independently idempotent
  await processOutstandingInvoices();
  await sendWeeklyDigests();
  await cleanupExpiredTokens();

  return NextResponse.json({ ok: true, durationMs: Date.now() - startedAt });
}
```

**Rules:**
- Every job must be **idempotent** — EventBridge has at-least-once delivery; running the job twice must not create duplicate data
- Never remove the `CRON_SECRET` validation at the top of the handler
- Keep individual jobs in `lib/services/` and import them into the cron handler — do not inline business logic in `route.ts`
- Add each new job name to a log line so CloudWatch shows which job ran

To change the schedule, update `var.schedule_expression` in `terraform/modules/eventbridge/variables.tf` (default: `rate(2 minutes)`). See [[iac-terraform]].

---

## 11. S3 presigned uploads

The `@aws-sdk/client-s3` and `@aws-sdk/s3-request-presigner` packages are pre-installed. Never proxy file uploads through the Next.js server — always use presigned URLs.

### Full upload flow

**Step 1 — Server Action or API route generates the presigned URL:**

```typescript
// lib/services/storage.ts
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
import { v4 as uuidv4 } from "uuid";

const s3 = new S3Client({
  region: process.env.S3_REGION!,
  credentials: {
    accessKeyId: process.env.S3_ACCESS_KEY_ID!,
    secretAccessKey: process.env.S3_SECRET_ACCESS_KEY!,
  },
});

export async function createUploadUrl(filename: string, contentType: string, userId: string) {
  const key = `uploads/${userId}/${uuidv4()}-${filename}`;
  const command = new PutObjectCommand({
    Bucket: process.env.S3_BUCKET_NAME!,
    Key: key,
    ContentType: contentType,
  });
  const url = await getSignedUrl(s3, command, { expiresIn: 3600 });
  return { url, key };
}
```

**Step 2 — Client Component calls the server and uploads directly:**

```tsx
"use client";
async function handleFileUpload(file: File) {
  // Get presigned URL from server
  const { url, key } = await fetch("/api/upload", {
    method: "POST",
    body: JSON.stringify({ filename: file.name, contentType: file.type }),
  }).then(r => r.json());

  // PUT directly to S3 — never proxy through Next.js
  await fetch(url, {
    method: "PUT",
    body: file,
    headers: { "Content-Type": file.type },
  });

  // Save the key to DB via another server call
  await saveFileRecord(key);
}
```

**Step 3 — API route validates and creates the presigned URL:**

```typescript
// app/api/upload/route.ts
export async function POST(req: NextRequest) {
  const session = await auth();
  if (!session) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const { filename, contentType } = await req.json();

  // Validate file type and name before generating URL
  const allowedTypes = ["image/jpeg", "image/png", "application/pdf"];
  if (!allowedTypes.includes(contentType)) {
    return NextResponse.json({ error: "File type not allowed" }, { status: 400 });
  }
  if (!filename || filename.includes("..")) {
    return NextResponse.json({ error: "Invalid filename" }, { status: 400 });
  }

  const { url, key } = await createUploadUrl(filename, contentType, session.user.id);
  return NextResponse.json({ url, key });
}
```

**Rules:**
- Always validate file type and name **server-side** before generating a presigned URL
- Store only the S3 **key** in the database — never the full pre-signed URL (it expires)
- Reconstruct the public URL at read time: `https://${bucket}.s3.${region}.amazonaws.com/${key}`
- Presigned URLs expire in 3600 seconds — generate them at request time, never cache them

---

## 12. Health endpoint (`/api/health`)

The health endpoint is pre-built. It pings the database with `SELECT 1` and returns:
- `200 { status: "healthy", checks: { database: { status: "up", latencyMs: N } } }` on success
- `503 { status: "unhealthy", checks: { database: { status: "down", error: "..." } } }` on failure

**Do not** add authentication to `/api/health` — it is whitelisted in `middleware.ts` and must be publicly accessible for Amplify health checks and uptime monitors.

**Do not** add business logic to the health endpoint. It checks infrastructure only.

---

## 13. Shared types (`@repo/types`)

Add cross-package types and Zod schemas to `packages/types/src/index.ts`. These are compiled to `dist/` before the Next.js build runs (via `prebuild` script).

```typescript
// packages/types/src/index.ts
export type ID = string;

export interface Paginated<T> {
  items: T[];
  total: number;
  page: number;
  pageSize: number;
}

// Add your domain types here
export interface InvoiceDTO {
  id: ID;
  amount: number;
  status: "draft" | "sent" | "paid";
  createdAt: string;
}
```

Import in `apps/web`:
```typescript
import type { Paginated, InvoiceDTO } from "@repo/types";
```

After changing `packages/types/src/index.ts`, run `bun run db:generate && bun run check-types` to verify the build chain.

---

## 14. Do not

| Antipattern | Why |
|-------------|-----|
| Add `"use client"` to a page that only renders data | Server Components are faster — only opt into client when you need interactivity |
| Call `fetch()` directly in a Client Component to your own API | Use Server Components, Server Actions, or `lib/services/` instead |
| `console.log` in production server code | Use `@repo/logger` — logs must be structured JSON for CloudWatch to parse |
| Import `@repo/db` or `prisma` in a Client Component | Prisma is Node.js only; it will crash the Edge/client bundle |
| Hard-code S3 bucket name or region | Read from `process.env.S3_BUCKET_NAME` and `process.env.S3_REGION` |
| Edit files in `components/ui/` manually | shadcn manages these; edits will be overwritten by the next `bunx shadcn@latest add` |
| Add a `tailwind.config.ts` file | Tailwind 4 uses CSS-first config in `globals.css`; a config file will conflict |
| Install `moment`, `axios`, `nanoid`, or other duplicates | `date-fns`, native `fetch`, and `uuid` are already installed |
| Define component functions inside `page.tsx` | Components go in `components/<domain>/`; pages are thin orchestrators only |
| Call external APIs directly from Client Components | Credentials would be exposed in the browser; use Server Actions or API routes |
| Store the full presigned S3 URL in the database | It expires in 3600s; store the key and reconstruct the URL at read time |
