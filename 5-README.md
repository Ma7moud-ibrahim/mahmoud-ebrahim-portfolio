# Portfolio

Personal portfolio site for Mahmoud Abo Shousha, Flutter developer.

Static HTML, CSS and JavaScript. No build step, no framework, no dependencies beyond Google Fonts.

## Structure

```
.
├── index.html
├── css/style.css
├── js/script.js
├── icon/artificialintelligence2.ico
└── image/myPhotoProfile.png
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000

## Deploy on GitHub Pages

1. Push to `main`.
2. Settings, Pages, Source: Deploy from a branch, branch `main`, folder `/ (root)`.
3. The site goes live at https://ma7moud-ibrahim.github.io/mahmoud-ebrahim-portfolio/

## Editing

- Copy lives in `index.html`, one section per block with a comment-free, readable structure.
- Colours, spacing and type scale are CSS custom properties at the top of `css/style.css`.
- Adding a project means copying one `<article class="project">` block and changing the title, text, chips and link.

## Contact

mahmoud.ibrahim.20k@gmail.com
