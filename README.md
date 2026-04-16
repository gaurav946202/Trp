# 🚨 Breaking News Hook Generator

Generate ultra-dramatic Hindi news headlines from any input.

## Quick Start

```bash
npm install
cp .env.local.example .env.local
# Add your OpenAI API key to .env.local
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## Deploy to Vercel

```bash
npx vercel
# Set OPENAI_API_KEY in Vercel dashboard → Settings → Environment Variables
```

## Stack
- Next.js 14 (App Router)
- Tailwind CSS
- OpenAI GPT-4o-mini
- Vercel-ready

## Files
```
app/
  layout.jsx          # Root layout with Devanagari font
  globals.css         # Tailwind + custom animations
  page.jsx            # Main UI (client component)
  api/generate/
    route.js          # POST /api/generate — calls OpenAI
components/
  NewsCard.jsx        # Individual headline card
  Ticker.jsx          # Scrolling news ticker
```
