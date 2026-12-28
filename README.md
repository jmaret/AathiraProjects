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

## Credit memo

The PNW credit study memo is published as HTML at `pnw-credit-memo.html` and linked from the Macro Regional Credit Study project.

## M&A model

Project Hyperscale is shown from the M&A Financial Modeling project as an Excel model viewer. The workbook is stored at `assets/Project_Hyperscale_M&A_Model.xlsx`.

## Kept private by design

- **Resume PDF** is not stored in this repository and is not offered for public download.
- **Credit memo PDF** (`Aathira_Maret_PNW_Credit_Memo.pdf`) stays private and is not stored in this repository or offered for download. The public write-up is the HTML page.
- **M&A model PDF** (`Project_Hyperscale_M&A_Model.pdf`) stays private and is not stored in this repository or offered for download. The public example is the Excel workbook and the on-site model viewer.
- **Contact details** (email, phone, street address) are not published on the site.
- The Contact section shows “Coming soon” with the planned public features.
- Share the resume, memo PDF, M&A model PDF, or contact details only case by case, outside GitHub and the public site.

## Future Features

- A public way to get in touch.
- A downloadable resume functionality for sharing publicly.

## Still empty by design

- **Photo** can be added later in the hero without restructuring the page.
