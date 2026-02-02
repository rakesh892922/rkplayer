# Watch • Play • Interact

A modern React + TypeScript video experience with custom controls and a curated playlist. Built with Vite, Tailwind CSS, and shadcn/ui.

<p>
  <a href="https://github.com/shafat000/watch-play-interact/actions/workflows/ci.yml">
    <img alt="Build status" src="https://github.com/shafat000/watch-play-interact/actions/workflows/ci.yml/badge.svg" />
  </a>
  <a href="./LICENSE">
    <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-blue.svg" />
  </a>
</p>

## Features

- Custom HTML5 video player with:
  - Play/Pause, seek, time preview
  - Volume slider and mute toggle
  - Fullscreen support
  - Auto-hide controls while playing
- Playlist panel with thumbnails and durations
- Responsive UI built with shadcn/ui (Radix primitives)
- Tailwind CSS theming and utility-first styling
- TypeScript-first DX, ESLint for quality

## Tech Stack

- React 18, TypeScript, Vite
- Tailwind CSS, shadcn/ui (Radix UI)
- React Router (routing-ready)

## Quick Start

Prerequisites:
- Node.js 18+ (LTS recommended)
- npm (or pnpm/yarn)

Clone and install:

```bash
git clone https://github.com/shafat000/watch-play-interact.git
cd watch-play-interact
npm install
```

Development server:

```bash
npm run dev
```

Open http://localhost:5173 in your browser.

Production build and preview:

```bash
npm run build
npm run preview
```

## Available Scripts

- dev: Start Vite dev server
- build: Production build
- build:dev: Development-mode build
- preview: Preview the production build
- lint: Run ESLint
- typecheck: Run TypeScript in no-emit mode

## Project Structure

```
public/
  placeholder.svg
  robots.txt
src/
  components/
    ui/                 # shadcn/ui primitives
    Playlist.tsx        # Playlist sidebar
    VideoControls.tsx   # Player controls
    VideoPlayer.tsx     # Main player + layout
  hooks/
  lib/
  pages/
    Index.tsx           # Entry page rendering the player
  App.tsx
  main.tsx
```

## Notes

- Sample videos are bundled as metadata (VideoPlayer.tsx) loading public MP4 URLs.
- The UI auto-hides controls during playback and shows them on mouse move.
- The codebase is type-safe. Use `npm run typecheck` for static analysis.

## Contributing

Issues and pull requests are welcome. Please run `npm run lint` and `npm run typecheck` before submitting changes.

## License

MIT — see [LICENSE](./LICENSE) for details.
