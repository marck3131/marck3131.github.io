# Marck Joseph Koothoor: portfolio site

A single-page portfolio for GitHub Pages. No build step and no dependencies.

## Folder layout

```
<username>.github.io/
├── index.html
├── resume.pdf          (your résumé)
├── README.md
└── assets/
    ├── profile.jpg     (your photo, portrait 4:5, about 800x1000 px)
    ├── year2.jpg  year3.jpg  year4.jpg  strider.jpg
    ├── exploded-1.jpg  exploded-2.jpg ...
    └── assembly.mp4    (short clip, under 10 MB if possible)
```

## Publish

1. Create a **public** GitHub repository named `<your-username>.github.io`.
2. Upload everything above (Add file → Upload files → Commit).
3. Open *Settings → Pages*, set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
4. After about a minute, visit `https://<your-username>.github.io`.

## Filling in the content

Search `index.html` for `[` to find every placeholder. Replace:

- **Hero:** the one personal line
- **Results tabs:** the numbers and what changed
- **Projects:** the four cards (Year 2, Year 3, Year 4, Strider)
- **Timeline:** college name, year labels, and the Research Intern and Research Associate organisations
- **Featured in:** outlet names, dates and links
- **Contact:** email and profile links

## Adding images and video

Inside a placeholder block, uncomment or add:

```html
<img src="assets/exploded-1.jpg" alt="Exploded view of leg assembly">
```

For video:

```html
<video src="assets/assembly.mp4" controls muted loop playsinline preload="metadata"></video>
```

Tips: JPG or WebP, 1600 px wide, under 300 KB each. Gallery images open in a lightbox when clicked.

## Before publishing

Get your employer's approval for any image, number or description of Strider Robotics work.
