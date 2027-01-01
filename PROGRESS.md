# Progress

Running log of the project: what was done, what broke, and what was learned. Add an entry at the end of every work session.

## Status

- **Current milestone:** 3. Import from blog links
- **Coding tools:** GitHub Copilot (free plan)
- **Spend so far:** €0

## Milestones

- [x] 1. Hello world deployed and on phone home screen
- [x] 2. Save a recipe by hand (Supabase)
- [ ] 3. Import from blog links
- [ ] 4. Tags and search
- [ ] 5. Grocery list and US/metric toggle
- [ ] 6. YouTube and Instagram import
- [ ] 7. Protein and fibre tracking
- [ ] 8. Cooking mode, time estimates, substitutions

## Accounts and services

| Service | Account created | Notes |
| --- | --- | --- |
| GitHub | 2026-12-30 | Repo created |
| Supabase | 2026-12-30 | Free tier. Projects pause after inactivity |
| Cloudflare | 2026-12-30 | Free tier |
| Google AI Studio | 2026-12-30 | Set a spending alert |

## Spend log

| Date | Item | Amount | Running total |
| --- | --- | --- | --- |
| | | | €0 |

## Decisions

Record choices and the reason behind them, so future-you knows why.

- 2026-12-30: Web app rather than native phone app. Reason: no App Store fee, works from the home screen.
- 2026-12-30: Cloudflare Pages + Supabase for hosting and data. Reason: both have free tiers that suit a personal project.
- 2026-12-30: Nutrition numbers come from Ciqual, not from AI estimates. Reason: more reliable for protein and fibre tracking.

## Log

### 2026-12-30
- Created accounts on GitHub, Supabase, Cloudflare and Google AI Studio
- Chose GitHub Copilot (free) as the coding assistant
- **Done:** project files (README, PROGRESS) added to the repo
- **Stuck on:** nothing yet
- **Learned:** _add a line here_

### 2027-01-01
- **Done:** hello world live on Cloudflare Workers
- **Stuck on:** VS Code was using the wrong GitHub account; Cloudflare used the Workers flow, not Pages
- **Learned:** how to deploy on Cloudflare; commit + sync triggers a new deploy

- **Done:** recipes table created, first recipe saved from a local form
- **Learned:** how to create a DB on Supabase, link to an HTML page 

## Session start checklist

When starting a new session (or a new chat with Claude), paste this file and `README.md`, then say what you want to work on today.

## Session end checklist

- [ ] Add a dated entry to Log
- [ ] Tick off any finished milestone
- [ ] Commit and push with a clear message
- [ ] Close or update the relevant GitHub Issue
