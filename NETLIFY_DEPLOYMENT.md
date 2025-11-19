# Netlify Deployment Instructions

Your GrahmOS documentation site is now in a standalone repository and ready to deploy!

**Repository:** https://github.com/Greenmamba29/grahmos-docs

## Option 1: One-Click Deploy (Fastest)

Click this button to deploy directly to Netlify:

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/Greenmamba29/grahmos-docs)

## Option 2: Manual Deployment via Netlify UI

1. Go to https://app.netlify.com/
2. Click "Add new site" → "Import an existing project"
3. Choose "Deploy with GitHub"
4. Select the repository: `Greenmamba29/grahmos-docs`
5. Configure build settings:
   - **Branch to deploy:** `main`
   - **Base directory:** (leave empty)
   - **Build command:** (leave empty)
   - **Publish directory:** `.` (or leave empty, will use root by default)
6. Click "Deploy site"

## Option 3: Netlify CLI

```bash
# Install Netlify CLI if you haven't already
npm install -g netlify-cli

# Navigate to your docs directory
cd /Users/paco/grahmos-demo/docs

# Login to Netlify
netlify login

# Deploy
netlify deploy --prod
```

## Why This Works Now

**The Problem Before:**
- The docs were inside a Next.js project
- Netlify detected Next.js and tried to run the Next.js build process
- This overrode the static file deployment

**The Solution:**
- Docs are now in a standalone repository
- No `package.json` or Next.js configuration
- Netlify will deploy as pure static files
- The `netlify.toml` configuration explicitly sets publish directory to `.` (root)

## Verification

After deployment, your site should:
- ✅ Load instantly (no build process)
- ✅ Display `index.html` at the root URL
- ✅ Have working links between pages
- ✅ Show the emergency maps demo
- ✅ Service worker enables offline functionality

## Custom Domain (Optional)

Once deployed, you can:
1. Go to Site settings → Domain management
2. Add your custom domain
3. Netlify will provide DNS instructions

## Environment

- **Type:** Static site
- **Runtime:** None (pure HTML/CSS/JS)
- **Build time:** ~5 seconds
- **Deploy time:** ~10 seconds

Your site will be live at: `https://[site-name].netlify.app`
