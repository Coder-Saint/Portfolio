# Rishi Raj Chauhan — Portfolio

A static portfolio site. It has no build step or package dependencies. Keep
`index.html` and `CV.pdf` together; the Download CV links use that relative path.

## Run locally

From this directory, run:

```powershell
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

## Customize

- Replace `CV.pdf` with the updated resume, keeping the same filename.
- To add live project demos, find `const LIVE=` in `index.html` and set the
  corresponding project URLs. Leave a value empty to show only its GitHub link.

## Publish with GitHub Pages

The workflow in `.github/workflows/deploy.yml` deploys the site automatically
when you push to the `main` branch.

1. Create an empty repository on GitHub. Do not initialize it with a README.
2. From this directory, initialize and push the site:

   ```powershell
   git init -b main
   git add index.html CV.pdf README.md .gitattributes .github/workflows/deploy.yml
   git commit -m "Add portfolio site"
   git remote add origin https://github.com/USERNAME/REPOSITORY.git
   git push -u origin main
   ```

   Replace `USERNAME` and `REPOSITORY` with your GitHub account and repository.
3. In the repository, open **Settings → Pages** and set the build and deployment
   source to **GitHub Actions**.
4. The workflow runs on every push to `main`. Find the published URL under
   **Settings → Pages**.

The deployment includes only `index.html` and `CV.pdf`; repository metadata and
other files are not published.
