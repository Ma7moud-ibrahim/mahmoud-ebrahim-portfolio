# Portfolio

My portfolio site: a single static page, no build step, no framework.

https://ma7moud-ibrahim.github.io/mahmoud-ebrahim-portfolio/

## What is on the page

- Hero with the headline, a short summary, and links to GitHub, the résumé, and the phone number.
- A screenshot rail of Bookly across the top.
- Work: seven projects, with real app screenshots for Bookly and Store App.
- Stack: the languages, frameworks and tools I work with.
- About: education and certifications.
- Footer with email, GitHub, Codeforces, the résumé and the phone number.

## Structure

```
index.html        the page
css/style.css     all styles, one file
fonts/            local Inter and Space Grotesk, latin subset
assets/           app screenshots used on the page
```

Fonts and screenshots are local, so the page has no external requests apart from the links.

## Preview locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then go to http://localhost:8000.

## Deploy

GitHub Pages serves the `portfolio-refresh` branch, root folder. Push to that branch and Pages rebuilds the site.
