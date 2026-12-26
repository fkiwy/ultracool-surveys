# GitHub Pages

The homepage renders `README.md` through Jekyll's `include_relative` and `markdownify` filters. Keep all project prose, publications, and research resources in the README. Its existing logo uses a relative URL, which works because the website homepage is rendered at the root of the project site. The navigation labels in the layout point to the README headings; update their anchors if the headings change.

## Review without publishing

The build-only GitHub Actions workflow runs on pull requests, checks the generated homepage and uploads the rendered site as an artifact. It does not publish to GitHub Pages. To review the artifact, extract its contents into a directory named `ultracool-surveys` and, from the parent directory, run `python -m http.server 8000` (if Python is available). Open `http://localhost:8000/ultracool-surveys/`. No local Jekyll or Ruby installation is required.

## Publish after review

1. Merge the reviewed pull request into `main`.
2. Open Settings → Pages → Build and deployment.
3. Choose **Deploy from a branch**, `main`, and `/ (root)`, then Save.
4. Check the GitHub Actions deployment run and visit https://fkiwy.github.io/ultracool-surveys/.

GitHub Pages handles the Jekyll build automatically. Future updates to the README on `main` appear on the site after the hosted build. No local Jekyll installation or custom deployment workflow is needed.
