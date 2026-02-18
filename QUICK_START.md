# ⚡ Quick Start - Push to GitHub & Deploy

## 1️⃣ Push to GitHub (1 minute)

```bash
cd d:\Zerodha project

# Add remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/zerodha-clone.git

# Rename branch to main
git branch -M main

# Push to GitHub
git push -u origin main
```

---

## 2️⃣ Deploy to Vercel (2 minutes)

### Easiest Way - Just Click:

1. Go to https://vercel.com/new
2. Click "Import Project"
3. Paste: `https://github.com/YOUR_USERNAME/zerodha-clone`
4. Click Import
5. **Build Command**: `cd frontend && npm run build`
6. **Output Directory**: `frontend/build`
7. Click **Deploy**
8. Done! ✅ Get your live URL

### Or use CLI:

```bash
npm install -g vercel
cd d:\Zerodha project
vercel --prod
```

---

## 3️⃣ Your Live App

After deployment, visit your Vercel URL to see:
- ✅ Zerodha homepage with hero banner
- ✅ All product images and logos
- ✅ Working navigation
- ✅ Professional styling
- ✅ Fully responsive design

---

## 📌 Remember to Replace

```
YOUR_USERNAME → Your actual GitHub username
```

**Example:**
```
https://github.com/shubham/zerodha-clone
```

---

## 🎯 Result

| What | URL |
|------|-----|
| **GitHub** | https://github.com/YOUR_USERNAME/zerodha-clone |
| **Live App** | https://zerodha-clone.vercel.app |

---

**That's it! Your Zerodha clone is live!** 🚀
