# PhishGuard — Phishing Email Analysis & Awareness

A React + Vite college project with ten responsive learning pages, five fictional email examples, a warning-sign checklist, ten-question quiz, reporting guidance, printable staff guide and case studies.

## Run locally
1. Install Node.js LTS.
2. Open this folder in VS Code and open Terminal.
3. Run `npm install`, then `npm run dev`.
4. Open the localhost URL shown by Vite.

## Build
Run `npm run build`. Production files are written to `dist/`.

## Deploy to Render (Static Site)
1. Push the project to GitHub.
2. In Render choose **New + → Static Site** and connect this repository.
3. Build command: `npm install && npm run build`
4. Publish directory: `dist`
5. Create the Static Site. `render.yaml` includes the SPA fallback rewrite.

## Push to GitHub
Create an empty GitHub repository, then run in this folder:
```
git init
git add .
git commit -m "Add PhishGuard awareness website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

All sample emails/domains/contact details are fictional classroom examples. The site does not send messages, visit sample links or collect credentials. Replace the sample security contact with your institution's verified contact before real-world use.
