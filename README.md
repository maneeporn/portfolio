# Bowwie's portfolio

A one-page static site: `index.html` holds all the HTML, CSS and JavaScript. No build step.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

## Deploy on Vercel

The repo is connected to Vercel, which deploys every push to `main`. `vercel.json` tells Vercel this is a static site: no framework, no install and no build, so it serves the files at the repo root as they are.

## Publish on GitHub Pages (alternative)

1. Create a public repo, for example `maneeporn.github.io` (or any name).
2. Push this folder to the `main` branch.
3. In the repo, go to **Settings → Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`.
4. The site appears at `https://<username>.github.io/` (or `https://<username>.github.io/<repo>/`) within a minute or two.

## Use your own domain

1. Add a file named `CNAME` to the repo root containing only your domain, for example:

   ```
   maneeporn.dev
   ```

2. At your domain registrar, add DNS records:
   - Apex domain (`maneeporn.dev`): four `A` records pointing to
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www` subdomain: a `CNAME` record pointing to `<username>.github.io`
3. Back in **Settings → Pages**, enter the domain under **Custom domain**, wait for the DNS check, then tick **Enforce HTTPS**.

## Things to update

- `og:` tags in `<head>` if you add a preview image.
