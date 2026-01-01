NexusLeverage.io landing page (React + Vite + Tailwind)

Run locally:
  1) Install Node.js (18+ recommended)
  2) npm install
  3) npm run dev

Build:
  npm run build
  npm run preview

Deploy notes:
  - Vercel: Framework Preset = Vite. Build Command = npm run build. Output Directory = dist
  - Netlify: Build Command = npm run build. Publish Directory = dist

Customize:
  - Update copy in src/sections/*.jsx
  - Update brand color in tailwind.config.cjs (theme.extend.colors.brand)
  - Update SEO tags in index.html
