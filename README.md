# Gokul Portfolio (React)

This project is a simple React portfolio landing page template. Replace the placeholder text and links with your real content.

## Local development

1. Install dependencies:

   npm install

2. Start development server:

   npm start

The dev server runs on http://localhost:3000 by default.

## Prepare repository and push to GitHub

Run these commands from the project root (/home/gokul/programs/react-app):

```bash
# install git if needed (Ubuntu/Debian)
sudo apt update
sudo apt install -y git

# configure git (if not configured already)
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# initialize and commit
git init
git add .
git commit -m "Initial portfolio site" -m "Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>"
git branch -M main

# create remote on GitHub and push (replace USERNAME and repo name)
# Option A: using SSH (recommended if set up):
git remote add origin git@github.com:USERNAME/gokul-portfolio.git

# Option B: using HTTPS:
# git remote add origin https://github.com/USERNAME/gokul-portfolio.git

git push -u origin main
```

If you don't have sudo or are on another OS, see Alternatives below.

## Deploy to Vercel (CLI)

Install Vercel CLI and deploy:

```bash
# install vercel CLI
npm install -g vercel

# login (follows browser auth)
vercel login

# deploy (run from project root)
vercel --prod
```

The CLI will ask about project name and build settings. For Create React App use:
- Build command: npm run build
- Output directory: build

After deployment, Vercel prints the site URL.

## Alternatives & OS-specific notes

- Ubuntu/Debian (install git):
  sudo apt update && sudo apt install -y git

- Fedora/CentOS/RHEL (dnf):
  sudo dnf install -y git

- Arch Linux:
  sudo pacman -S git

- macOS (Homebrew):
  brew install git

- Windows:
  Install Git for Windows from https://git-scm.com/download/win or use Git Bash.

## Quick local build check before deploy

```bash
npm install
npm run build
npx serve -s build
# open http://localhost:5000
```

## Notes

- The contact form in this template is a mock and shows an alert. To receive messages, integrate an API or serverless function.
- To enable automatic redeploys on push, connect the GitHub repo in the Vercel dashboard.

If you want, I can:
- Create a GitHub repo for you if you give access (not recommended — keep credentials private)
- Walk you through the vercel --prod deploy output and troubleshoot any errors you paste here
- Add a small Github Actions workflow or a vercel.json if you prefer specific settings
