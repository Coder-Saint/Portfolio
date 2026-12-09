# Portfolio site

This folder contains the static portfolio website deployed from this repository.
It has no build step or package dependencies. Keep `index.html` and `CV.pdf`
together; the Download CV links depend on that relative path.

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

The live site is [deployed on Vercel](https://portfolio-pgzq.vercel.app/). Push
changes to `main` to trigger a new production deployment. The Vercel project
uses this folder as its root directory. For repository details, see
[../README.md](../README.md).
