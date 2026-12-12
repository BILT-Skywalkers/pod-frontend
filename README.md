# Pod frontend

The Pod web app: React, Vite and TypeScript. Live at https://pod-building-carts.netlify.app

**This is a copy.** The working version is `apps/web` in [pod-backend](https://github.com/BILT-Skywalkers/pod-backend), where it's built and deployed together with the API. Make changes there. Copied from pod-backend commit `129ac98`.

It doesn't build on its own, because it imports API types from the backend. To run it:

```
git clone https://github.com/BILT-Skywalkers/pod-backend
cd pod-backend
npm install
cp .env.example .env
npm run dev        # open http://localhost:5173
```

Needs Node 24 or later. No keys are needed: every integration starts on a mock.

## What's in it

| Folder | What's in it |
| --- | --- |
| `src/screens` | One file per screen |
| `src/components` | Buttons, rows, icons, prompt bar, card form, store price check |
| `src/lib` | API client, live totals, formatting, sample brand deals |
| `src/styles` | Design tokens and CSS |
| `public/products` | Product photos |

Bilt sign-in, the passcode and Brands are demo screens, and say so in the app. Seeded neighbors, prices and savings are demo data. Product photos come from the [Amazon Reviews 2023](https://amazon-reviews-2023.github.io) research dataset and [TheMealDB](https://www.themealdb.com); they belong to their brands and are here for the demo only.
