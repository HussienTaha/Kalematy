# Kalematy

A word-guessing game: guess the hidden word within 10 attempts. Built as a single-page app with React, TypeScript and Vite, styled with Tailwind CSS.

**Live demo:** https://kalematy-sage.vercel.app

## Tech stack

- React 19 + TypeScript
- Vite (with the React plugin)
- Tailwind CSS + PostCSS + Autoprefixer
- ESLint with React Hooks and React Refresh plugins

## Getting started

```bash
npm install
npm run dev
```

Then open the local URL Vite prints.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check with `tsc -b`, then build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Project structure

```text
.
├── public/             # Static assets
├── src/                # React + TypeScript game source
├── index.html          # Vite entry page
├── tailwind.config.js  # Tailwind configuration
├── tsconfig.json       # TypeScript configuration
└── vite.config.ts      # Vite configuration
```
