# Sneha H Bhat — Portfolio

Personal portfolio site. Plain HTML and CSS, no build step, no dependencies.

Live at **https://snehahbhat.github.io**

## Files

- `index.html` — the whole site (styles are inline in a `<style>` block)
- `assets/sneha.jpg` — circular hero portrait, 800x800
- `assets/Sneha-H-Bhat-Resume.pdf` — the downloadable resume
- `.nojekyll` — tells GitHub Pages to serve the files as-is

## Note on the resume

The PDF in `assets/` is the **public copy**: identical to the full resume except the
phone number has been removed from the header, since anything in this repo is
publicly downloadable and gets scraped. Keep the full version with the phone number
for direct applications; don't commit it here.

## Publishing

1. Create a repo named `SnehaHBhat.github.io` on GitHub (public, no README/licence —
   this folder already has the files).
2. From this folder:

       git remote add origin https://github.com/SnehaHBhat/SnehaHBhat.github.io.git
       git push -u origin main

3. In the repo: Settings -> Pages -> Source: "Deploy from a branch", branch `main`,
   folder `/ (root)`.
4. The site goes live at https://snehahbhat.github.io within a minute or two.

## Updating later

Edit `index.html`, or drop a new PDF over `assets/Sneha-H-Bhat-Resume.pdf` keeping the
same filename, then:

    git add .
    git commit -m "Update portfolio"
    git push
