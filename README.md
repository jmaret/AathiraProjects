# Aathira J Maret — Personal Site

One-page static site reflecting Aathira’s public professional profile. Hosted on GitHub Pages and redeployed on every push to `main`.

## Local preview

Open `index.html` in a browser, or from this folder:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Publish

1. In the GitHub repo: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
2. Push to `main` (or run the **Deploy GitHub Pages** workflow manually).
3. Site URL: `https://aathira-personal.com/` (GitHub Pages project URL: `https://jmaret.github.io/AathiraProjects/`).

## Custom domain

The custom domain is `aathira-personal.com`, with `CNAME` in the repo. Relative asset paths are used so the site works at a project path or at a custom domain root.

## Kept private by design

- **Resume PDF** is not stored in this repository and is not offered for public download.
- **Contact details** (email, phone, street address) are not published on the site.
- The Contact section tells visitors that a public contact option is still being built.
- Share the resume or contact details only case by case, outside GitHub and the public site.

## Still empty by design

- **Photo** can be added later in the hero without restructuring the page.
