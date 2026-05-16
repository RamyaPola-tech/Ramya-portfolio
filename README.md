# Ramya P — DevOps / SRE Portfolio

A clean, dark-themed portfolio website built with pure HTML/CSS/JS.

## 🚀 Deploy to Netlify

### Option A — Drag & Drop (Fastest)
1. Go to [netlify.com](https://netlify.com) and log in
2. Drag the entire `ramya-portfolio/` folder onto the Netlify dashboard
3. Done! You'll get a live URL instantly

### Option B — Via GitHub (Recommended for auto-deploy)

#### Step 1: Create a GitHub Repo
```bash
cd ramya-portfolio
git init
git add .
git commit -m "Initial portfolio commit"
```

Go to [github.com/new](https://github.com/new), create a repo called `ramya-portfolio`, then:
```bash
git remote add origin https://github.com/YOUR_USERNAME/ramya-portfolio.git
git branch -M main
git push -u origin main
```

#### Step 2: Connect to Netlify
1. Go to [app.netlify.com](https://app.netlify.com) → **Add new site** → **Import an existing project**
2. Choose **GitHub** and select `ramya-portfolio`
3. Build settings:
   - **Build command**: _(leave empty)_
   - **Publish directory**: `.`
4. Click **Deploy site**

That's it! Every push to `main` will auto-deploy.

### Option C — Netlify CLI
```bash
npm install -g netlify-cli
netlify login
netlify deploy --dir . --prod
```

## 🎨 Customization

All content is in `index.html`. To update:
- **Contact info**: Search for `srp3364@gmail.com` / phone number
- **Add projects**: Copy a `.tl-item` block in the experience section
- **Skills**: Add/remove `<span class="tag">` elements in skill cards
- **Colors**: Edit CSS variables at the top of the `<style>` block

## 📁 Files
```
ramya-portfolio/
├── index.html      # Main portfolio (all-in-one)
├── netlify.toml    # Netlify routing config
└── README.md       # This file
```
