# Acme Analytics — Demo App

A tiny static marketing site used to demo **Understudy's** GitHub integration.

During a meeting, when someone says something like *"the pricing page still has the old numbers, let's update it,"* Understudy:

1. Opens a GitHub **issue** describing the change, and
2. Opens a **pull request** with the actual code edit — held for one-tap human approval.

## Structure

- `index.html` — the pricing page (plans, prices, footer)
- `styles.css` — styling

## Run locally

Just open `index.html` in a browser, or:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```
