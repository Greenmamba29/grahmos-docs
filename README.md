# GrahmOS Demo Documentation

This repository contains the standalone documentation and demo site for GrahmOS - a distributed, offline-first operating system for emergency response and enterprise resilience.

## 🚀 Deployment

This site is deployed on Netlify and consists of static HTML, CSS, and JavaScript files.

### Quick Deploy to Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/YOUR_USERNAME/grahmos-docs)

### Manual Deployment

1. Connect this repository to Netlify
2. Configure build settings:
   - **Build command:** (leave empty)
   - **Publish directory:** `.` (root directory)
3. Deploy!

## 📁 Structure

- `index.html` - Main documentation landing page
- `demo-intro.html` - Interactive demo introduction
- `demo-summary.html` - Demo summary and overview
- `emergency-maps.html` - Emergency response mapping demo
- `enterprise-resilience-demo.html` - Enterprise use case demo
- `netlify.toml` - Netlify deployment configuration
- `sw.js` - Service worker for offline functionality
- Various markdown files with technical documentation
- Subdirectories with additional documentation organized by category

## 🔧 Configuration

The `netlify.toml` file is already configured for optimal deployment:
- Serves static files from the root directory
- No build step required
- Proper routing for SPA-like navigation

## 🌐 Local Development

Simply open any `.html` file in your browser, or use a local server:

```bash
# Python 3
python -m http.server 8000

# Node.js (if you have http-server installed)
npx http-server
```

Then visit `http://localhost:8000`

## 📝 Features

- **No Build Process**: Pure HTML/CSS/JS - deploys instantly
- **Offline Support**: Service worker enables offline functionality
- **Fast Loading**: Static files with no framework overhead
- **Interactive Demos**: Live demonstrations of GrahmOS capabilities

## 🤝 Contributing

This documentation is part of the GrahmOS ecosystem. For contributions, please ensure:
1. All links are relative and work offline
2. HTML files are self-contained when possible
3. Test on multiple browsers before submitting

## 📄 License

Part of the GrahmOS project.
