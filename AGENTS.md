<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Cursor Cloud specific instructions

### Project overview

**Latte Pictionary** — a Next.js 16 (App Router, Turbopack) front-end-only Pictionary game. No database, no backend API, no external services required.

### Commands

| Action | Command |
|--------|---------|
| Install deps | `npm install` |
| Dev server | `npm run dev` (port 3000) |
| Lint | `npm run lint` |
| Build | `npm run build` |

### Notes

- The drawing canvas on `/guess` only activates after submitting a draw-prompt in the bottom input field (transitions from "prompt" phase to "draw" phase).
- Matcha mode (fill bucket button) changes the canvas from brown to green and triggers star animations.
- No `.env` file is needed; there are no secrets or environment variables.
- The app uses Next.js 16.2.6 with React 19 and Tailwind CSS v4.
