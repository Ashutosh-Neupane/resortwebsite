# Resort Website

A resort landing page and photo gallery in Next.js.

## Features

- Home page
- `/gallery`: photo gallery

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 3, shadcn/ui

## Run it locally

You need Node.js 24 (see `.nvmrc`).

```bash
git clone https://github.com/Ashutosh-Neupane/resortwebsite.git
cd resortwebsite
npm install
npm run dev
```

Open <http://localhost:3000>.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Build for production |
| `npm run start` | Serve the production build |

## Structure

```
app/
├── page.tsx           Home
└── gallery/page.tsx   Gallery
```
