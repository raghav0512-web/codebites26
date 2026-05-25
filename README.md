# CodeBites26 Landing Page

This repository contains a single-page static website built in `index.html`.

## How to use

- Open `index.html` directly in your browser.
- Deploy to GitHub Pages by using the repository root as the source.
- Deploy to Vercel by connecting this repository and using the root as the project path.

## GitHub Pages

1. Push this repository to GitHub.
2. In repository settings, enable GitHub Pages and select the `main` branch (or your default branch) as the source.
3. Ensure `index.html` is in the repository root.

## Vercel

1. Sign in to Vercel and import this repository.
2. Set the root directory to the repository root.
3. Vercel will detect `vercel.json` and deploy the static site automatically.

## Notes

- `index.html` is the default homepage for GitHub Pages and Vercel.
- `vercel.json` ensures the app serves `index.html` for all routes.
- No build step is required.
