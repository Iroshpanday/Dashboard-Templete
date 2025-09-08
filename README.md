<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/9113740/201498864-2a900c64-d88f-4ed4-b5cf-770bcb57e1f5.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/9113740/201498152-b171abb8-9225-487a-821c-6ff49ee48579.png">
</picture>

<div align="center"><strong>TanStack Dashboard Template (Auth-Agnostic)</strong></div>
<div align="center">Built with TanStack Start • Tailwind CSS v4 • Shadcn UI</div>
<br />
<div align="center">
  <a href="https://github.com/Iroshpanday/Dashboard-Templete">View on GitHub</a>
</div>

---

## 🚀 Overview

This is a flexible, modern, and clean dashboard starter template built with:

- **TanStack Start** – Full-stack React framework
- **Tailwind CSS v4** – Responsive utility-first design
- **Shadcn UI** – Accessible and customizable UI components
- **TanStack Table**, **React Query**, **React Form**, **Zod**, and more

> 🛡️ **Better Auth has been removed**, so you can integrate any authentication provider (e.g. [NextAuth.js](https://next-auth.js.org), Supabase, Auth0, Clerk, or a custom solution).

---

## 📄 Pages

| Page                  | Features                                                                 |
|------------------------|--------------------------------------------------------------------------|
| `/dashboard`           | Dashboard layout with Recharts graphs and responsive UI                 |
| `/dashboard/products`  | TanStack Table with server-side pagination, filters, and search         |
| `/dashboard/settings`  | Settings form using TanStack React Form + Zod                           |
| `/404`                 | Custom "Not Found" page                                                  |

---

## 📁 Feature-Based Folder Structure

```plaintext
src/
├── routes/                # File-based routing via TanStack Router
│   ├── __root.tsx         # Root layout
│   ├── index.tsx          # Landing page
│   ├── dashboard/         # Main dashboard routes
│   │   ├── route.tsx      # Dashboard layout
│   │   ├── index.tsx      # Dashboard overview
│   │   ├── products.tsx   # Product table
│   │   └── settings.tsx   # Settings form

├── components/            # Shared + UI components
│   ├── ui/                # Shadcn UI primitives
│   ├── app-sidebar.tsx    # Sidebar with menu
│   ├── user-nav.tsx       # User profile dropdown
│   └── path-breadcrumbs.tsx

├── features/              # Feature modules
│   ├── overview/
│   ├── products/
│   └── settings/

├── hooks/                 # Custom hooks
├── lib/                   # Core utilities
├── data/                  # API and data fetching logic
├── styles/                # Tailwind & global CSS
└── utils/                 # Reusable helper functions
