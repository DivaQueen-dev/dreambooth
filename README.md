<div align="center">

# Dreambooth

*A little space for moments worth remembering.*

[![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![Build](https://github.com/DivaQueen-dev/dreambooth/actions/workflows/build.yml/badge.svg)](https://github.com/DivaQueen-dev/dreambooth/actions/workflows/build.yml)

[**Open Dreambooth**](https://dreambooth-livid.vercel.app)

<img src="src/assets/dreamy-hero.jpg" alt="Dreambooth's dreamy, nostalgic visual identity" width="680" />

</div>

---

## About

Dreambooth is a browser-based photo booth and digital memory journal that turns everyday snapshots into creative keepsakes. It blends a vintage-inspired visual identity with webcam capture, image editing, Polaroid-style photo strips, an interactive collage canvas and a personal collection of memories.

The project explores how a frontend-only application can combine browser hardware APIs, canvas-based editing and persistent local storage.

## Features

| Feature | What you can do |
| --- | --- |
| Photo booth | Capture a series of webcam photos with a countdown and built-in aesthetic filters. |
| Photo editor | Adjust brightness, contrast, saturation and rotation before saving an image. |
| Photo strips | Arrange captured photos with captions, reflections, decorative stickers and downloadable strips. |
| Collage maker | Arrange images on a Fabric.js canvas using freeform, grid or scrapbook layouts, and export the result. |
| Memory board | Browse, favorite, download, share or delete saved memories. |
| Personal journal | Revisit memories and reflections, and filter by mood or favorites. |
| Animation settings | Enable or disable animations, adjust their speed and respect reduced-motion preferences. |

## User journey

```mermaid
flowchart TD
    A[Start photo booth] --> B[Allow camera access]
    B --> C[Capture photos with countdown]
    C --> D[Edit images]
    D --> E[Customize photo strip]
    E --> F[Download or save memory]
    F --> G[Memory board and journal]
    G --> H[Create collage]
    H --> F
```

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | React 18, TypeScript, Vite |
| Styling and UI | Tailwind CSS, shadcn/ui, Radix UI, Lucide |
| Image processing | Web Camera API, Canvas 2D, Fabric.js |
| Animation | Anime.js and CSS |
| State and preferences | React hooks, Zustand |
| Local data | IndexedDB via the `idb` library |

### Local storage architecture

Saved memories are stored in the browser's IndexedDB database (`photo-booth-db`), rather than a dedicated application backend. Each memory record contains an ID, image data, caption, optional reflection, favorite and mood information, and a timestamp.

```mermaid
flowchart LR
    A[Camera or collage canvas] --> B[Image editing and captions]
    B --> C[React memory state]
    C <--> D[IndexedDB memories store]
    C --> E[Journal and memory board]
    C --> F[Image export]
```

Memories persist across ordinary reloads in the same browser profile and website origin. They are not automatically backed up or synchronized across devices. Clearing site data can remove saved memories; download important photos for safekeeping. Browser-level storage is not equivalent to encrypted private storage.

## Run locally

Use Node.js 22 and npm. Clone the repository and install its locked dependencies:

```bash
git clone https://github.com/DivaQueen-dev/dreambooth.git
cd dreambooth
npm ci
npm run dev
```

Open the URL printed by Vite (the project uses port 8080 by default).

For webcam capture, use localhost or an HTTPS deployment and allow camera access when prompted. The webcam requests video without microphone access.

### Production build

```bash
npm run build
npm run preview
```

The build output is generated in `dist/`. The GitHub Actions workflow runs a clean dependency install and production build on pushes and pull requests.

## Project structure

```text
dreambooth/
├── .github/workflows/build.yml
├── public/
├── src/
│   ├── assets/            # Built-in visual assets
│   ├── components/        # UI and photo tools
│   │   ├── WebcamCapture.tsx
│   │   ├── PhotoEditor.tsx
│   │   ├── PhotoStrip.tsx
│   │   ├── CollageCanvas.tsx
│   │   ├── MemoriesBoard.tsx
│   │   └── JournalView.tsx
│   ├── hooks/
│   ├── lib/
│   │   └── indexedDB.ts   # Memory persistence
│   ├── pages/
│   └── App.tsx
├── package.json
└── vite.config.ts
```

## Current scope and next steps

- Improve the photo editor's crop-selection interaction, which currently has a crop toggle but no wired drag handler.
- Harden webcam cleanup for closing the capture screen and delayed camera permissions.
- Add automated browser-based tests for capture, editing, exports and memory persistence.
- Explore an optional backup/export mechanism for the local journal.

This is a frontend project. It does not currently provide account-based cloud sync. The repository does not include a separate license file.

---

<div align="center">

*Collect the little things. Make them yours.*

</div>
