# 🚀 Deployment Guide - Render

## Step-by-Step Deployment Instructions

### 1. Prepare Your Files
Make sure you have all these files in your project folder:
- ✅ `index.html`
- ✅ `styles.css`
- ✅ `script.js`
- ✅ `package.json` (created)
- ✅ `render.yaml` (created)
- ✅ `README.md` (created)
- ✅ All your images

### 2. Create GitHub Repository
1. Go to [GitHub.com](https://github.com)
2. Click "New repository"
3. Name it: `ramesht-bhatt-portfolio`
4. Make it **Public**
5. Upload all your files
6. Commit and push

### 3. Deploy to Render
1. Go to [Render.com](https://render.com)
2. Sign up/Login with GitHub
3. Click "New +" → "Static Site"
4. Connect your GitHub repository
5. Configure:
   - **Name:** `ramesht-bhatt-portfolio`
   - **Branch:** `main`
   - **Build Command:** `echo "Static site - no build needed"`
   - **Publish Directory:** `.` (root)
6. Click "Create Static Site"

### 4. Custom Domain (Optional)
1. In Render dashboard, go to your site
2. Click "Settings" → "Custom Domains"
3. Add your domain (if you have one)

### 5. Environment Variables
No environment variables needed for this static site.

## 🔧 Troubleshooting

### If deployment fails:
1. Check all files are uploaded to GitHub
2. Ensure `package.json` is in root directory
3. Verify `render.yaml` configuration
4. Check Render logs for errors

### If images don't load:
1. Ensure image files are in the same directory as `index.html`
2. Check file names match exactly (case-sensitive)
3. Verify image file extensions

## 📱 Testing
After deployment:
1. Test all navigation links
2. Test contact form submission
3. Check responsive design on mobile
4. Verify all images load correctly

## 🎉 Success!
Your portfolio will be live at: `https://ramesht-bhatt-portfolio.onrender.com`

---

**Need help?** Contact me at bhattramesht@gmail.com
