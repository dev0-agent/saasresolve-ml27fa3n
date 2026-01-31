# SaaSResolve

> Unified bug tracking for your SaaS portfolio.

SaaSResolve is a centralized dashboard designed for indie developers and small teams to manage issues across multiple applications in one place. Stop switching contexts and start resolving.

## Tech Stack

- **Framework**: [TanStack Start](https://tanstack.com/start/latest) (React, SSR)
- **Routing**: TanStack Router
- **Database**: SQLite (via LibSQL/Better-SQLite3)
- **ORM**: Drizzle ORM
- **Styling**: Tailwind CSS

## Features

- **Multi-Project Support**: Manage unlimited projects from a single sidebar.
- **Unified Dashboard**: See all critical issues across your entire portfolio at a glance.
- **Fast Issue Tracking**: Create, prioritize, and resolve bugs with minimal clicks.
- **Server-Side Rendering**: Fast initial loads and SEO-friendly structure.

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/saasresolve.git
   cd saasresolve
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   pnpm install
   ```

3. **Setup Database**
   ```bash
   npm run db:push
   # Ensures Drizzle schema is applied to the local SQLite db
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000) to view the app.

## Documentation

- [TASKLIST.md](./TASKLIST.md) - Tracking project progress.
- [LEARNINGS.md](./LEARNINGS.md) - Technical decisions and learnings.
- [.dev0/RULES.md](./.dev0/RULES.md) - AI Coding Agent rules.