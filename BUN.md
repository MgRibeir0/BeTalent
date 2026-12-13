# Why Bun in this project?

[Bun](https://bun.sh/) is an all-in-one JavaScript/TypeScript toolkit written in [Zig](https://ziglang.org/): runtime, package manager, bundler, and test runner in a single binary. In this project it is used as the **package manager and script runner**, alongside Vite for dev/build.

## What it replaces here

| Task | With Bun | Traditional alternative |
| --- | --- | --- |
| Install dependencies | `bun install` | `npm install` / `yarn install` |
| Run scripts | `bun run dev` | `npm run dev` / `yarn dev` |
| Run one-off binaries | `bunx json-server` | `npx json-server` |

## Measured install times

Clean-environment test on this project (lockfiles and `node_modules` removed before each run):

| Package manager | Install time | Packages | Relative speed |
| --- | ---: | ---: | --- |
| **Bun** 1.1.45 | **3.45s** | 230 | 1x (baseline) |
| npm | 19s | 229 | ~5.5x slower |
| Yarn | 22.02s | 230 | ~6.4x slower |

That is roughly **15–19 seconds saved on every clean install** — small per run, but it adds up across CI runs, branch switches, and fresh clones.

## Other reasons

- **Native TypeScript execution** — no `ts-node` or extra build step for scripts.
- **Automatic `.env` loading** and modern Web APIs (`fetch`, `WebSocket`) built into the runtime.
- **Zero-config compatibility** with Vite, React, TypeScript, and ES modules — adopting it required no changes to the project setup.
- **Unified cache** — dependencies are cached globally and hard-linked into projects, saving disk space across repos.

## Trade-offs

Bun is younger than Node.js, so edge cases in Node API compatibility still exist, and some tools assume npm/yarn lockfiles. For this project — a Vite + React front-end — none of that got in the way, and npm/yarn remain supported fallbacks (see the [README](./README.md)).
