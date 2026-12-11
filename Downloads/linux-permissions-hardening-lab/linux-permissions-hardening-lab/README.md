# Linux Permissions and Hardening Lab

A responsive React + Vite educational dashboard for practising Linux user and group management, file permissions, UFW firewall review, SSH hardening, and lab reporting.

## Requirements
- Node.js 18+ and npm
- A Linux VM (Ubuntu is used in the examples)
- VirtualBox or another VM platform

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite.

## Production build
```bash
npm run build
npm run preview
```
The production site is generated in `dist/`.

## GitHub
Create an empty GitHub repository, then from this project folder:
```bash
git init
git add .
git commit -m "Initial commit - Linux Hardening Lab"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

## Render Static Site
- New + → Static Site → connect the GitHub repository
- Root Directory: leave blank
- Build Command: `npm install && npm run build`
- Publish Directory: `dist`

## Features
- 10 navigable pages/modules
- Interactive learning checklist and progress persistence in LocalStorage
- Linux command reference with search, category filter, and copy buttons
- Permission concept builder
- Lab report form with automatic local saving and print-to-PDF support

## Safety
This website is an educational guide; it does not execute Linux commands or connect to your VM. Run commands manually in a disposable VM, understand each command first, and take a snapshot before system changes. Firewall and SSH changes can interrupt remote access. Never expose a test VM or weak credentials to the public internet.
