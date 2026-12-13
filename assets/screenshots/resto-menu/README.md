# Resto Menu System

**Project Initiated**: June 9, 2026  
**Documentation Generated**: December 13, 2026  

**Resto Menu System** is a local-first restaurant menu, QR table ordering, live kitchen display, and daily finance web application built with **Next.js 15**, **React 19**, and **Local PostgreSQL**. Guests scan a table QR code on shop Wi-Fi to browse dishes, customize modifiers, and send orders without creating an account. Incoming orders stream in real time via **Server-Sent Events (SSE)** to the kitchen board (`/staff`), cashier ledger (`/finance`), and each guest's live order status tracker (`/status`), while managers control dishes, photos, pricing, and printable table QR cards from `/admin` and `/qr`.

---

## Screenshots

| Customer Menu (Mobile) | Live Order Status (Mobile) |
| :---: | :---: |
| ![Customer Menu Mobile](./public/screenshots/customer-menu-mobile.png) | ![Order Status Mobile](./public/screenshots/order-status-mobile.jpeg) |

| Kitchen Display Board (`/staff`) | Menu Admin (`/admin`) |
| :---: | :---: |
| ![Kitchen Board](./public/screenshots/kitchen-board-staff.jpeg) | ![Menu Admin](./public/screenshots/menu-admin.png) |

| QR Print Studio (`/qr`) | Live Order Status (Desktop) |
| :---: | :---: |
| ![QR Tables Admin](./public/screenshots/qr-tables-admin.png) | ![Order Status Desktop](./public/screenshots/order-status-desktop.jpeg) |

---

## Key Features

- **Guest QR Ordering & Customization (`/`)**:
  - Zero-login walk-in ordering from table-scoped links (`/?table=7`) with sticky category navigation and responsive desktop sidebar / mobile slide-up cart.
  - **Interactive Modifier Dialog**: Supports required single-choice groups (e.g., rice choice, spice level) and capped multi-select add-ons with live calculated pricing and inline validation.
  - **Server-Side Price Integrity**: Order totals, item availability, and modifier surcharges are validated and recalculated against the canonical PostgreSQL menu on `POST /api/orders`.
  - **Double-Submit Protection & Toast Feedback**: Non-blocking add-to-cart toast, in-flight submission lock, and inline network error recovery.

- **Live Guest Order Tracker (`/status`)**:
  - Token-scoped guest URLs (`/status?id=<id>&token=<token>`) signed with HMAC so guests only see their own order without logging in.
  - Real-time **SSE** updates (`Received` → `Accepted` → `Cooking` → `Ready` → `Served`) with a 15-second fallback poll, itemized recap, local timestamp, and plain-language payment guidance.

- **Real-Time Kitchen Display Board (`/staff`)**:
  - Four active color-coded lanes (**New**, **Accepted**, **Cooking**, **Ready**) plus a collapsible **Served** drawer so active tickets get full vertical space.
  - Shows **all order items** with modifiers, kitchen notes, local order time, and live elapsed age (highlighting tickets waiting ≥15 minutes).
  - **Audio Chime & Mistake Recovery**: Toggleable Web Audio chime for new incoming tickets, a 5-second **Undo** toast after advancing a ticket, and a confirmation modal before cancelling an order.

- **Compact Menu Admin & Local Photo Uploads (`/admin`)**:
  - Clean restaurant setup bar (name, currency, logo) and a **compact 3-column dish card grid** grouped by category.
  - Focused **Dish Edit** and **Category Edit** modals with `Escape` handling, focus trapping, decimal-safe price inputs, availability toggles, nested modifier group/option editors, and local image uploads (`public/uploads`).
  - Unsaved-changes sticky bar with `beforeunload` navigation protection and delete confirmation modals.

- **Daily Finance Ledger (`/finance`)**:
  - Live SSE-synced summary cards (**Paid sales**, **Open balance**, **Active orders**) excluding cancelled orders from unpaid balances.
  - Filter tabs (**All**, **Unpaid**, **Paid**), instant search across order #, table, guest, and items, responsive mobile cards + desktop table, and one-click `Mark paid` / `Mark unpaid` with an **Undo** banner.

- **Printable Table QR Studio (`/qr`)**:
  - Generates offline QR codes via `/api/qr` with table presets (`6`, `12`, `24`), restaurant branding, and a `localhost` warning banner to remind staff to use their LAN IP before printing.
  - Three cut-to-size A4 print presets: **Compact (`9 / A4`, 60×85 mm)**, **Table card (`6 / A4`, 90×85 mm)**, and **Counter (`4 / A4`, 90×125 mm)**.

- **Role-Based Auth & Local Security**:
  - Passwords hashed with Node's built-in `crypto.scrypt` (`scrypt:<salt>:<hash>`) and verified via `crypto.timingSafeEqual`.
  - HTTP-only HMAC-signed session cookies (`lib/auth.js`) guarding `/staff`, `/finance`, `/admin`, `/qr`, and staff API routes.

---

## Architecture & Tech Stack

- **Platform**: Local-First Web Application (Desktop & Mobile LAN Web)
- **Runtime & Language**: Node.js 20+ · JavaScript (ES Modules / JSX)
- **Frontend & Framework**:
  - Next.js 15 App Router (`next`)
  - React 19 (`react`, `react-dom`)
  - Tailwind CSS 3.4 (`tailwindcss`, `postcss`, `autoprefixer`)
  - Typography: `Inter` (UI & tabular numerals) + `Fraunces` (guest display headings) via `next/font/google`
- **Database & Realtime**:
  - Local PostgreSQL (`pg`) — auto-initializes `app_documents`, `app_users`, and `app_orders` with seeded sample menu & photos
  - Server-Sent Events (`GET /api/orders/stream`) backed by `lib/events.js` for zero-cost, zero-limit live updates
- **UI & Utilities**:
  - Lucide React (`lucide-react`) for icons
  - `qrcode` for offline QR PNG generation
  - Shared accessible focus-trap `<Modal>` (`components/modal.jsx`) and Web Audio API kitchen chime

---

## Project Structure

```text
resto-menu-system/
├── app/
│   ├── admin/
│   │   ├── menu-editor.jsx          # Compact dish card grid & category/dish edit modals
│   │   └── page.jsx                 # Admin route (ADMIN)
│   ├── api/
│   │   ├── login/route.js           # Role login & scrypt verification
│   │   ├── logout/route.js          # Session cookie clear
│   │   ├── menu/route.js            # GET/PUT restaurant menu document
│   │   ├── orders/
│   │   │   ├── route.js             # GET staff orders / POST validated guest order
│   │   │   ├── stream/route.js      # SSE realtime stream (staff & token-scoped guest)
│   │   │   └── [id]/
│   │   │       ├── route.js         # Single-order fetch (staff or signed guest token)
│   │   │       ├── status/route.js  # Kitchen status transition
│   │   │       └── payment/route.js # Payment status update
│   │   ├── qr/route.js              # Offline QR code PNG endpoint
│   │   ├── session/route.js         # Current session check
│   │   └── uploads/route.js         # Local dish/category/logo image upload handler
│   ├── finance/
│   │   ├── finance-board.jsx        # Live ledger, filters, search & undoable payment toggle
│   │   └── page.jsx                 # Finance route (FINANCE, ADMIN)
│   ├── forbidden/page.jsx           # 403 unauthorized page
│   ├── login/
│   │   ├── login-form.jsx           # Staff sign-in form
│   │   └── page.jsx                 # Staff login + guest menu link
│   ├── qr/
│   │   ├── qr-tool.jsx              # Table QR studio with 9/6/4-up A4 print presets
│   │   └── page.jsx                 # QR route (ADMIN)
│   ├── staff/
│   │   ├── staff-board.jsx          # Live 4-lane KDS, chime, overdue timer & undo toast
│   │   └── page.jsx                 # Kitchen route (STAFF, ADMIN)
│   ├── status/
│   │   ├── status-tracker.jsx       # Live SSE guest order progress & itemized summary
│   │   └── page.jsx                 # Token-gated order status route
│   ├── customer-menu.jsx            # Guest menu, category bar, modifier modal & cart
│   ├── globals.css                  # Design tokens, @layer components & A4 print CSS
│   ├── layout.jsx                   # Root layout with Inter + Fraunces fonts
│   └── page.jsx                     # Public guest menu entry (`/?table=N`)
├── components/
│   ├── app-shell.jsx                # Role sidebar & responsive top bar
│   ├── logout-button.jsx            # Logout trigger & confirmation modal
│   └── modal.jsx                    # Shared accessible dialog (Escape + focus trap)
├── config/
│   └── database.properties          # Fallback local PostgreSQL config
├── db/
│   ├── 01_create_database.sql       # Database creation script
│   ├── 02_schema.sql                # Optional normalized relational schema
│   └── 03_seed.sql                  # Optional seed script
├── lib/
│   ├── auth.js                      # HMAC session cookies & signed guest order tokens
│   ├── db.js                        # PostgreSQL pool, scrypt auth, server-side pricing & seed menu
│   ├── events.js                    # In-process EventEmitter for SSE broadcasts
│   └── format.js                    # Currency & slug helpers
├── public/
│   ├── screenshots/                 # System UI screenshots
│   └── uploads/
│       └── samples/                 # Bundled sample dish photos
├── package.json
└── tailwind.config.js
```

---

## Prerequisites & Setup

1. **Node.js & PostgreSQL**:
   - **Node.js 20+** and `npm`.
   - **PostgreSQL 14+** running locally. Create the database:
     ```powershell
     psql -U postgres -c "CREATE DATABASE resto_menu;"
     ```
2. **Environment Variables**:
   - Create `.env.local` in the project root (ignored by Git):
     ```env
     DATABASE_URL=postgresql://postgres:YOUR_POSTGRES_PASSWORD@localhost:5432/resto_menu
     SESSION_SECRET=replace-with-a-random-local-secret
     ```
   - *(Optional fallback)* If `DATABASE_URL` is not set, `lib/db.js` reads `config/database.properties`.
   - Tables (`app_documents`, `app_users`, `app_orders`), the 6-dish sample menu with photos, and default staff accounts are created automatically on first request.
3. **Default Role Accounts** (sign in at `/login`):

   | Role | Username | Password | Landing Route |
   | --- | --- | --- | --- |
   | Staff (Kitchen) | `staff` | `staff123` | `/staff` |
   | Cashier (Finance) | `cashier` | `cashier123` | `/finance` |
   | Admin | `admin` | `admin123` | `/admin` (+ `/staff`, `/finance`, `/qr`) |
   | Guest Diner | *(no login required)* | — | `/?table=7` |

---

## Build and Run

1. Clone repository:
   ```powershell
   git clone https://github.com/gitWreck/resto-menu-system.git
   cd resto-menu-system
   ```
2. Install dependencies:
   ```powershell
   npm install
   ```
3. Start development server (`http://localhost:8081`, bound to `0.0.0.0` for LAN access):
   ```powershell
   npm run dev
   ```
4. Build and run for production:
   ```powershell
   npm run build
   npm run start
   ```
5. Test from a phone on the same Wi-Fi:
   - Run `ipconfig` to find your local IPv4 address (e.g., `192.168.1.25`).
   - Open `http://192.168.1.25:8081/?table=7` on your phone, or enter `http://192.168.1.25:8081` in `/qr` and scan a printed table card.
