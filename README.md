# Ourrootsbiz — Site

A directory-style site: the homepage links out to each venture.

```
/                → homepage (choose Books or Culinary)
/books/          → book & journal catalog, links to KDP + publications
/culinary/       → generic culinary venture placeholder
```

## 1. Edit the content

**Homepage (`index.html`)** — the two tiles linking to `/books/` and `/culinary/`.
To add a third venture later: create a new folder (e.g. `/travel/`) with its
own `index.html`, `styles.css`, `script.js`, then duplicate a `.tile` block
on the homepage pointing to `/travel/`.

**Books (`/books/index.html`)** — duplicate a `.card` block per book (update
the KDP link, title, blurb) and a `.entry` block per journal piece (update
the date, title, outlet, and link). Full notes are in the comments at the
top of that file.

**Culinary (`/culinary/index.html`)** — replace `[Venture Name]`, rewrite
the hero tagline, and duplicate a `.label-card` block per offering
(catering, recipes, pop-ups, etc.). This is a placeholder page — swap it
out entirely once the real culinary site is ready, it just needs to keep
living at `/culinary/`.

## 2. Deploy to Netlify (free plan)

If using GitHub: make sure ALL folders (`/books`, `/culinary`) and the root
`index.html`, `styles.css`, `script.js` are uploaded to the repo root —
same level, not nested inside another folder. Then in Netlify:
**Add new site → Import an existing project → GitHub** → pick the repo.
Leave build command empty, publish directory as `/` (root).

## 3. Point ourrootsbiz.com at it (GoDaddy DNS — apex/root domain)

Since this is the **root domain** (not a subdomain like `books.ourrootsbiz.com`),
GoDaddy won't allow a plain CNAME on it — you need an A record (or GoDaddy's
ALIAS-style option if offered) instead.

1. In Netlify: open your site → **Domain management → Add a domain** →
   enter `ourrootsbiz.com`. Netlify will show you the exact DNS values to
   use for the apex domain (it may recommend using **Netlify DNS** instead
   of GoDaddy's — either works, see note below).
2. In GoDaddy → **My Products → DNS** next to your domain:
   - **Option A (A record):** add/edit the `A` record for `@` (root) to
     point to the IP address Netlify's domain page shows you.
   - **Option B (recommended by Netlify):** delegate DNS to Netlify by
     changing your domain's **nameservers** at GoDaddy to the ones Netlify
     provides. This lets Netlify manage all records automatically
     (including `www`) and tends to be more reliable than manual A records.
3. Also add a `www` redirect: in Netlify's domain settings, set
   `www.ourrootsbiz.com` to redirect to `ourrootsbiz.com` (or vice versa;
   Netlify has a one-click toggle for this once the domain is added).
4. Wait for propagation, then Netlify auto-issues free HTTPS once verified.

## Notes

- Free plan limits: 100GB bandwidth/month, 300 build minutes/month —
  plenty for a small directory site like this.
- Each venture folder is self-contained (its own CSS/JS), so ventures can
  look completely different from each other without conflicts.
