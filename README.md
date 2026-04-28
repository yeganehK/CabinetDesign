# Cabinet Design Studio

An interactive, browser-based **3D cabinet configurator** built with **Next.js**, **React Three Fiber**, and **Three.js** — letting users design custom kitchen and storage cabinets in real time with a live 3D preview.

## Overview

Cabinet Design Studio gives users full control over cabinet dimensions, materials, finishes, and hardware through an intuitive panel-based UI. Every parameter change is instantly reflected in a photorealistic 3D render powered by Three.js.

## Features

- **Live 3D Preview** — Real-time Three.js scene updated on every configuration change
- **Dimension Control** — Adjust width, height, and depth with slider and numeric inputs
- **Material & Finish Selector** — Choose from multiple wood textures, paint colors, and finishes
- **Hardware Options** — Pick handle styles and hinge configurations
- **Layout Modes** — Single-door, double-door, open-shelf, and drawer layouts
- **State Persistence** — Zustand store keeps the configuration consistent across panels
- **Accessible UI** — Built on Radix UI primitives with keyboard navigation support
- **Export-Ready** — Configuration summary exportable for quoting or manufacturing

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript 5 |
| 3D Engine | Three.js + React Three Fiber + Drei |
| State Management | Zustand |
| UI Components | Radix UI |
| Styling | Tailwind CSS + tailwindcss-animate |
| Font | Geist |

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Project Structure

```
src/
  app/           # Next.js App Router pages and layouts
  components/    # UI panels and 3D scene components
  data/          # Material and hardware configuration data
  lib/           # Utility functions
  stores/        # Zustand configuration store
  types/         # Shared TypeScript types
```

## How It Works

1. The user selects cabinet dimensions and options from the left panel.
2. Each change dispatches a Zustand action that updates the shared config store.
3. The React Three Fiber canvas subscribes to the store and re-renders the 3D scene reactively.
4. Radix UI components provide accessible dialogs, dropdowns, sliders, and tooltips.

## Requirements

- Node.js ≥ 18
- A WebGL-capable browser

## License

MIT
