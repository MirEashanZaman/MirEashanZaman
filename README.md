# Mir Eashan Zaman — 3D Portfolio

A responsive, dark-cinematic portfolio with an interactive Three.js hero scene, project case-study modals, scroll reveals, responsive navigation and a teal visual system.

## Run locally

Because this site uses JavaScript modules, run it through a local web server rather than opening `index.html` directly.

### Python
```bash
python -m http.server 8000
```
Then visit http://localhost:8000

### VS Code
Use the Live Server extension and open `index.html`.

## Deploy to GitHub Pages

1. Create a repository for the portfolio (or use the repository currently published at `mireashanzaman.github.io/MirEashanZaman-Portfolio`).
2. Upload `index.html`, `styles.css`, `app.js`, and this README to the repository root.
3. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. The Three.js module is loaded from jsDelivr, so visitors need an internet connection for the 3D hero scene.

## Customize

- Project names, summaries, technologies and URLs are in the `projects` array at the top of `app.js`.
- Colors, typography and responsive styling are in `styles.css`.
- The 3D sculpture, lights, particles and animation are in the Three.js section at the bottom of `app.js`.

## Included projects

AI Customer Support Platform · KothaGuard: Scam Shield · Teach Me Back + Cert Node · Student Tuition Payment Agent · PharmaTrace-ES · Oil Supply & Delivery Platform · Fearless Draft Organizer.

The portfolio also links to the user's existing GitHub, LinkedIn, Microsoft Learn profile and email.
