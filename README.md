# React Basics

This project is a step-by-step learning application for React and TypeScript.
It starts with the standard Vite scaffold and will grow lesson by lesson.

## Requirements

- Node.js
- npm

## Setup

```powershell
npm install
npm run dev
```

The development command starts Vite locally and prints the browser URL.
The initial page is the unmodified Vite React TypeScript template.
No styling framework or UI component library is installed.

## Project structure

- `index.html` is the browser entry document. Its `div#root` element is the mount point for React.
- `src/main.tsx` finds `div#root`, creates a React root, and renders `App`.
- `src/App.tsx` contains the first React component.
- `src/App.css` contains component-specific styles for `App`.
- `src/index.css` contains global styles.
- `src/assets/` contains assets imported by source files.
- `public/` contains files that Vite can serve without being imported by JavaScript.
- `vite.config.ts` configures Vite and enables the React plugin.
- `tsconfig.json` combines the app and Vite configuration projects.
- `tsconfig.app.json` configures TypeScript for the browser application in `src/`.
- `tsconfig.node.json` configures TypeScript for Node-based tooling such as `vite.config.ts`.
- `package.json` defines dependencies and npm scripts.

## React rendering flow

1. The browser loads `index.html`.
2. The browser loads `/src/main.tsx` as a JavaScript module.
3. `main.tsx` finds `<div id="root"></div>` and attaches React to it.
4. React renders `App` into that DOM element.
5. Vite's development server serves the files and supports hot module replacement.

There is no application-rendering server here. React builds the visible DOM in the user's browser.
