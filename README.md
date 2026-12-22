# Veloce — Kanban Task & Workflow Board

![Veloce Kanban Banner](public/og-preview.png)

A fast, responsive Kanban board built with **React**, **TypeScript**, **Vite**, **Zustand**, and **dnd-kit** for organizing tasks across customizable workflow columns with persistent browser storage.

**Live Demo:** <https://veloce.yeshwanth.net>

---

## Demo Video

https://github.com/mirayatech/drag-track/assets/71933266/bee55318-f365-4028-9003-c06db8567a53

---

## Features

* **Drag-and-Drop Containers & Items:** Reorder workflow columns and move task cards within or across columns using `@dnd-kit/core` and `@dnd-kit/sortable`.
* **Full CRUD Management:** Add, rename/edit, and delete both containers (columns) and individual task items.
* **Active Container Indicator:** Visual highlight indicating which container you are currently adding or editing items in.
* **Automatic `localStorage` Persistence:** Saves all containers, task items, and ordering automatically so your board state stays intact across sessions.
* **Accessible Modals & Smooth Motion:** Keyboard focus trapping via `focus-trap-react`, fluid animations with **Framer Motion**, and clean styling using **Tailwind CSS** and **Lucide Icons**.
* **SEO & Agent Ready:** Includes Open Graph/Twitter Card previews, JSON-LD structured data, `robots.txt`, `sitemap.xml`, `llms.txt`, and an ARD v0.91 manifest (`/.well-known/ard.json`).

---

## Tech Stack

### Frontend & State

* **Core:** React 18, TypeScript 5, Vite 5
* **State & Persistence:** Zustand, Browser `localStorage`
* **Drag-and-Drop & Accessibility:** `@dnd-kit/core`, `@dnd-kit/sortable`, `focus-trap-react`
* **Styling & UI:** Tailwind CSS 3, Framer Motion, Lucide React, React Icons, `clsx`

### Quality Assurance & DevOps

* **Code Quality:** ESLint v10 (ESM Flat Config System with `--max-warnings 0`)
* **Containerization:** Docker & Docker Compose
* **Automation:** Dependabot (npm, Docker, GitHub Actions) with auto-merge workflow
* **Hosting:** Vercel Edge Network (`https://veloce.yeshwanth.net`)

---

## Project Structure

```text
├── .github/
│   ├── workflows/
│   │   └── dependabot-auto-merge.yml   # Auto-merge verified Dependabot PRs
│   └── dependabot.yml                  # Automated npm, Docker & Actions updates
├── public/
│   ├── .well-known/
│   │   └── ard.json                    # Agentic Resource Discovery (ARD v0.91) manifest
│   ├── apple-touch-icon.png            # iOS home screen icon (180x180)
│   ├── favicon.ico                     # Multi-resolution favicon
│   ├── favicon-96x96.png               # High-resolution PNG favicon
│   ├── llms.txt                        # Machine-readable summary for AI agents
│   ├── og-preview.png                  # Social preview banner (1200x630)
│   ├── robots.txt                      # Crawler directives
│   ├── site.webmanifest                # Web app manifest
│   ├── sitemap.xml                     # XML sitemap for search engine indexing
│   ├── web-app-manifest-192x192.png    # PWA icon (192x192)
│   └── web-app-manifest-512x512.png    # PWA icon (512x512)
├── src/
│   ├── components/
│   │   ├── button/                     # Reusable button component
│   │   ├── container/                  # Kanban column container component
│   │   ├── input/                      # Form input component
│   │   ├── item/                       # Draggable task card item component
│   │   ├── menu/                       # Context/action menu component
│   │   └── modal/                      # Accessible modal component
│   ├── lib/
│   │   ├── store/
│   │   │   └── useContainerStore.ts    # Zustand state store & persistence
│   │   ├── utilities/
│   │   │   ├── container/              # Container CRUD & lookup helpers
│   │   │   ├── dnd/                    # Drag start, move, and end handlers
│   │   │   ├── item/                   # Item CRUD & lookup helpers
│   │   │   ├── modal/                  # Modal state helper functions
│   │   │   ├── helper.ts               # Shared utility functions
│   │   │   └── validation.ts           # Input validation rules
│   │   └── types.ts                    # Shared TypeScript interfaces
│   ├── App.tsx                         # Root board layout & DnD context
│   ├── index.css                       # Global Tailwind styles
│   └── main.tsx                        # Vite React entry point
├── index.html                          # Entry HTML with SEO, OG & JSON-LD metadata
├── eslint.config.js                    # ESLint v10 ESM flat configuration
├── package.json                        # Dependencies and scripts (Node >=22)
├── tailwind.config.js                  # Tailwind CSS configuration
├── postcss.config.js                   # PostCSS configuration
├── tsconfig.json                       # TypeScript project configuration
├── vite.config.ts                      # Vite bundler configuration
├── vercel.json                         # Vercel routing, rewrites & security headers
├── Dockerfile                          # Multi-stage production container build
├── docker-compose.yml                  # Local container runner
├── .dockerignore                       # Docker build context exclusions
├── .npmrc                              # npm configuration
├── LICENSE                             # MIT License
└── README.md                           # Project documentation
```

---

## Local Development

### Prerequisites

* **Node.js** `>= 22.0.0`
* **npm**

### Option 1: Run with Vite

```bash
# 1. Clone the repository
git clone https://github.com/Yeshwanth-kr/veloce-kanban.git
cd veloce-kanban

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Open `http://localhost:5173` in your browser to view the application.

### Option 2: Run with Docker Compose

```bash
docker compose up --build -d
```

Open `http://localhost:8080` in your browser. To stop the container:

```bash
docker compose down
```

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the Vite local development server |
| `npm run lint` | Runs ESLint v10 with `--max-warnings 0` |
| `npm run tscheck` | Runs standalone TypeScript type checking (`tsc --noEmit`) |
| `npm run build` | Runs TypeScript project build (`tsc -b`) and bundles into `dist/` |
| `npm run preview` | Serves the production `dist/` build locally for verification |

---

## Deployment

Hosted on **Vercel** at <https://veloce.yeshwanth.net> with production routing, security headers, and SPA rewrites managed via `vercel.json`.

---

## License

Distributed under the MIT License. See `LICENSE` for more information.

---

## Author

**V Yeshwanth Krishna**  
Portfolio: <https://yeshwanth.net>  
GitHub: [@Yeshwanth-kr](https://github.com/Yeshwanth-kr)