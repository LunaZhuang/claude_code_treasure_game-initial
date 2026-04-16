# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install      # Install dependencies
npm run dev      # Start dev server at http://localhost:3000 (opens browser automatically)
npm run build    # Build to ./build/ directory
```

There is no test runner configured in this project.

## Architecture

This is a single-page React + TypeScript app built with Vite. All game logic lives in one file: `src/App.tsx`.

**Game logic** (`src/App.tsx`):
- 3 treasure boxes are created on mount via `initializeGame()`, one randomly assigned `hasTreasure: true`
- Clicking a box runs `openBox(id)` — finds the treasure (+$100) or a skeleton (-$50), then checks win/loss conditions
- Game ends when the treasure box is found OR all boxes are opened
- State: `boxes: Box[]`, `score: number`, `gameEnded: boolean`

**Assets**:
- `src/assets/` — chest images (`treasure_closed.png`, `treasure_opened.png`, `treasure_opened_skeleton.png`, `key.png`)
- `src/audios/` — sound effects (`chest_open.mp3`, `chest_open_with_evil_laugh.mp3`)

**UI components** (`src/components/ui/`): shadcn/ui components built on Radix UI primitives — treat as a library, not game code. The `@` alias resolves to `src/`.

**Styling**: Tailwind CSS with an amber color palette. `src/index.css` and `src/styles/globals.css` contain global styles. Animations use the `motion/react` library (Framer Motion).

**Build output** goes to `./build/` (not the default `dist/`).
