# Veloce — Kanban Task & Workflow Board

A fast, responsive Kanban board built with **React**, **TypeScript**, **Vite**, **Zustand**, and **dnd-kit** for organizing tasks across customizable workflow columns with persistent browser storage.

**Live Demo:** [https://veloce.yeshwanth.net](https://veloce.yeshwanth.net)

---

## Demo Video

https://github.com/mirayatech/drag-track/assets/71933266/bee55318-f365-4028-9003-c06db8567a53

---

## Features

- **Drag-and-Drop Containers & Items:** Reorder workflow columns and move task cards within or across columns using `@dnd-kit/core` and `@dnd-kit/sortable`.
- **Full CRUD Management:** Add, rename/edit, and delete both containers and individual task items.
- **Active Container Indicator:** Visual highlight indicating which container you are currently adding or editing items in.
- **Automatic LocalStorage Persistence:** Saves all containers, task items, and ordering automatically in `localStorage` so your board state remains intact across sessions.
- **Accessible Modals & Smooth Motion:** Keyboard focus trapping via `focus-trap-react`, fluid animations with **Framer Motion**, and clean styling using **Tailwind CSS** and **Lucide Icons**.

---

## Tech Stack

- **Core:** React 18, TypeScript 5, Vite 5
- **State & Persistence:** Zustand, Browser `localStorage`
- **Drag-and-Drop & Accessibility:** `@dnd-kit/core`, `@dnd-kit/sortable`, `focus-trap-react`
- **Styling & UI:** Tailwind CSS, Framer Motion, Lucide React, React Icons
- **Tooling:** ESLint (`@typescript-eslint`), PostCSS, Autoprefixer

---

## Project Structure

```text
├── public/               # Static assets, favicon.png, sitemap.xml, and robots.txt
├── src/
│   ├── components/       # Kanban board, columns, task cards, and modal components
│   ├── store/            # Zustand state store and localStorage sync logic
│   ├── types/            # TypeScript interfaces for containers and task items
│   ├── App.tsx           # Root board layout
│   └── main.tsx          # Vite React entry point
├── index.html            # HTML entry template with SEO metadata and JSON-LD schema
├── tailwind.config.js    # Tailwind CSS configuration
├── tsconfig.json         # TypeScript compiler configuration
├── vercel.json           # Vercel SPA client-side rewrite rules
└── vite.config.ts        # Vite bundler configuration
```

---

## Local Development

### Prerequisites

- Node.js 18+ and npm

### Setup & Run

```bash
# 1. Clone the repository
git clone [https://github.com/Yeshwanth-kr/veloce-kanban.git](https://github.com/Yeshwanth-kr/veloce-kanban.git)
cd veloce-kanban

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser to view the application.

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the Vite local development server |
| `npm run build` | Runs TypeScript project build (`tsc -b`) and bundles for production |
| `npm run preview` | Serves the production `dist/` build locally for verification |
| `npm run lint` | Runs ESLint across `.ts` and `.tsx` files with zero warnings allowed |
| `npm run tscheck` | Runs standalone TypeScript type checking (`tsc --noEmit`) |

---

## Deployment

Hosted on **Vercel** at [https://veloce.yeshwanth.net](https://veloce.yeshwanth.net) with automatic deployments triggered on pushes to `main`.

---

## Author

**V Yeshwanth Krishna**  
Portfolio: [https://yeshwanth.net](https://yeshwanth.net)  
GitHub: [@Yeshwanth-kr](https://github.com/Yeshwanth-kr)