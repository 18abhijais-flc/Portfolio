# Abhishek Jaiswal — 3D Portfolio

My personal portfolio site. Its background is a live field of 7,000 particles that turns into a new 3D shape for each section as you scroll: a sphere, a torus knot, a double helix, a block lattice, a galaxy, a mountain range and a ring.

Built with plain HTML, CSS and JavaScript plus [Three.js](https://threejs.org/) (r128, loaded from cdnjs). There's no build step and nothing to install.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set the source to **Deploy from a branch**, then choose branch `main` and folder `/ (root)`.
4. Your site goes live at `https://<your-username>.github.io/<repo-name>/`.

Tip: name the repo `<your-username>.github.io` and the site will be served at `https://<your-username>.github.io/`.

## Editing content

All text lives in `index.html`:

- **Hero, About, Education, Contact:** written directly in the HTML sections.
- **Experience, Projects, Skills, Achievements:** stored in the `jobs`, `projs`, `skills` and `achs` arrays near the top of the `<script>` block at the bottom of the file.
- **3D shapes:** the `shapes` object builds each particle formation, and `view` sets each shape's position, tilt and spin speed. Each `<section>` picks its shape with a `data-shape` attribute.

## Contact

- Email: abhishekjaiswal1964@gmail.com
- LinkedIn: [in/abhishekjaiswal18](https://www.linkedin.com/in/abhishekjaiswal18)
