# Vue 3 Pixel Color Getter

A Vue 3 application built with Vite that captures screen content and allows getting the color of any pixel by clicking on the canvas.

## Features

- Screen capture using `getDisplayMedia` API
- Real-time display of captured screen on canvas
- Click on canvas to get RGB color of the pixel at that position
- Built with Vue 3 Composition API (no Options API)
- TypeScript support

## Prerequisites

- Node.js (v16 or higher)
- pnpm

## Installation

```bash
pnpm install
```

## Development

```bash
pnpm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

## Build

```bash
pnpm run build
```

## Usage

1. Click "Start Screen Capture" button
2. Grant permission to capture your screen
3. Click anywhere on the displayed canvas to get the pixel color at that position
4. The RGB color value will be displayed below

## Browser Support

Requires a modern browser that supports:
- `navigator.mediaDevices.getDisplayMedia`
- Canvas API
- ES Modules

## Security Note

This application requires screen capture permission to function. It only accesses the screen content for display and pixel color extraction within the application.