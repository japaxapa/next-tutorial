# Next.js Dashboard Course Project

> **Project status: learning project based on the official Next.js App Router Dashboard course.**  
> This repository contains a partially implemented dashboard application built by following the Next.js Learn course. It is more than an empty scaffold, but it should not be presented as a fully finished or independently designed production application.

## Overview

The project is an educational business dashboard for managing customers and invoices. It demonstrates Next.js App Router concepts such as nested layouts, server components, server-side data fetching, streaming with Suspense, URL-based search and pagination, server actions, form validation, and PostgreSQL queries.

The landing page is the course's Acme example. The dashboard includes an overview page and an invoice-management flow. Some routes and authentication-related UI remain incomplete or are still placeholders.

## Technology stack

- **Next.js 15 canary** — App Router and server-side rendering features
- **React 19 release candidate**
- **TypeScript 5**
- **Tailwind CSS 3** — utility-first styling
- **Vercel Postgres** — PostgreSQL access through `@vercel/postgres`
- **Zod** — server-side form data validation
- **NextAuth 5 beta** — included as a dependency; the inspected login form is currently presentation-only
- **Heroicons** — interface icons
- **bcrypt** — included as a dependency
- **use-debounce** — included as a dependency

## Features and implementation observed

### Dashboard overview

- Dashboard route with summary cards.
- Revenue chart and latest-invoices sections.
- Suspense boundaries with skeleton fallbacks for independently loaded dashboard sections.
- Data access helpers for revenue, invoice totals, customer totals, and latest invoices.

### Invoice management

- Invoice listing backed by PostgreSQL queries.
- Search across customer name, email, amount, date, and invoice status.
- Pagination using URL search parameters.
- Create and update invoice forms.
- Delete invoice action.
- Invoice status display for paid and pending invoices.
- Currency and date formatting helpers.

### Data and server-side operations

- PostgreSQL queries are defined in server-side data helpers.
- Server Actions handle invoice creation, updates, and deletion.
- Zod schemas validate submitted invoice fields.
- Successful mutations revalidate the invoice route; create and update actions redirect back to the invoice list.
- Invoice amounts are converted to cents before persistence.
- Placeholder data is provided for users, customers, invoices, and revenue.

### Layout and interface

- App Router root layout and nested dashboard layout.
- Responsive dashboard side navigation.
- Tailwind-based responsive interface.
- Reusable UI elements, charts, tables, pagination, and loading skeletons.

## Current limitations and incomplete areas

The following points are based on the source files inspected and should not be mistaken for completed functionality:

- The customer dashboard route currently renders a placeholder message.
- The login form contains email/password fields but does not currently submit to an authentication action.
- The dashboard side navigation includes a sign-out form/button without a wired sign-out action in the inspected component.
- Authentication-related packages are present, but a working authentication configuration and protected-route flow were not verified.
- The project uses course-provided sample data and educational examples.
- No automated test setup was identified in the inspected project configuration.
- This repository is a course exercise and not evidence of a production-ready invoicing system.

## Getting started

### Prerequisites

- Node.js compatible with the project's Next.js version
- pnpm (the repository includes pnpm overrides) or another compatible package manager
- A configured Vercel Postgres database and the required environment variables for database-backed pages and actions

### Install dependencies

```bash
pnpm install
```

### Run the development server

```bash
pnpm dev
```

Open the local URL printed by Next.js in the terminal.

## Available scripts

| Command | Description |
| --- | --- |
| `pnpm dev` | Starts the Next.js development server with Turbo. |
| `pnpm build` | Builds the Next.js application. |
| `pnpm start` | Starts the production server after a successful build. |

## Repository structure

The application uses the Next.js App Router:

- `app/page.tsx` — course landing page.
- `app/dashboard/layout.tsx` — shared dashboard layout and side navigation.
- `app/dashboard/(overview)/page.tsx` — dashboard overview.
- `app/dashboard/invoices/` — invoice listing and creation routes.
- `app/dashboard/customers/page.tsx` — customer route, currently a placeholder.
- `app/lib/actions.ts` — server actions for invoice mutations.
- `app/lib/data.ts` — PostgreSQL data-fetching functions.
- `app/lib/definitions.ts` — TypeScript data types.
- `app/lib/placeholder-data.ts` — sample data used by the course.
- `app/ui/` — reusable dashboard components, tables, forms, charts, navigation, and skeletons.
- `next.config.ts` — Next.js configuration.
- `tailwind.config.ts` and `postcss.config.js` — styling tool configuration.

## Learning outcomes demonstrated by the current code

- Structuring a multi-route application with the Next.js App Router.
- Using nested layouts and shared navigation.
- Fetching data in asynchronous Server Components.
- Loading independent UI sections with Suspense and skeleton fallbacks.
- Reading search and pagination state from URL parameters.
- Querying PostgreSQL from server-side modules.
- Performing mutations with Server Actions.
- Validating form data with Zod.
- Revalidating cached route data after mutations.
- Building responsive interfaces with Tailwind CSS.

## Notes

This README describes the implementation visible in the repository, not every feature covered by the upstream course curriculum. Update the feature and limitation sections as the code changes. For the original learning material, see the [Next.js Learn Dashboard course](https://nextjs.org/learn).
