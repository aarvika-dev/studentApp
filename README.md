# Todo App (JavaScript)

A simple todo app built with plain HTML, CSS, and JavaScript.

## Features

- Add todo items
- Mark items as completed
- Close (delete) individual items
- Filter todos by **All**, **Active**, and **Completed**
- Clear all completed items

## Run locally

Open `index.html` in your browser.

## Why you may not see changes on GitHub

Commits created in this environment are **local only** until you push them to your GitHub remote.

Run these commands on your machine (or in any shell that has your GitHub remote configured):

```bash
git remote add origin <your-repo-url>   # only if origin is missing
git push -u origin work
```

Then open GitHub and create/merge a PR from `work` into your default branch (`main` in most repos).

## Deploy to GitHub Pages

This repository includes a GitHub Actions workflow in:

- `.github/workflows/deploy-pages.yml`

### Steps

1. Push your code to GitHub.
2. In your repository settings, go to **Pages**.
3. Set **Source** to **GitHub Actions**.
4. Push to `main`, `master`, or `work` branch (or run the workflow manually).

After deployment, your app will be available on your GitHub Pages URL.
