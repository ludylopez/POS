# 🍔 Bite POS (Point of Sale)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Bite POS** is a cloud-native Point of Sale system designed for multi-location F&B businesses. Unlike standard POS demos, this project implements strict **multi-tenancy** at the database level, ensuring data isolation between different restaurants using PostgreSQL Row Level Security (RLS).

Built with Next.js 16 (App Router), React 19, TypeScript, and Tailwind CSS 4 on the frontend, backed by Supabase (PostgreSQL with Row Level Security).

---

### 🚀 Try It

Live demo: **[bite-pos.vercel.app](https://bite-pos.vercel.app)** — demo instance, sign-up required.

---

### 🏁 Getting Started

**Prerequisites:** Node.js 20+, a [Supabase](https://supabase.com) project.

1. Clone and install:

   ```bash
   git clone https://github.com/NasserAlbusaidi/bite-pos.git
   cd bite-pos
   npm install
   ```

2. Create `.env.local` with your Supabase credentials (see `env.example`; values are in your Supabase dashboard under Settings > API):

   ```bash
   NEXT_PUBLIC_SUPABASE_URL=https://<your-project-ref>.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=<your-anon-key>
   ```

3. Apply the database schema by running the SQL files in `supabase/migrations/` (in order) against your Supabase project, e.g. via the SQL editor in the dashboard.

4. Run the dev server:

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000).

Other scripts: `npm run build` (production build), `npm start` (serve the build), `npm run lint`.

---

### 🏗️ Architecture Highlights

#### 1. Multi-Tenant Data Isolation
Instead of logical software checks, data security is enforced by the database engine.
- **Implementation:** Custom PostgreSQL RLS policies ensuring users can only query data linked to their `restaurant_id`.
- **Auth:** Hybrid authentication system linking Supabase Auth Users (Owners) with PIN-based local auth (Staff).

#### 2. Database Schema (PostgreSQL)
The system relies on relational integrity for complex order flows.
- **Core Entities:** `Restaurant` -> `Menu_Category` -> `Menu_Item`.
- **Order Flow:** Transactional integrity maintained via Foreign Key constraints and `ON DELETE CASCADE` policies.
- **Performance:** Indexed queries on `restaurant_id` and `created_at` for rapid dashboard reporting.

#### 3. Frontend State (React + Context)
- **Global Store:** `RestaurantContext` handles the hydration of tenant settings (Currency, Taxes, Rules) across the application.
- **Optimistic UI:** Next.js App Router for server-side initial data fetching.

---

### 🚀 Roadmap
- [x] **Core Schema:** Multi-tenant database design with RLS.
- [x] **Auth System:** Owner vs. Staff role separation.
- [x] **Menu Management:** Category and Item CRUD operations.
- [ ] **Offline Sync:** LocalStorage queue for order processing without internet.
- [ ] **Analytics:** Sales reporting dashboard using PostgreSQL Aggregation.

---

### Database Schema
*(Visual representation of the SQL migration files)*
`Restaurant` 1:N `UserProfile`
`Restaurant` 1:N `Order`
`Order` 1:N `OrderItem`

---

### 📄 License

MIT — see [LICENSE](LICENSE).
