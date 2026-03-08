# Cloudflare Deployment Guide - ViroGuard Privacy Policy

## Quick Deployment Steps:

### Option 1: Cloudflare Pages (Recommended - Free & Easy)

1. **Push to GitHub:**
   ```bash
   git add index.html
   git commit -m "Add ViroGuard privacy policy page"
   git push origin main
   ```

2. **Deploy to Cloudflare Pages:**
   - Go to [Cloudflare Dashboard](https://dash.cloudflare.com)
   - Select "Pages" from left sidebar
   - Click "Create a project"
   - Connect your GitHub account
   - Select `Viroguard-privacy-policy` repository
   - Build settings:
     - Framework preset: None
     - Build command: (leave empty)
     - Build output directory: `/` (root)
   - Click "Save and Deploy"

3. **Get Your URL:**
   - After deployment, you'll get a URL like:
   - `https://viroguard-privacy-policy.[username].pages.dev`

---

### Option 2: Cloudflare Static Site (Alternative)

1. Use Cloudflare Pages (same as above) - simplest method
2. Or upload via Wrangler CLI (advanced)

---

## After Deployment:

✅ Your Privacy Policy URL will be ready  
✅ Share this link in your APK's settings/About section  
✅ Link format: `https://your-domain.pages.dev`

---

## Files in this Repository:

- `index.html` - The privacy policy page (fully styled & responsive)
- `README.md` - This guide

---

## Tips:

- The page is **mobile-optimized** and looks great on phones
- It's **fully styled** with a professional design
- **No additional files needed** - just deploy index.html
- The page is **GDPR compliant** - zero data collection

---

**Need custom domain?** Add your domain in Cloudflare settings after deployment.

Good luck! 🚀
