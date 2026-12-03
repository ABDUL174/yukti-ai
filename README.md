# YUKTI AI — GitHub Pages site

This folder is a static HTML/CSS/JavaScript website. It does not use React, Node, npm, or a build step.

## Publish on GitHub Pages

1. Upload the contents of this folder to the root of a GitHub repository.
2. In GitHub, open **Settings → Pages**.
3. Choose **Deploy from a branch**, select the default branch, and choose **/(root)**.
4. Save. GitHub Pages will serve `index.html` directly.

The site uses relative asset paths, so it works from a repository URL such as `https://username.github.io/repository-name/`.

## Local preview

Open `index.html` directly, or run any static server from this folder, for example:

```powershell
python -m http.server 4173
```

Then open `http://127.0.0.1:4173/`.

## Notes

- The email/demo form is a front-end confirmation only until a real form endpoint is connected.
- Proposed pricing and the 79.25 Digital Independence Score are clearly labelled as indicative/example content.
- The product visuals are local SVG/PNG assets; there are no external image dependencies.
