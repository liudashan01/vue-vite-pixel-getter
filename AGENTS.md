# Agent Guidelines for jieping

## 语言要求

**必须使用中文回答所有问题。**

## Project Overview

Vue 3 + Vite project for capturing screen and getting pixel colors. Uses the Composition API with `<script setup>` syntax.

## Build Commands

```bash
# Install dependencies
pnpm install

# Development server
pnpm dev

# Production build
pnpm build

# Preview production build
pnpm preview
```

No test framework is configured for this project.

## TypeScript Configuration

Strict mode is enabled. Key settings in `tsconfig.json`:
- `strict: true`
- `noUnusedLocals: true`
- `noUnusedParameters: true`
- Target: ES2020

## Code Style Guidelines

### TypeScript

- Always use explicit types for function parameters and return types
- Use `ref<T>()` and `computed<T>()` with type parameters
- Avoid `any` - the codebase uses strict TypeScript
- Handle errors with try/catch blocks and meaningful error messages

### Vue 3 Composition API

- Use `<script setup lang="ts">` syntax
- Prefer Composition API over Options API
- Use `ref()` for reactive primitives, `reactive()` for objects
- Clean up side effects in `onUnmounted()` (lifecycle hooks available: onMounted, onUnmounted, onUpdated, etc.)
- Template refs typed as `ref<HTMLElement>()`

### Imports

```typescript
// Vue core
import { ref, computed, onUnmounted } from 'vue'

// Keep imports sorted alphabetically within groups
```

### Naming Conventions

- **Variables/functions**: camelCase (`captureScreen`, `isCanvasSet`)
- **Components**: PascalCase (`App.vue` -> `App`)
- **CSS classes**: kebab-case (`.capture-btn`, `.canvas-container`)
- **Constants**: UPPER_SNAKE_CASE if module-level constants

### Template Guidelines

- Use `v-if`/`v-show` conditionally
- Bind events with `@click` syntax
- Bind styles with `:style` object syntax
- Use `scoped` attribute on `<style>` blocks

### CSS

- Use scoped styles in components
- Prefer CSS custom properties for theme values
- Use flexbox/grid for layouts
- Class naming: BEM-lite (block__element--modifier)

### Error Handling

```typescript
try {
  // async operations
} catch (err) {
  console.error('Descriptive message:', err)
}
```

### File Structure

```
src/
  App.vue          # Main application component
  main.ts          # Application entry point
```

### Browser APIs

- Uses `navigator.mediaDevices.getDisplayMedia()` for screen capture
- Uses Canvas 2D API (`getContext('2d')`, `getImageData()`)
- Uses `requestAnimationFrame()` for animation loops

## Important Notes

- Clean up `requestAnimationFrame` with `cancelAnimationFrame` in `onUnmounted`
- Always check for null/undefined before accessing DOM elements
- Canvas dimensions must be set before drawing

## Linting

No ESLint or Prettier is configured. Ensure code is formatted consistently before committing.
