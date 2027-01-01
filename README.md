# Recipe app

A personal web app that builds a recipe catalogue from links (blogs, YouTube, Instagram captions/screenshots). Use it to browse recipes, decide what to cook, and generate grocery lists.

This is also a learning project: the goal is to learn how to build an app and an AI-assisted agent from scratch.

## Goals

- Import recipes from blog links, YouTube videos and Instagram captions or screenshots
- Browse and search a catalogue, with tags (e.g. high protein, under 30 mins, breakfast/lunch/dinner/dessert)
- Plan meals for a day or week
- Generate a grocery list from chosen recipes
- Realistic time estimates (including prep, preheating and cleanup)
- Ingredient substitution suggestions
- Nutrition tracking, focused on protein and fibre (daily and weekly)
- US/metric quantity toggle
- Hands-free cooking mode (keeps the screen awake)

## Stack

| Part | Choice | Cost |
| --- | --- | --- |
| Code | This GitHub repo | Free |
| Coding assistant | GitHub Copilot (free plan, to start) | Free |
| Hosting | Cloudflare Workers (with Functions) | Free |
| Database and login | Supabase | Free |
| AI features | Gemini API, Flash-Lite model, paid tier | A few euros |
| Nutrition data | Ciqual (France) plus USDA FoodData Central | Free |

Estimated total for three months of building: about €75–80, mostly from an optional Claude Pro subscription. See `PROGRESS.md` for spend tracking.

## Build order

1. **Hello world:** one HTML page deployed to Cloudflare Workers and added to the phone's home screen
2. Save a recipe by hand to Supabase
3. Import recipes from blog links
4. Tags, search and browsing
5. Grocery list and US/metric toggle (plain code, no AI)
6. YouTube and Instagram import
7. Protein and fibre tracking (calculated from Ciqual data, not guessed by AI)
8. Cooking mode, time estimates and substitutions
9. Add login

Each step has a GitHub Issue. Close it when it works on your phone.

## Running locally

_To be filled in once the first version runs._

```bash
# example, update once the project is set up
npm install
npm run dev
```

## Secrets

Never commit API keys or passwords. Keys go in a `.env` file, which is listed in `.gitignore` and never pushed to GitHub.

```
GEMINI_API_KEY=...
SUPABASE_URL=https://zpdcbhashdhxevcwfwlw.supabase.co
SUPABASE_ANON_KEY=...
```

## Folder layout

_To be filled in as the project grows. Example:_

```
recipe-app/
├── README.md
├── PROGRESS.md
├── src/                  # app code
├── public/               # static files, icons
├── local/                # locally published pages for learning, never committed
└── .env                  # local only, never committed
└── wrangler.jsonc        # for cloudflare
```

## Test recipes

Use recipes you already cook as the first test set, for example the orzo and the tahini beans.
