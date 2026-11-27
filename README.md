# Hearspace landing page

A single-page, static landing site for Hearspace: the largest mental health awareness platform and the tools to help you figure out your mental health journey.

No build step and no dependencies. Everything is in `index.html` (HTML, CSS and JavaScript). Fonts load from Google Fonts.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy on GitHub Pages

1. Create a new repository and push these files to the `main` branch.
2. In the repository, go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/` after a minute or two.

## What's inside

- Kinetic hero headline and scroll-driven motion (respects `prefers-reduced-motion`)
- Sticky scroll story: "What am I feeling? / Why? / What do I do about it?" with illustrative product previews (not real data)
- Statistics section using World Health Organization figures (sources are listed on the page)
- Interactive feeling chat
- Follow on LinkedIn call to action

## Editing

- Brand colors and tokens are CSS variables at the top of `index.html` (`--accent` is the brand red).
- The page is light-only by design.
- Statistic cards are in the `facts` section. Update the numbers and the source line together.
- The care note near the footer is intentional. Keep it.
