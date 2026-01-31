# Task List

This file shows the current progress of all tasks in this project.
It is automatically updated by dev0 as tasks are completed.

---

## Phase 1

- [ ] ⏳ **Initialize TanStack Start Project**
  Scaffold a new TanStack Start application. Configure Tailwind CSS. Set up the basic folder structure (`app/routes`, `app/components`, `app/utils`). Ensure the development server runs correctly.

- [ ] ⏳ **Database Setup & Schema Definition**
  Install Drizzle ORM and `better-sqlite3` (or `libsql`). Create the database schema with two main tables: `projects` (id, name, description, created_at) and `issues` (id, project_id, title, description, status, priority, created_at). Set up the database connection utility in `app/utils/db.ts`.

- [ ] ⏳ **Implement App Layout & Navigation**
  Create the root layout component in `app/routes/__root.tsx`. Implement a responsive sidebar or header navigation that includes links to 'Dashboard' and a placeholder for 'Projects'. Use Tailwind for styling.

## Phase 2

- [ ] ⏳ **Project Management Backend (Server Functions)**
  Create TanStack Server Functions for Project CRUD operations: `getProjects`, `createProject`, `updateProject`, and `deleteProject`. Ensure input validation (e.g., using Zod) is implemented within the server functions.

- [ ] ⏳ **Projects List & Creation UI**
  Implement the `/projects` route. Use the `getProjects` loader to fetch data. Create a UI to list existing projects and a form (using `useServerFn`) to add new SaaS projects. Handle pending and error states.

- [ ] ⏳ **Issue Management Backend (Server Functions)**
  Create Server Functions for Issue CRUD: `getIssuesByProject`, `createIssue`, `updateIssueStatus`, and `deleteIssue`. Define Zod schemas for issue creation (title, priority, description).

- [ ] ⏳ **Project Detail & Issue List UI**
  Implement the dynamic route `app/routes/projects/$projectId.tsx`. Display project details and a list of associated issues. Include a form to create new issues for this project. Use the server functions created in task-6.

## Phase 3

- [ ] ⏳ **Unified Dashboard Implementation**
  Build the home route (`/`). Create a server function `getAllCriticalIssues` that fetches high-priority issues across *all* projects. Display these in a 'Needs Attention' card view on the dashboard.

- [ ] ⏳ **Issue Filtering and Sorting**
  Add client-side or server-side filtering to the Project Detail view. Allow users to filter by Status (Open, Resolved) and Sort by Priority. Update the UI to reflect these controls.

## Phase 4

- [ ] ⏳ **UI Polish: Badges and Transitions**
  Create reusable UI components for Status Badges (Green for Resolved, Red for Critical, etc.) and Priority indicators. Add simple transitions for list items appearing/disappearing.

- [ ] ⏳ **Empty States and Error Boundaries**
  Implement nice-looking empty states for projects with no issues and the dashboard when no projects exist. Add Error Boundaries to routes to handle database connection failures or 404s gracefully.

---

_Last updated by dev0 automation_
