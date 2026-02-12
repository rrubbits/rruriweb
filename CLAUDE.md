# CLAUDE.md

## Project Overview

**OSUMITUKI** (ミツキルリのオスミツキ) is a fan site for the artist Mituki Ruri. It is a Next.js fullstack application for managing and displaying event schedules, with AI-powered text parsing to create posts from natural language Japanese event descriptions.

- **Live deployment:** Vercel (Tokyo function region)
- **Database/Auth:** Supabase (PostgreSQL)
- **Project name in code:** `rruri2`

## Tech Stack

| Layer          | Technology                                         |
| -------------- | -------------------------------------------------- |
| Framework      | Next.js 14.2.3 (App Router, Server Components)     |
| Language       | TypeScript 5.4.5 (strict mode), some `.js`/`.jsx`  |
| UI             | React 18, Tailwind CSS 3.4.4                       |
| State          | Zustand 4.5.2 (user profile store)                 |
| Forms          | React Hook Form 7.51.4 + Zod 3.23.8               |
| Database       | Supabase (PostgreSQL) via `@supabase/supabase-js`  |
| Auth           | Supabase Auth via `@supabase/ssr`                  |
| AI             | OpenAI GPT-4o (event text parsing)                 |
| Date/Time      | date-fns 3.6.0 + date-fns-tz 3.1.3                |
| Icons          | Heroicons 2.1.3                                    |
| Calendar       | react-big-calendar 1.12.2                          |
| Testing        | Jest 29.7.0 + React Testing Library                |
| Linting        | ESLint (next/core-web-vitals)                      |

## Commands

```bash
npm run dev      # Start development server (localhost:3000)
npm run build    # Production build
npm run start    # Start production server
npm run lint     # Run ESLint
npm test         # Run Jest tests
```

## Project Structure

```
src/
├── app/                        # Next.js App Router
│   ├── layout.tsx              # Root layout (ResponsiveLayout wrapper)
│   ├── page.tsx                # Home page
│   ├── error.tsx               # Global error boundary
│   ├── loading.tsx             # Global loading state
│   ├── not-found.tsx           # 404 page
│   ├── globals.css             # Global styles
│   ├── _actions/               # Server Actions (CRUD for posts)
│   │   └── posts.ts            # addPost, deletePost, updatePost, trashPost
│   ├── _functions/             # Server-side data fetching
│   │   ├── auth.ts             # getUser, getUserProfile
│   │   └── post.ts             # getPosts, getPostsOfToday, getPost (with caching)
│   ├── _components/            # Shared app components
│   ├── admin/                  # Admin panel (post creation/management)
│   ├── api/                    # API routes
│   │   ├── posts/              # GET endpoints: /posts, /today, /future, /past
│   │   ├── parseText/          # POST: OpenAI text parsing
│   │   └── revalidate/today/   # Cron-triggered cache revalidation
│   ├── auth/                   # Auth pages (login, signup, callback)
│   ├── calendar/               # Calendar view
│   ├── schedule/               # Main schedule view (with modal routes)
│   ├── parse/                  # Text parsing UI
│   ├── profile/                # User profile page
│   └── settings/               # User settings (email, password, profile, logout)
├── components/                 # Layout components
│   ├── ResponsiveLayout.jsx    # Main layout (sidebar + content)
│   ├── Sidebar.jsx             # Desktop sidebar navigation
│   ├── NavigationBarMobile.jsx # Mobile navigation bar
│   └── SidebarButton.tsx       # Sidebar button component
├── lib/
│   └── database.types.ts       # Auto-generated Supabase TypeScript types
├── store/
│   └── index.ts                # Zustand store (user profile state)
└── utils/
    ├── date.ts                 # Date formatting utilities (Asia/Tokyo timezone)
    └── supabase/
        ├── server.ts           # Server-side Supabase clients (createClient, createServerClient)
        ├── browser.ts          # Browser-side Supabase client (createBrowserClient)
        └── middleware.ts       # Auth session refresh middleware
```

### Other Root Files

```
middleware.ts          # Next.js middleware (HTTPS redirect, session refresh)
next.config.mjs       # Next.js config (images domain for Supabase storage)
tailwind.config.ts     # Tailwind CSS configuration
jest.config.ts         # Jest test configuration
vercel.json            # Vercel cron job (daily revalidation at 15:00 UTC)
supabase/              # Supabase local config (config.toml)
```

## Architecture & Patterns

### Data Flow

1. **Server Components** (default) fetch data via `_functions/` using Supabase queries
2. **`unstable_cache()`** wraps data fetching with cache tags (`posts`, `post`, `today`)
3. **Server Actions** in `_actions/posts.ts` handle mutations (add/delete/update/trash)
4. After mutations, **`revalidateTag()`** invalidates relevant caches
5. A **Vercel cron job** (`0 15 * * *` UTC) hits `/api/revalidate/today` to refresh "today" posts daily

### Authentication Flow

1. Supabase Auth handles signup/login at `/auth/`
2. `middleware.ts` runs `updateSession()` to refresh tokens on every request
3. Server-side auth checks use `getUser()` and `getUserProfile()` from `_functions/auth.ts`
4. `createServerClient()` (cookie-based) is used for authenticated operations
5. `createClient()` (non-cookie, anon key) is used for public data reads

### Supabase Client Usage

- **`createClient()`** — basic client with anon key, no cookie handling. Used in `_functions/post.ts` for cached reads.
- **`createServerClient()`** — cookie-based server client for authenticated operations (mutations, user data). Used in `_actions/` and `_functions/auth.ts`.
- **`createBrowserClient()`** — browser-side client for client components.

### Routing

- Uses Next.js **App Router** with file-based routing
- **Parallel routes** at `/schedule/@modal/(.)post/[id]/` for modal overlays
- **Dynamic segments** `[id]` and `[uuid]` for post detail pages
- Directories prefixed with `_` (`_actions`, `_functions`, `_components`) are private (not routable)

### State Management

- **Zustand** store in `src/store/index.ts` holds user profile state
- Profile data: `{ id, email, name, introduce, avatar_url }`

## Database Schema

Three main tables in Supabase PostgreSQL:

### `posts`
| Column           | Type             | Notes                          |
| ---------------- | ---------------- | ------------------------------ |
| id               | number           | Auto-increment PK              |
| uuid             | string           | Unique identifier for URLs     |
| title            | string           | Required                       |
| content          | string           | Required                       |
| timestamp_begin  | string (ISO)     | Event start time               |
| timestamp_end    | string (ISO)     | Event end time (nullable)      |
| location         | string           | Nullable                       |
| ticket_url       | string           | Nullable                       |
| user_id          | string           | FK to auth.users               |
| profile_id       | string           | FK to profiles                 |
| created_at       | string           | Auto-set                       |
| updated_at       | string           | Nullable                       |
| deleted_at       | string           | Soft delete (nullable)         |

### `profiles`
| Column     | Type   | Notes              |
| ---------- | ------ | ------------------ |
| id         | string | PK, FK to auth.users (1:1) |
| email      | string | Required           |
| name       | string | Nullable           |
| avatar_url | string | Nullable           |
| introduce  | string | Nullable           |

### `locations`
| Column     | Type   |
| ---------- | ------ |
| id         | number |
| created_at | string |

To regenerate types after schema changes:
```bash
npx supabase gen types typescript --project-id fkqlrkbkiejnfrnbpcds > ./src/lib/database.types.ts
```

## Environment Variables

| Variable                         | Required | Description                    |
| -------------------------------- | -------- | ------------------------------ |
| `NEXT_PUBLIC_SUPABASE_URL`       | Yes      | Supabase project URL           |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY`  | Yes      | Supabase anonymous/public key  |
| `OPENAI_API_KEY`                 | Yes      | OpenAI API key (text parsing)  |
| `CRON_SECRET`                    | Yes      | Bearer token for cron endpoint |

## Date & Timezone Handling

All dates use **Asia/Tokyo** timezone. Key utilities in `src/utils/date.ts`:

- `timeZone_tokyo` — constant `'Asia/Tokyo'`
- `startOfDayInTimeZone(date, timeZone)` — returns start of day in the given timezone
- `localedDateStringFrom(isoString, options)` — formats to Japanese locale (e.g., `"1/15 (水)"`)
- `timeStringFrom(isoString, options)` — extracts `HH:mm` in Tokyo time
- `dateStringFrom(isoString, options)` — formats to `yyyy-MM-dd`
- `isoStringFromStrings(dateStr, timeStr)` — combines date/time strings into ISO with `+09:00` offset

## Testing

- Jest with `next/jest` integration and jsdom environment
- Coverage collected with v8 provider, output to `coverage/`
- Test files use `.test.js` extension alongside the modules they test
- Existing tests cover date utility functions

Run tests:
```bash
npm test
```

## Coding Conventions

- **File naming:** Components use PascalCase (`.tsx`/`.jsx`), utilities use camelCase (`.ts`/`.js`)
- **Path aliases:** Use `@/*` to reference `src/*` (e.g., `import { createClient } from '@/utils/supabase/server'`)
- **Server vs Client components:** Default is server; add `'use client'` directive at top when client-side interactivity is needed
- **Server Actions:** Marked with `'use server'` directive, located in `_actions/`
- **Server-only code:** `_functions/` files import `'server-only'` to prevent accidental client bundling
- **Comments:** Mix of Japanese and English; inline comments often in Japanese
- **Post soft-deletion:** Posts are soft-deleted by setting `deleted_at` timestamp; queries filter with `.is('deleted_at', null)`
- **Cache invalidation:** After any post mutation, call `revalidateTag('post')` and `revalidateTag('post/' + uuid)`
- **Error handling:** Console logging with tagged prefixes like `[functionName]`
- **Type definitions:** Database types are auto-generated; domain types (DTOs) are defined alongside the code that uses them
- **ESLint:** Uses `next/core-web-vitals` preset with no additional custom rules
- **React Strict Mode:** Disabled (`reactStrictMode: false` in next.config.mjs)
