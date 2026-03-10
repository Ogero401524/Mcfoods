# Mcfoods
Simple enterprise app gatewaysMpesa in v1, custom clone dynamic mod using codevibe.
# 🍔 McFoods — Production-Grade Food Ordering App

> Built with **Lovable** (CodeVibe Engineering) — React + Vite + Tailwind + Supabase

[![CI](https://github.com/Ogero401524/Mcfoods/actions/workflows/ci.yml/badge.svg)](https://github.com/Ogero401524/Mcfoods/actions/workflows/ci.yml)

---

## 🚀 Quick Start (Copy-Paste Ready)

### 1. Clone & Install

```bash
# Clone your repo from GitHub
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git

# Navigate into the project
cd YOUR_REPO

# Install all dependencies
npm install
```

**What this does:** Downloads the full project source and installs all 60+ packages (React, Supabase SDK, Recharts, Tailwind, shadcn/ui, etc.)

---

### 2. Run Locally

```bash
npm run dev
```

**What this does:** Starts a Vite dev server at `http://localhost:8080` with hot module replacement (HMR). Every file save instantly reflects in the browser.

---

### 3. Build for Production

```bash
npm run build
```

**What this does:** Compiles TypeScript, tree-shakes unused code, minifies CSS/JS, and outputs static files to `dist/`. This is what gets deployed.

---

### 4. Deploy (Free Options)

#### Option A: Lovable Publish (Easiest)
1. Open your project in Lovable
2. Click **Share → Publish**
3. Get a free `*.lovable.app` URL instantly

#### Option B: Vercel (Custom Domain)
```bash
npm i -g vercel
vercel
```
**What this does:** Deploys `dist/` to Vercel's CDN. Free tier includes custom domains + HTTPS.

#### Option C: Netlify
```bash
npm run build
# Drag & drop the `dist/` folder at https://app.netlify.com/drop
```

---

## 🏗️ Architecture Overview

```
src/
├── components/       # Reusable UI (MenuItemCard, AdminLayout, AppSidebar)
├── contexts/         # Global state (AuthContext, CartContext)
├── hooks/            # Custom hooks (useAdminCheck, useCart, useMobile)
├── integrations/     # Supabase client + auto-generated types
├── pages/            # Route pages (Menu, Cart, Checkout, Orders, Auth, Profile)
│   └── admin/        # Admin panel (Dashboard, Menu CRUD, Orders, Analytics)
└── lib/              # Utilities (cn() helper)

supabase/
├── functions/        # Edge Functions (mpesa-stk-push, mpesa-callback)
├── migrations/       # Database schema changes (auto-managed)
└── config.toml       # Supabase project config (auto-managed)
```

---

## 🔑 Key Features & How They Work

### Authentication (`AuthContext.tsx`)
```
signUp(email, password) → Creates account in Supabase Auth
signIn(email, password) → Returns JWT session token
signOut()              → Clears session from localStorage
```
**What this does:** Wraps the entire app in an auth provider. Any component can call `useAuth()` to get the current user, session, or trigger login/logout.

### Cart System (`CartContext.tsx`)
```
addItem(item)           → Adds to cart or increments quantity
removeItem(id)          → Removes item entirely
updateQuantity(id, qty) → Sets exact quantity (removes if ≤ 0)
clearCart()             → Empties cart after successful order
```
**What this does:** In-memory cart state shared across all pages. No database needed — resets on refresh (by design for food ordering).

### Admin Role Check (`useAdminCheck.ts`)
```
useAdminCheck() → { isAdmin: boolean, isLoading: boolean }
```
**What this does:** Queries `user_roles` table for `role = 'admin'`. The `AdminLayout` component uses this to gate access to `/admin/*` routes. Uses a `has_role()` security-definer function to prevent RLS recursion.

### M-Pesa Payment Flow
```
Customer clicks "Place Order"
  → Creates order in database
  → Calls mpesa-stk-push Edge Function
  → Safaricom sends STK prompt to customer's phone
  → Customer enters PIN
  → Safaricom calls mpesa-callback Edge Function
  → Order status updates to "preparing"
  → Customer sees real-time update via Supabase Realtime
```

### Real-Time Updates
```
supabase.channel('orders')
  .on('postgres_changes', { event: '*', schema: 'public', table: 'orders' }, callback)
  .subscribe()
```
**What this does:** Both customer Orders page and Admin Orders page subscribe to live database changes. Status badges update instantly without polling.

---

## 🗄️ Database Schema

| Table | Purpose |
|-------|---------|
| `profiles` | User name, phone, delivery address |
| `user_roles` | Admin/user role assignments (separate from profiles for security) |
| `menu_categories` | Food categories with sort order |
| `menu_items` | Menu items with price, image, availability, category FK |
| `orders` | Customer orders with status, payment, M-Pesa receipt |
| `order_items` | Line items linking orders to menu items |

---

## 🔒 Security Model

- **RLS (Row Level Security)** on all tables
- **Admin actions** validated server-side via `has_role()` function
- **M-Pesa callback** uses service role key (never exposed to client)
- **JWT verification** on all authenticated Edge Functions
- **No secrets in code** — all API keys stored as Supabase secrets

---

## 🛠️ Environment Variables

These are auto-configured by Lovable Cloud:

| Variable | Purpose |
|----------|---------|
| `VITE_SUPABASE_URL` | Backend API endpoint |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Client-side anon key |
| `MPESA_CONSUMER_KEY` | Daraja API key (Edge Function secret) |
| `MPESA_CONSUMER_SECRET` | Daraja API secret (Edge Function secret) |
| `MPESA_PASSKEY` | STK Push passkey (Edge Function secret) |
| `MPESA_SHORTCODE` | Business shortcode (Edge Function secret) |

---

## 📦 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 + TypeScript + Vite |
| Styling | Tailwind CSS + shadcn/ui + CSS variables |
| State | React Context + TanStack React Query |
| Backend | Supabase (Postgres + Auth + Storage + Realtime) |
| Payments | M-Pesa Daraja API via Edge Functions |
| Charts | Recharts |
| Routing | React Router v6 |

---

## 🧪 Testing

```bash
# Run tests once
npm test

# Watch mode
npm run test:watch
```

---

## ⚙️ Continuous Integration

This project uses **GitHub Actions CI** (`.github/workflows/ci.yml`).

The workflow runs automatically on every **push** and **pull request**:

| Step | Command | Behaviour |
|------|---------|-----------|
| Install | `npm ci` / `npm install` | Uses lockfile when present |
| Lint | `npm run lint` | Skipped gracefully if script is absent |
| Test | `npm test` | Skipped gracefully if script is absent |
| Build | `npm run build` | **Required** — workflow fails if build fails |

Dependencies are cached between runs for faster feedback.

---

## 📋 Common CodeVibe Prompts

Use these prompts in Lovable to extend the app:

| Prompt | What it builds |
|--------|---------------|
| "Add a search bar to the menu page with real-time filtering" | Search component with debounced input |
| "Add order notifications using browser push notifications" | Service worker + notification API |
| "Add a ratings and reviews system for menu items" | New table + star rating UI + average display |
| "Add a driver tracking page with live map" | Geolocation + Realtime broadcasts + map UI |
| "Add email receipts after successful payment" | Edge function + email service integration |
| "Make the app installable as a PWA" | Manifest + service worker + offline support |

---

Built with ❤️ using [Lovable](https://lovable.dev) — the AI-powered full-stack builder.
