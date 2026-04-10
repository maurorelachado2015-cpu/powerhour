# Deployment Guide

This guide explains how to deploy the Power Hour app to various hosting platforms.

## Option 1: GitHub Pages (Free & Easy)

### Steps:

1. **Create a GitHub account** (if you don't have one)
   - Go to https://github.com/signup

2. **Create a new repository**
   - Click "+" icon → "New repository"
   - Name it: `power-hour`
   - Description: "Power Hour - YouTube Playlist Player"
   - Make it public
   - Click "Create repository"

3. **Upload files**
   - Click "uploading an existing file"
   - Select all files from the power-hour folder
   - Commit changes

4. **Enable GitHub Pages**
   - Go to Settings → Pages
   - Under "Source", select "main" branch
   - Click "Save"
   - Your app will be live at: `https://yourusername.github.io/power-hour`

### Access Your App:
```
https://yourusername.github.io/power-hour/
```

## Option 2: Netlify (Free Tier Available)

### Steps:

1. **Go to https://netlify.com**
   - Click "Sign up"
   - Connect GitHub account

2. **Deploy**
   - Click "New site from Git"
   - Select "GitHub"
   - Choose "power-hour" repository
   - Click "Deploy site"

3. **Custom Domain** (optional)
   - Go to Domain settings
   - Add your custom domain

### Access Your App:
```
https://your-power-hour.netlify.app
```

## Option 3: Vercel (Free Tier)

### Steps:

1. **Go to https://vercel.com**
   - Click "Sign Up"
   - Connect GitHub

2. **Import Project**
   - Click "Import Project"
   - Paste: `https://github.com/yourusername/power-hour`
   - Click "Import"
   - Click "Deploy"

### Access Your App:
```
https://power-hour.vercel.app
```

## Option 4: Traditional Web Host (Bluehost, GoDaddy, etc.)

### Steps:

1. **Upload Files via FTP**
   - Get FTP credentials from your hosting provider
   - Use FileZilla or similar FTP client
   - Upload all files to `public_html` directory

2. **Access Your App**
   ```
   https://yourdomain.com/power-hour/
   ```

## Option 5: Amazon S3 (AWS)

### Steps:

1. **Create S3 Bucket**
   - Go to https://aws.amazon.com/s3/
   - Create bucket named "power-hour"
   - Enable public access

2. **Upload Files**
   - Upload all files to bucket
   - Set as static website hosting

3. **Access Your App**
   ```
   http://power-hour.s3-website-us-east-1.amazonaws.com/
   ```

## Option 6: Firebase Hosting (Google)

### Steps:

1. **Create Project**
   - Go to https://firebase.google.com
   - Click "Get started"
   - Create new project

2. **Using Firebase CLI**
   ```bash
   npm install -g firebase-tools
   firebase login
   firebase init hosting
   firebase deploy
   ```

3. **Access Your App**
   ```
   https://your-project.web.app/
   ```

## Option 7: Local Server (Development)

### Using Python 3:
```bash
cd power-hour
python -m http.server 8000
```
Open: `http://localhost:8000`

### Using Node.js:
```bash
npm install -g http-server
http-server
```
Open: `http://localhost:8080`

### Using PHP:
```bash
cd power-hour
php -S localhost:8000
```
Open: `http://localhost:8000`

## Custom Domain Setup

After deploying to any platform, you can add a custom domain:

1. **Buy a domain** (GoDaddy, Namecheap, Google Domains, etc.)
2. **Update DNS settings** pointing to your hosting platform
3. **Wait for DNS propagation** (can take 24-48 hours)
4. **Access via custom domain**: `https://mypowerhourap.com`

## HTTPS/SSL Setup

Most modern hosting (Netlify, Vercel, GitHub Pages) provides **free HTTPS**.

For others:
- Use **Let's Encrypt** (free SSL)
- Your hosting provider likely includes it
- Enable in hosting control panel

## Performance Optimization

### Already Included:
- ✅ No minification needed (files are already lean)
- ✅ Uses system fonts (no font downloads)
- ✅ CSS is already optimized
- ✅ Minimal JavaScript (no frameworks)

### Optional Improvements:
```bash
# Minify files (if desired)
npm install -g uglify-js csso-cli

# Build optimized version
uglifyjs js/main.js -c -m -o js/main.min.js
uglifyjs js/timer.js -c -m -o js/timer.min.js
uglifyjs js/youtube-api.js -c -m -o js/youtube-api.min.js

# Then update index.html to use .min.js versions
```

## Monitoring & Analytics

### Add Google Analytics (Optional):
```html
<!-- Add this before </head> in index.html -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

Replace `GA_MEASUREMENT_ID` with your Google Analytics ID.

## Troubleshooting Deployment

### Issue: "CORS Error" on deployed site
**Solution:**
- All files should be uploaded together
- Ensure index.html can access js/ and css/ folders
- Check file paths are relative, not absolute

### Issue: "Videos not loading"
**Solution:**
- YouTube API still works on deployed sites
- Check browser console for CORS errors
- Ensure site is accessible from the internet

### Issue: "Notification sound not playing"
**Solution:**
- Ensure `assets/sounds/power-minute.mp3` is deployed
- Or rely on Web Audio API fallback (no file needed)
- Check browser audio permissions

### Issue: "Service unavailable" or "404"
**Solution:**
- Verify all files were uploaded
- Check file/folder case sensitivity (Linux servers are case-sensitive)
- Ensure directory structure matches local setup

## Best Practices

1. **Keep it simple** - No build process needed
2. **Use HTTPS** - All modern platforms provide it free
3. **Version control** - Use Git + GitHub
4. **Monitor performance** - Use browser DevTools
5. **Test before deploying** - Local testing first
6. **Backup regularly** - Keep local copy

## Common Deployment Checklist

- [ ] All files uploaded (index.html, css/, js/, assets/)
- [ ] File paths are relative (not absolute)
- [ ] HTTPS enabled
- [ ] Domain points to correct server
- [ ] index.html is accessible
- [ ] Can load a playlist
- [ ] Videos play correctly
- [ ] Timer counts down
- [ ] Notification appears at 60 seconds
- [ ] Controls work (play, pause, skip, etc.)

## Sharing Your Link

Once deployed, share the URL with others:

```
Share this link:
https://power-hour.example.com/

Add a playlist directly using URL parameters:
https://power-hour.example.com/?playlist=YOUTUBE_PLAYLIST_URL
```

## Cost Comparison

| Platform | Cost | Setup Time | Difficulty |
|----------|------|-----------|-----------|
| GitHub Pages | Free | 5 mins | Easy |
| Netlify | Free | 5 mins | Easy |
| Vercel | Free | 5 mins | Easy |
| Firebase | Free | 10 mins | Medium |
| Bluehost | $2.95/mo | 15 mins | Medium |
| Namecheap | $2.88/mo | 15 mins | Medium |
| AWS S3 | Pay-as-you-go | 20 mins | Hard |

**Recommendation for beginners:** Use **Netlify** or **Vercel** - fastest and easiest free option!

---

**Need help? Check the README.md or QUICK_START.md!**
