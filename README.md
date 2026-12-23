# Auwal Haruna Abdullahi — Portfolio

Upgraded static portfolio site. No build step — plain HTML/CSS/JS, ready for GitHub Pages.

## Structure

```
index.html
assets/
  css/style.css
  js/main.js
  images/   profile, about + 4 project screenshots (reused from the old site)
  files/    4 downloadable project archives (.rar, copied from the old site)
```

Note on downloads: the original project files were `.rar` archives and no extractor was
available when this site was built, so the original `.rar` files were copied into
`assets/files/` with clean names and linked locally (self-contained — they no longer
depend on the old site). Recommended improvement: extract each archive and re-upload
the workbook as a plain `.xlsx` so reviewers can open it in one click, then update the
four download links in `index.html`.

## Deploy to GitHub Pages (new account)

1. Create the GitHub account with email `auwalhrnn@gmail.com` and pick a username
   (e.g. `auwalhrn` if available — the site URL will be `https://USERNAME.github.io`).
2. Create a **public** repository named exactly `USERNAME.github.io`
   (replace USERNAME with the account username). Do not initialise with a README.
3. Upload **all files in this folder** to the repository root — `index.html` must sit
   at the top level, alongside the `assets/` folder. Easiest: on the repo page use
   “uploading an existing file” and drag everything in, or push with git:
   ```
   git init
   git add .
   git commit -m "Upgraded portfolio"
   git branch -M main
   git remote add origin https://github.com/USERNAME/USERNAME.github.io.git
   git push -u origin main
   ```
4. In the repo go to **Settings → Pages**: Source = “Deploy from a branch”,
   Branch = `main`, folder = `/ (root)`. Save.
5. Wait 1–2 minutes, then open `https://USERNAME.github.io` and check every section,
   image and download link.

## Before/after publishing checklist

- [ ] Confirm contact email/phone are correct (auwalhrnn@gmail.com, +234 816 415 8407).
- [ ] Replace `.rar` downloads with `.xlsx` when possible (see note above).
- [ ] Old site (auwalhrn.github.io) still shows the old email/LinkedIn — once the new
      site is live, use the new URL on applications and your CV.
