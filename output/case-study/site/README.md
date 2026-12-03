# Case study site (Vercel)

Static build of `../index.html` (the Artifact source) wrapped as a full HTML document. No build step.

- Deploy from this folder: `npx vercel --prod` (first run asks you to log in and link a project).
- Or import the GitHub repo in Vercel with **Root Directory** `output/case-study/site` and framework preset **Other**.

When `../index.html` changes, regenerate this file before redeploying.
