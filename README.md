# Three Dinners (working title — MVP landing page)

Validation-stage landing page for the budget meal-planning app described in
[`meal-app-spec.md`](meal-app-spec.md). This is **not** the app — it's a
single static page to test the hook and capture interested emails before any
recipe/pricing infrastructure gets built (see spec Section 9).

## Status

- [x] Project folder + git initialized
- [x] Landing page built (`index.html`, `styles.css`)
- [ ] Tally form created and embedded (placeholder ID in `index.html` — see below)
- [ ] Deployed to GitHub Pages
- [ ] UTM links generated per distribution channel
- [ ] Posted in 3-4 communities (spec Section 9, step 5)
- [ ] 2-week signup window tracked against the 15-20 signup target

## Setup: connect the email form

The page currently has a placeholder Tally embed. To make signups actually work:

1. Create a free form at [tally.so](https://tally.so) with a single **Email** field.
2. Open **Share → Embed**, copy the form ID (the part after `tally.so/r/`).
3. In `index.html`, replace `YOUR_FORM_ID` in the `data-tally-src` attribute with that ID.

## Deploy to GitHub Pages

1. Push this repo to GitHub (create a new repo, then `git remote add origin <url>` and `git push -u origin main`).
2. In the repo on GitHub: **Settings → Pages → Source**, select the `main` branch and `/ (root)` folder.
3. GitHub will publish at `https://<username>.github.io/<repo-name>/`.

## UTM tracking

When sharing the link per community/channel, append UTM params, e.g.:

```
https://<username>.github.io/<repo-name>/?utm_source=reddit&utm_medium=post&utm_campaign=mvp_validation
```

Swap `utm_source` per channel (reddit, parenting_group, personal_network, etc.) to see which framing converts in Tally's response data.

## Local preview

No build step — just open `index.html` in a browser, or serve it locally:

```bash
python -m http.server 8000
```
