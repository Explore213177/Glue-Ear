# Behind the Drum — A Field Guide to Glue Ear

A small, static website about glue ear (otitis media with effusion): the anatomy behind it, how to recognise it, the diagnosis and treatment pathway, and space for a personal account of living with it.

No build step, no dependencies — just HTML, CSS, and a little vanilla JS.

## Structure

```
.
├── index.html                     Home page
├── what-is-glue-ear.html          Anatomy, causes, risk factors
├── symptoms.html                  Symptoms & warning signs
├── diagnosis-and-treatment.html   Clinical pathway
├── my-story.html                  Personal story — EDIT THIS before publishing
├── resources.html                 Support links & references
├── css/style.css                  All styling (design tokens at the top)
└── js/main.js                     Mobile nav toggle
```

## Before you publish

Open `my-story.html` and replace the `[BRACKETED]` placeholders with your own experience. There's an HTML comment near the top of the file with an editing guide — delete it once you're done.

## Deploying with GitHub Pages

1. Create a new repository on GitHub (e.g. `glue-ear` or `behind-the-drum`).
2. Push these files to the repository:
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings → Pages**.
4. Under "Build and deployment", set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`.
5. Save. Your site will be live within a minute or two at:
   `https://<your-username>.github.io/<repo-name>/`

## Editing content

Every page is a self-contained HTML file with the same header/footer markup, so you can edit text directly without touching a template system. Shared styling lives in `css/style.css` — colours and fonts are set as CSS variables at the top of that file if you want to adjust the palette.

## Disclaimer

This is an independent, informational project and is not medical advice. Content is summarised from public clinical sources (full list on the Resources page) and should not replace guidance from a qualified healthcare professional.
