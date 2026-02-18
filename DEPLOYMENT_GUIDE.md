# Zerodha Clone - Deployment Guide

## Part 1: Push to GitHub

### Step 1: Create GitHub Repository
1. Go to https://github.com/new
2. Repository name: `zerodha-clone`
3. Description: "Zerodha Clone - React Landing Page"
4. Choose Public (for free hosting)
5. Click "Create repository"

### Step 2: Add Remote and Push
Copy the commands from GitHub (they'll look like this):

```bash
# Navigate to the project
cd "d:\Zerodha project"

# Add remote repository
git remote add origin https://github.com/YOUR_USERNAME/zerodha-clone.git

# Rename branch to main
git branch -M main

# Push to GitHub
git push -u origin main
```

---

## Part 2: Free Hosting Options

### Option 1: Vercel (RECOMMENDED - Easiest)
1. Go to https://vercel.com
2. Sign up with GitHub
3. Click "Import Project"
4. Select `zerodha-clone` repository
5. Framework: React
6. Build Command: `cd frontend && npm run build`
7. Output Directory: `frontend/build`
8. Click "Deploy"
9. Done! You'll get a live URL like: https://zerodha-clone.vercel.app

### Option 2: Netlify
1. Go to https://netlify.com
2. Sign up with GitHub
3. Click "New site from Git"
4. Connect to GitHub
5. Select `zerodha-clone` repository
6. Build Command: `cd frontend && npm run build`
7. Publish Directory: `frontend/build`
8. Click "Deploy site"
9. Done! You'll get a URL like: https://zerodha-clone.netlify.app

### Option 3: GitHub Pages
1. Go to your repository Settings
2. Scroll to "Pages"
3. Select "Deploy from a branch"
4. Choose "main" and "/root"
5. Click Save
6. Your site will be available at: https://YOUR_USERNAME.github.io/zerodha-clone/

---

## Part 3: Manual GitHub Push Instructions

Run these commands in order:

```bash
cd d:\Zerodha project

# Check status
git status

# Add all files
git add .

# Commit changes
git commit -m "feat: Complete Zerodha clone with all fixes and images"

# Add GitHub remote
git remote add origin https://github.com/YOUR_USERNAME/zerodha-clone.git

# Push to main branch
git push -u origin main
```

---

## Quick Setup Script

Run this to do everything at once:

```bash
cd d:\Zerodha project

git remote add origin https://github.com/YOUR_USERNAME/zerodha-clone.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.
