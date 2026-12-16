# LIFE · Health & Fitness

Two static web apps, no build step, no server:

| App | Path | What it does |
| --- | --- | --- |
| Personal Trainer | `trainer/` | 4-day A/B/C/D full-body rotation, double-progression targets, rest timer, run/walk plan to 5k, weigh-ins, overload check |
| Dietitian | `dietitian/` | Weekly meal plan, grocery list with budget and pantry, recipes, food + symptom journal with a pattern finder, body check-ins |

`index.html` at the root links to both.

## Data and privacy

- Everything is saved in the browser's `localStorage`. Nothing is sent to a server, and nothing personal is in this repo.
- Your profile (name, weights, targets, partner's name) is entered on each app's **Settings** tab.
- Data is per browser and per device. Use **Settings → Export backup** regularly, and **Import backup** to move to another device.
- All GitHub Pages sites under the same account share one origin, so they share `localStorage`. Keys are prefixed `coach.` and `diet.`.

## Run locally

Any static server works, for example:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Opening the files straight from disk (`file://`) also works in most browsers, but clipboard buttons need `http://localhost` or HTTPS.

## Deploy to GitHub Pages

1. Push this repo to GitHub.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
3. Branch: `main`, folder: `/ (root)`. Save.
4. After a minute the site is live at `https://<username>.github.io/<repo>/`.

`.nojekyll` tells Pages to serve the files as-is.

## How the Claude features were replaced

These apps started as Claude artifacts. A public page can't call Claude, so:

- The Trainer's **Coach** tab is now **Settings → Copy training summary**, which copies a ready-made prompt to paste into a Claude chat.
- The Dietitian's AI recipe idea is now **Recipes → Add your own recipe**, and the AI gut review is **Gut log → Copy journal for a Claude review**.

## Structure

```
index.html            landing page
trainer/index.html    Personal Trainer (HTML, CSS and JS in one file)
dietitian/index.html  Dietitian (HTML, CSS and JS in one file)
.nojekyll
```

Not medical advice. Check with your doctor before changing training or diet around a health condition.
