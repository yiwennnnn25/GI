# Glow — Deploy to GitHub Pages

## 1. Create a repo on GitHub
- Go to github.com/new
- Name it `glow` (or whatever)
- Keep it **Private** if you want (GitHub Pages works fine with private repos)
- Do NOT initialize with README — leave it empty
- Click Create

## 2. Push from your Mac
Open Terminal, navigate to where you have Glow.html, then:

```bash
git init
git add Glow.html
git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/glow.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.

## 3. Enable GitHub Pages
- Go to your repo on GitHub
- Settings tab → Pages (left sidebar)
- Under "Build and deployment", select Source: **Deploy from a branch**
- Branch: **main**, folder: **/ (root)**
- Click Save
- Wait ~30 seconds
- Copy the URL it gives you (will be `https://YOUR_USERNAME.github.io/glow/`)

## 4. Open on your phone
- Paste that URL into your phone's browser
- Bookmark it
- All your data stays in your phone's browser storage (localStorage)
- Open Glow via GitHub from any device — but your data doesn't sync between devices unless you **Export from one phone, Import on another**

## That's it.
Every time you make changes and want to push them:
```bash
git add Glow.html
git commit -m "describe your change"
git push
```

The website updates in ~30 seconds.
