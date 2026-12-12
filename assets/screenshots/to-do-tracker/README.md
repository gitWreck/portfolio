# DevTracker (TO-DO-TRACKER)

**Project Initiated**: November 4, 2026  
**Documentation Generated**: December 12, 2026  

**DevTracker** is a lightweight, developer-focused work and time tracking web application (PWA) with optional private cloud sync. It combines a **drift-resilient live stopwatch and Pomodoro engine** with **day-to-day task persistence**, **dynamic work contexts**, and **official accomplishment report exports** (CSV, Weekly Markdown, and printable PDF). Backed by **Supabase** (PostgreSQL + Row-Level Security + Realtime) with a full **localStorage offline fallback**, the app keeps tasks, active timers, and time logs synchronized across desktop and mobile devices.

---

## Key Features

- **Task Management & Day-to-Day Persistence**:
  - Automatic date dividers for **Prior Days (Carried Over)**, **Yesterday**, **Today**, **Upcoming**, and **No Due Date (Backlog)** so unfinished work rolls over without manual rescheduling.
  - **"The Big 3" Priority Pinning**: Pin up to 3 high-focus tasks to the top of the board with drag-and-drop task reordering.
  - **Subtasks, Recurrence & Bulk Actions**: In-task checklists with progress indicators, daily/weekly/monthly recurring tasks, multi-select bulk actions (archive, delete, reassign), and optional Git branch / PR linking.
  - **Commit Completion & Archive**: Review tracked time, apply quick increments, add deliverable notes on completion, undo actions via toast notifications, and restore archived tasks from the dedicated **Archived Tasks** tab.

- **Time Tracking & Focus Modes**:
  - **Drift-Resilient Live Stopwatch**: Computes elapsed time via timestamp deltas (`Date.now() - startTime`) and enforces a single active timer at a time.
  - **Active Task Dock & Floating Mini-Widget**: Pinned top header with daily/weekly hour target progress bars, plus an always-on-top **Document Picture-in-Picture (PiP)** floating timer (`Ctrl + Shift + T`) with an in-app overlay fallback.
  - **Pomodoro Mode & Idle Timer Guard**: Optional structured 25m/5m Pomodoro cycles and an **Idle Timer Guard** modal to trim or split unusually long / overnight sessions.
  - **Retroactive Logging & Time Entry Editor**: Log single-day or multi-day past work intervals (`Alt + L`) and inspect, edit, or delete individual `timeEntries` inside the task editor.

- **Dynamic Projects, Categories, Work Locations & Views**:
  - Full inline **Add / Edit / Delete** CRUD with custom colors for **Projects** (with explicit reorder mode), **Work Locations** (e.g., Office, Home, Field), and **Categories** (e.g., Programming, Admin, Meetings, Other), plus automatic `#hashtag` extraction.
  - Switch between **List View**, **Card / Grid View**, and an interactive monthly **Calendar View** with a day inspector drawer.

- **Accomplishment Reports & Data Portability**:
  - Filterable **Accomplishment Report** modal by date presets (`Past 7 Days`, `Past 30 Days`, `This Month`, `Last Month`, or custom `Start–End` range), Project, Category, Location, and Status.
  - Visual hours breakdown chart, one-click **CSV** export, copyable **Weekly Markdown Summary** (with Git branch/PR references), and a **Print / PDF** official accomplishment sheet with *Prepared by / Approved by* signature blocks.
  - **JSON Backup Export & Import**: Download full local backups and restore via **Merge** or **Replace** mode.

- **Private Cloud Sync, Offline Queue & PWA**:
  - Single-user **Google OAuth** via Supabase Auth with strict email allowlisting (`VITE_ALLOWED_EMAIL`) and PostgreSQL **Row-Level Security (RLS)** on all tables.
  - **Supabase Realtime** WebSocket broadcasts sync tasks, projects, categories, locations, and running dock timers across devices instantaneously.
  - **Offline Mutation Queue** (`devtracker_offline_queue_v1`) queues changes when offline and auto-flushes on reconnect; installable as a standalone **PWA** on mobile and desktop.

---

## Architecture & Tech Stack

- **Platform**: Progressive Web App (Desktop & Mobile Web; Tauri v2 desktop-ready)
- **Language**: TypeScript (~7.0)
- **Frontend & Build**:
  - React 19 (`react`, `react-dom`)
  - Vite 8 (`vite`, `@vitejs/plugin-react`)
  - Tailwind CSS v4 (`tailwindcss`, `@tailwindcss/vite`)
  - Oxlint (`oxlint`) for linting
- **Backend & Cloud**:
  - Supabase (`@supabase/supabase-js`) — Authentication (Google OAuth), PostgreSQL with RLS, and Realtime Broadcast / Postgres Changes
  - Vercel (`vercel.json`) for SPA hosting and deployment
- **UI Components & Utilities**:
  - Lucide React (`lucide-react`) for icons
  - `clsx` & `tailwind-merge` for class composition
  - `canvas-confetti` for completion feedback
  - Browser Document Picture-in-Picture API & Web Storage (`localStorage`)

---

## Project Structure

```text
to-do-tracker/
├── mds/
│   ├── improvements_checklist.md     # Tracked milestones and feature checklist
│   └── login_architecture.md         # Single-user auth and RLS design notes
├── public/
│   ├── manifest.json                 # PWA web app manifest
│   ├── favicon.svg / pwa-icon.svg    # App and install icons
│   └── icons.svg
├── src/
│   ├── components/
│   │   ├── AccomplishmentReportModal.tsx  # CSV, Markdown, chart & printable PDF report
│   │   ├── ActiveTaskDock.tsx             # Top timer dock, goals, Pomodoro & sync pill
│   │   ├── CalendarView.tsx               # Monthly calendar grid & day inspector
│   │   ├── CommitCompletionModal.tsx      # Completion review, time rounding & notes
│   │   ├── CreateTaskModal.tsx            # Task creation form & date presets
│   │   ├── DeleteConfirmationModal.tsx    # Archive vs. permanent delete confirmation
│   │   ├── EditTaskModal.tsx              # Task editor, subtasks & Time Entry editor
│   │   ├── IdleTimerGuardModal.tsx        # Forgotten / long-running timer recovery
│   │   ├── LoginPage.tsx                  # Google OAuth & offline mode gate
│   │   ├── MiniWidgetOverlay.tsx          # In-app floating timer fallback
│   │   ├── RetroactiveModal.tsx           # Single & multi-day past work logger
│   │   ├── Sidebar.tsx                    # Context, views, Projects/Categories CRUD & backup
│   │   ├── TaskCard.tsx                   # List/Grid task card & quick actions
│   │   ├── TaskList.tsx                   # Date-grouped board, Big 3 & bulk actions
│   │   └── Toast.tsx                      # Undo & status toast notifications
│   ├── context/
│   │   ├── AuthContext.tsx                # Supabase session & email whitelist guard
│   │   ├── TaskContext.tsx                # Core state, timer engine, CRUD & sync wiring
│   │   └── ThemeContext.tsx               # Light / dark theme provider
│   ├── hooks/
│   │   └── useModalAnimation.ts           # Spring modal mount/unmount & Escape handler
│   ├── lib/
│   │   ├── cloudSync.ts                   # Supabase CRUD, Realtime & offline queue
│   │   ├── export.ts                      # Accomplishment rows, CSV & Markdown builders
│   │   ├── pip.ts                         # Document Picture-in-Picture window helpers
│   │   ├── storage.ts                     # localStorage persistence & JSON backup parser
│   │   ├── supabase.ts                    # Supabase client & Google OAuth helpers
│   │   └── time.ts                        # Duration formatting & multi-day date spans
│   ├── types/
│   │   └── index.ts                       # Task, TimeEntry, Project, Category & Location types
│   ├── App.tsx                            # Main layout, PiP sync & global hotkeys
│   └── main.tsx                           # Application entry point
├── supabase_schema.sql               # PostgreSQL tables, indexes & RLS policies
├── .env.example                      # Environment variable template
├── vercel.json                       # Vercel SPA rewrite configuration
├── package.json
└── vite.config.ts
```

---

## Prerequisites & Setup

1. **Node.js & npm**: Node.js 20+ (Node.js 22+ recommended for `@supabase/supabase-js` v2.118+) and `npm`.
2. **Environment Variables** *(Optional — app runs in Local Offline Mode without them)*:
   - Copy `.env.example` to `.env` and configure:
     - `VITE_SUPABASE_URL` — Your Supabase Project URL (`https://<project-id>.supabase.co`).
     - `VITE_SUPABASE_ANON_KEY` — Your Supabase public `anon` / publishable key.
     - `VITE_ALLOWED_EMAIL` — Your personal Google email for single-user access lock.
3. **Supabase Database & Google OAuth** *(for Cloud Sync)*:
   - Run [`supabase_schema.sql`](./supabase_schema.sql) in the **Supabase SQL Editor** to create `projects`, `tasks`, `time_entries`, `categories`, and `locations` tables with RLS policies.
   - Enable the **Google** provider in **Supabase → Authentication → Providers** and configure your Google Cloud OAuth Client ID/Secret with callback `https://<project-id>.supabase.co/auth/v1/callback`.
   - Under **Supabase → Authentication → URL Configuration**, set **Site URL** to your production domain and add `https://<your-domain>/**` and `http://localhost:5173/**` to **Redirect URLs**.
4. **Keyboard Shortcuts**:
   - `Alt + N` — Open New Task modal
   - `Alt + L` — Open Log Past Work (Retroactive) modal
   - `Ctrl + Shift + T` — Toggle Always-On-Top Mini-Widget
   - `Escape` — Close open modals or mobile drawer

---

## Build and Run

1. Clone repository:
   ```bash
   git clone <repository-url>
   cd to-do-tracker
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start development server (`http://localhost:5173`):
   ```bash
   npm run dev
   ```
4. Build for production and run linter:
   ```bash
   npm run build
   npm run lint
   ```
5. Preview production build locally:
   ```bash
   npm run preview
   ```
