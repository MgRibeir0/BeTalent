# BeTalent — Employee Directory

A front-end application that displays an employee table (photo, name, role, admission date, phone) with live search filtering by name, role, or phone. Date and phone formatting is handled on the client.

The layout is **mobile-first and responsive**: on mobile, employees render as accordion cards; on desktop, as an aligned data table.

## Tech stack

- **React 19** + **TypeScript**
- **Vite 6** for dev/build
- **Bun** as package manager (see [BUN.md](./BUN.md) for why)
- **CSS Modules** for locally scoped styles
- **json-server** as a mock REST API over `db.json`

## Running locally

Prerequisites: Git, Node.js 18+, and [Bun](https://bun.sh/) (npm/yarn also work).

```bash
git clone https://github.com/MgRibeir0/BeTalent.git
cd BeTalent
bun install
```

Start the mock API:

```bash
bunx json-server --watch db.json
```

Start the app (in another terminal):

```bash
bun run dev
```

Then open http://localhost:5173.

## Project structure

- `src/components/` — React components, each with its own `.module.css`
- `src/styles/` — global styles and CSS reset
- `public/` — static assets served as-is
- `db.json` — mock employee data served by json-server

---

Built by [Matheus Godoi Ribeiro](https://github.com/MgRibeir0) as a front-end technical challenge.
