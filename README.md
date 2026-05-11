# unified-workflow-hub-small-scale

A lightweight internal workflow system that allows organizations to create, approve, assign, and track work requests across multiple tools. Integrates with Slack, Jira, Google Docs, and Okta.

## Tech Stack

- **React 19** + **Vite** - UI framework and build tool
- **TanStack Router** - Type-safe routing with SSR support
- **TanStack Query** - Server state management
- **tRPC** - End-to-end type-safe APIs
- **Better Auth** - Authentication framework
- **Drizzle ORM** - TypeScript-first database ORM
- **PostgreSQL** - Database engine
- **Tailwind CSS v4** - Utility-first CSS
- **shadcn/ui** - UI component primitives
- **Zod** - Schema validation
- **Sentry** - Error tracking and monitoring
- **Prometheus** - Metrics collection
- **Ultracite** - Linting and formatting
- **Vitest** - Testing framework

## Project Structure

```
unified-workflow-hub-small-scale/
└── src/
    ├── auth/           # Better Auth configuration
    ├── components/     # UI components (shadcn + custom)
    │   └── ui/         # shadcn/ui primitives
    ├── db/             # Drizzle schema and database client
    ├── env/            # Environment variable schemas
    ├── hooks/          # Custom React hooks
    ├── lib/            # Utilities (auth client, UI utils)
    ├── observability/  # Monitoring interfaces (Sentry, Prometheus, Logger)
    ├── routes/         # TanStack Router route components
    │   ├── api/        # API route handlers (trpc, auth)
    │   ├── __root.tsx  # Root layout
    │   ├── dashboard.tsx
    │   ├── index.tsx   # Landing page
    │   └── login.tsx
    ├── styles/         # Global CSS styles
    ├── functions/      # Server-side logic
    ├── middleware/     # Express middleware (auth)
    └── router.ts      # tRPC router definition
```

## Features

- **Request Management** - Create, view, and manage work requests (HR, IT, General types)
- **Workflow State Machine** - Deterministic request lifecycle (Created → Approved → In Progress → Completed, with Rejected branch)
- **Authentication** - Okta SSO via Better Auth
- **Integrations** - Slack notifications, Jira sync, Google Docs generation
- **Observability** - Sentry error tracking, Prometheus metrics, file-based logging
- **Type Safety** - Full-stack TypeScript with tRPC and Zod validation

## Getting Started

### 1. Install dependencies

```bash
bun install
```

### 2. Configure environment

Copy `.env.example` to `.env` and configure your database and integration settings:

```bash
cp .env.example .env
```

### 3. Start the database

```bash
bun run db:start
```

### 4. Push database schema

```bash
bun run db:push
```

### 5. Run development server

```bash
bun run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the application.

## Database Commands

```bash
bun run db:push       # Push schema changes to database
bun run db:generate    # Generate Drizzle client
bun run db:migrate     # Run migrations
bun run db:studio      # Open Drizzle Studio UI
bun run db:start       # Start PostgreSQL via Docker
bun run db:stop        # Stop PostgreSQL container
bun run db:down        # Remove PostgreSQL container
bun run db:watch       # Watch mode for Docker
```

## Code Quality

```bash
bun run check          # Run Ultracite (linting + formatting check)
bun run fix            # Auto-fix linting and formatting issues
bun run check-types    # TypeScript type checking
```

## Testing

```bash
bun test               # Run Vitest tests
```

## Available Scripts

| Script                | Description                        |
| --------------------- | ---------------------------------- |
| `bun run dev`         | Start development server           |
| `bun run build`       | Build for production               |
| `bun run serve`       | Preview production build           |
| `bun run check`       | Run linting and formatting checks  |
| `bun run fix`         | Auto-fix linting/formatting issues |
| `bun run check-types` | TypeScript type checking           |
| `bun run db:push`     | Push database schema               |
| `bun run db:generate` | Generate database client           |
| `bun run db:migrate`  | Run migrations                     |
| `bun run db:studio`   | Open database studio               |
| `bun run db:start`    | Start PostgreSQL container         |
| `bun run db:stop`     | Stop PostgreSQL container          |
| `bun run db:down`     | Remove PostgreSQL container        |
| `bun test`            | Run test suite                     |

## Environment Variables

Required variables in `.env`:

- `DATABASE_URL` - PostgreSQL connection string
- `OKTA_*` - Okta SSO configuration
- `SLACK_*` - Slack integration tokens
- `JIRA_*` - Jira integration credentials
- `GOOGLE_*` - Google Docs API credentials
- `SENTRY_DSN` - Sentry error tracking (optional)
