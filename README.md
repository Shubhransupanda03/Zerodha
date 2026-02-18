# Zerodha Clone 📈

A fully functional, responsive clone of the Zerodha landing page built with React and Bootstrap.

![React](https://img.shields.io/badge/React-18.3.1-blue)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.0-purple)
![License](https://img.shields.io/badge/License-MIT-green)

## 🌟 Features

- ✅ Responsive design with Bootstrap
- ✅ Multi-page navigation with React Router
- ✅ Beautiful landing page with hero section
- ✅ Product showcase (Kite, Console, Coin, etc.)
- ✅ Pricing information
- ✅ Team information
- ✅ Support ticket system
- ✅ Account signup page
- ✅ Professional styling with all assets

## 🚀 Live Demo

- **Vercel**: [Deploy to Vercel](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/zerodha-clone)
- **Netlify**: [Deploy to Netlify](https://app.netlify.com/start/deploy?repository=https://github.com/YOUR_USERNAME/zerodha-clone)

## 📁 Project Structure

```
zerodha-clone/
├── frontend/
│   ├── public/
│   │   ├── media/images/          # All product images
│   │   ├── index.html
│   │   └── manifest.json
│   ├── src/
│   │   ├── landing_page/
│   │   │   ├── home/              # Home page components
│   │   │   ├── about/             # About page
│   │   │   ├── products/          # Products page
│   │   │   ├── pricing/           # Pricing page
│   │   │   ├── support/           # Support page
│   │   │   ├── signup/            # Signup page
│   │   │   ├── Navbar.js
│   │   │   └── Footer.js
│   │   ├── index.js               # App entry point with routing
│   │   └── index.css              # Global styles
│   ├── package.json
│   └── build/                     # Production build
├── images/                        # Source images
├── .gitignore
├── DEPLOYMENT_GUIDE.md
└── README.md
```

## 🛠️ Tech Stack

- **Frontend**: React 18.3.1
- **Styling**: Bootstrap 5.3.0, CSS
- **Routing**: React Router DOM v6
- **Icons**: Font Awesome 6.4.0
- **Build Tool**: React Scripts (Create React App)
- **Package Manager**: npm

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/zerodha-clone.git
cd zerodha-clone

# Navigate to frontend
cd frontend

# Install dependencies
npm install

# Start development server
npm start
```

The app will open at `http://localhost:3000`

## 🏗️ Build for Production

```bash
cd frontend
npm run build
```

This creates an optimized production build in the `build/` folder.

## 📤 Deployment

### Option 1: Vercel (Recommended)
```bash
npm install -g vercel
vercel
```

### Option 2: Netlify
```bash
npm install -g netlify-cli
netlify deploy --prod --dir=frontend/build
```

### Option 3: GitHub Pages
See `DEPLOYMENT_GUIDE.md` for detailed instructions.

## 🔧 Available Scripts

- `npm start` - Start development server
- `npm run build` - Build for production
- `npm test` - Run tests
- `npm run eject` - Eject from Create React App (not reversible)

## 📝 Pages

1. **Home** (`/`) - Landing page with hero, awards, stats, pricing
2. **About** (`/about`) - Company info and team
3. **Products** (`/product`) - Product showcase and ecosystem
4. **Pricing** (`/pricing`) - Brokerage and fee details
5. **Support** (`/support`) - Support tickets and help
6. **Signup** (`/signup`) - Account opening form

## 🐛 Issues Fixed

- ✅ Added missing dependencies (react-router-dom, bootstrap)
- ✅ Fixed React `class` → `className` anti-patterns
- ✅ Added alt text to all images (accessibility)
- ✅ Corrected spelling and typos
- ✅ Removed duplicate component rendering
- ✅ Implemented Signup component
- ✅ Fixed styling and layout issues
- ✅ Added Font Awesome icon support

## 📄 License

MIT License - feel free to use this project for learning and portfolio purposes.

## ⚠️ Disclaimer

This is a **learning/portfolio project** and is **NOT affiliated with Zerodha Broking Ltd.** It's created for educational purposes only to demonstrate React development skills.

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 Support

For questions or issues, please open a GitHub issue.

---

**Made with ❤️ using React**
