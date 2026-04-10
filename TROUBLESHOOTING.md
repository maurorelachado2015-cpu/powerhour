# Troubleshooting Guide

Having issues? This guide covers the most common problems and solutions.

## 🔴 App Won't Start / Page Blank

### Problem: I double-clicked index.html but nothing happens

**Solution:**
1. Right-click `index.html`
2. Select "Open with" → Choose your browser:
   - Chrome
   - Firefox
   - Safari
   - Edge
3. The app should load immediately

### Problem: Page loads but looks broken (no styling)

**Solution:**
1. Check that `css/` folder exists in same directory as `index.html`
2. Check that `js/` folder exists
3. Try refreshing the page (Ctrl+R or Cmd+R)
4. Clear browser cache:
   - F12 → Application tab → Clear cache
   - Or: Settings → Clear browsing data → Clear

### Problem: Everything looks OK but buttons don't work

**Solution:**
1. Open Browser Console (F12)
2. Look for red error messages
3. Check if JavaScript is enabled in browser settings
4. Try a different browser
5. Create a new issue with the error message

## 🔴 Playlist Won't Load

### Problem: "Invalid URL" error

**Solution:**
1. **Check URL format:**
   - Must contain `youtube.com/playlist` or `youtu.be`
   - Example: `https://www.youtube.com/playlist?list=PLxxx`
   - NOT: `https://www.youtube.com/watch?v=xxx`

2. **Copy URL correctly:**
   - Click address bar in YouTube
   - Make sure entire URL is selected
   - Ctrl+C to copy
   - Paste into app

3. **Common mistakes:**
   - Using short URL without playlist ID
   - Copying just the `list=` part
   - Using video URL instead of playlist URL

### Problem: "No videos found in playlist"

**Solution 1 - Playlist is private:**
- Private playlists can't be accessed
- Ask the playlist creator to make it public
- Or create your own public playlist

**Solution 2 - Playlist doesn't exist:**
- Check that link is correct
- Try copying fresh from YouTube
- Make sure playlist wasn't deleted

**Solution 3 - Network issue:**
- Refresh page
- Check internet connection
- Try different playlist
- Clear browser cache and retry

### Problem: Takes very long time to load (more than 1 minute)

**Solution:**
1. **Large playlists take longer** (normal)
   - 50 videos: ~5 seconds
   - 100 videos: ~10 seconds
   - 500 videos: ~30+ seconds

2. **Slow internet:**
   - Check internet speed
   - Move closer to router
   - Restart router
   - Close other apps using bandwidth

3. **Browser is slow:**
   - Close other tabs
   - Restart browser
   - Try different browser
   - Clear cache

### Problem: CORS Error or "Cannot reach playlist"

**Solution 1 - Browser security feature:**
- Open the browser's developer console (F12)
- If you see "CORS error", it's a security restriction
- Try these browsers in order:
  1. Chrome
  2. Firefox
  3. Safari
  4. Edge

**Solution 2 - Use a local server:**
```bash
# If you have Python installed:
cd path/to/power\ hour
python -m http.server 8000
# Then open: http://localhost:8000
```

**Solution 3 - Different playlist:**
- Try a different, simpler playlist first
- See if it's an issue with specific playlist

## 🔴 Videos Won't Play / Player Issues

### Problem: YouTube player shows black screen

**Solution 1 - Player still loading:**
- Wait 2-3 seconds
- Players take time to load from YouTube
- Check if video is buffering (you'll see a spinner)

**Solution 2 - Video is unavailable:**
- This is normal for some videos
- App automatically skips to next video
- Check console (F12) for which video failed

**Solution 3 - Network issue:**
- Check internet connection
- Videos buffer from YouTube's servers
- YouTube might be slow or region-blocked
- Try a different YouTube video link

### Problem: Videos play but in wrong order

**Solution 1 - Some videos were skipped:**
- This is normal! Deleted/private videos are skipped
- The app continues with next available video
- Check console (F12) for error details

**Solution 2 - Shuffle is enabled:**
- Check if Shuffle button is highlighted (orange)
- Click Shuffle to disable it
- Shuffle only randomizes remaining videos (not played ones)

### Problem: Same video keeps playing

**Solution:**
1. Check that it's not looping
2. Refresh the page
3. Try a different playlist
4. Check console for errors

### Problem: Video sound is muted

**Solution:**
1. Check YouTube player's volume slider (bottom right)
2. Check your system volume
3. Check browser volume (some browsers have per-tab volume)
4. Unmute selected video (click speaker icon if visible)

## 🔴 Timer and Countdown Issues

### Problem: Timer doesn't count down (stays at 60)

**Solution 1 - Need to click Play:**
- The timer only starts when you click the Play button
- Click the ▶ Play button to start countdown

**Solution 2 - Timer is paused:**
- Check if Pause button is highlighted
- Click Play button to resume

**Solution 3 - Browser issue:**
- Try different browser
- Refresh page and try again
- Clear browser cache

### Problem: Countdown is wrong (not exactly 60 seconds)

**Solution 1 - Small variations are normal:**
- Timers can be off by 1-2 seconds due to browser performance
- This is expected behavior
- Videos will still transition automatically

**Solution 2 - Very far off (more than 5 seconds):**
- Browser tabs not in focus might slow timer
- Switch to Power Hour tab
- Close other demanding apps
- Refresh and try again

### Problem: No "Power Minute" notification at 60 seconds

**Solution 1 - Sound is muted:**
- Check system volume
- Check browser volume
- Check website volume (cog icon)
- Unmute if necessary

**Solution 2 - Audio permission denied:**
- Browser might need permission to play audio
- Check browser settings for audio permissions
- Allow "Power Hour" to play audio

**Solution 3 - Audio file missing:**
- This is OK! App has Web Audio API fallback
- It will generate a notification sound
- No MP3 file needed

**Solution 4 - Notification should still appear:**
- Even without sound, you see "⚡ POWER MINUTE! ⚡"
- Visual notification appears on screen
- Video automatically advances

### Problem: Timer keeps resetting

**Solution:**
1. Don't click Pause/Play repeatedly
2. Let countdown finish naturally
3. Refresh page if it's stuck
4. Try a different browser

## 🔴 Controls Not Working

### Problem: Buttons don't respond

**Solution 1 - Page not fully loaded:**
- Wait a few seconds for page to fully load
- YouTube player needs time to initialize
- Try clicking again after YouTube player loads

**Solution 2 - Buttons disabled:**
- Some buttons are disabled until playlist loads
- Load a playlist first
- Then all buttons will be enabled

**Solution 3 - Browser issue:**
- Refresh page (Ctrl+R)
- Clear cache (F12 → Application → Clear)
- Try different browser

### Problem: Skip button doesn't work

**Solution:**
1. Make sure playlist is loaded first
2. Click Play to start playback
3. Then Skip button will work
4. Refresh if still not working

### Problem: Shuffle doesn't randomize properly

**Solution 1 - Only remaining videos shuffle:**
- Videos you've already played don't shuffle
- Current video stays in place
- Only upcoming videos randomize
- This is by design!

**Solution 2 - Shuffle disabled:**
- Check if Shuffle button is highlighted
- Click it to enable (should turn orange)
- Button should show active state when enabled

## 🔴 Mobile / Tablet Issues

### Problem: App doesn't work on mobile

**Solution:**
1. Make sure you're using a modern browser:
   - Safari (iPhone)
   - Chrome (Android)
   - Firefox (any)
2. Refresh the page
3. Make sure you're in portrait or landscape mode
4. Try landscape mode if portrait doesn't work

### Problem: Controls too small to click on phone

**Solution:**
1. This shouldn't happen - buttons are touch-friendly
2. Try pinching to zoom out
3. Try rotating to landscape mode
4. Update your browser to latest version

### Problem: Videos don't play on mobile

**Solution 1 - YouTube app may be interfering:**
- Open in Safari or Chrome, not YouTube app
- Make sure browser's JavaScript is enabled

**Solution 2 - Mobile data is slow:**
- Use WiFi instead of mobile data
- Mobile data might not have enough bandwidth

**Solution 3 - Screen lock:**
- App requires screen to stay on
- Use screen wake app or disable auto-lock in settings

## 🔴 Audio Notification Issues

### Problem: No notification sound

**Common causes (in order of likelihood):**
1. Browser volume or system volume is muted
2. Website/app audio disabled in browser settings
3. MP3 file not found (but Web Audio API should generate sound)
4. Browser doesn't support Web Audio API (very old browser)

**Solution:**
1. Check system volume 🔊
2. Unmute website (usually icon in browser bar)
3. Refresh page
4. Try different browser
5. Check browser console (F12) for errors

### Problem: Notification sound is weird/distorted

**Solution:**
1. This might be the Web Audio API fallback
2. Add `assets/sounds/power-minute.mp3` for better sound
3. Download notification sound from:
   - Freesound.org
   - Zapsplat.com
   - Pixabay.com
4. Name it `power-minute.mp3`
5. Place in `assets/sounds/` folder
6. Refresh page

## 🔴 Performance Issues

### Problem: App is slow / laggy

**Solution 1 - Close other apps:**
- Close browser tabs
- Close other applications
- Free up RAM
- Close streaming services

**Solution 2 - Clear cache:**
1. F12 → Application tab
2. Click "Clear site data"
3. Refresh page

**Solution 3 - Use Chrome:**
- Chrome typically performs best
- Firefox is second best
- Safari and Edge also work well

### Problem: Video stuttering / buffering frequently

**Solution 1 - Internet connection:**
- Check internet speed (speedtest.net)
- Need at least 2.5 Mbps for 720p YouTube
- Move closer to router
- Restart router

**Solution 2 - Too many videos:**
- Large playlists with 100+ videos may slow things down
- Try with smaller playlist (10-20 videos)
- Browser caches playlist data

**Solution 3 - YouTube servers slow:**
- YouTube may be experiencing issues
- Try a different playlist
- Try at different time of day

## 🔴 Browser-Specific Issues

### Chrome Issues

**YouTube player won't initialize:**
- Clear cache: Settings → Clear browsing data
- Disable extensions: Settings → Extensions → Disable all
- Restart Chrome

### Firefox Issues

**Slow loading:**
- Firefox may be slower than Chrome
- Try Chrome if it's too slow
- or wait longer for videos to buffer

**Audio issues:**
- Make sure audio permissions are allowed
- Check in Firefox: Preferences → Privacy → Permissions

### Safari Issues

**Videos won't play:**
- Update Safari to latest version
- Make sure JavaScript is enabled
- Try Chrome or Firefox if issues persist

### Edge Issues

**Similar to Chrome (since both use Chromium):**
- Clear cache and restart
- Disable extensions
- Update Edge

## 🔴 Playlist Issues

### Problem: Playlist loads but videos keep disappearing

**Possible causes:**
1. Videos removed by uploader
2. Videos made private
3. Videos region-restricted
4. Copyrighted content blocked

**Solution:**
- This is normal for some playlists
- Create a playlist with videos you own
- Try different public playlist
- Not a bug - YouTube security

### Problem: Can't see all videos in the list

**Solution:**
1. Scroll down in the playlist table
2. Table shows only first 10 videos plus "... and X more"
3. Don't worry - all videos will play
4. Table is just for preview

### Problem: Video titles are cut off / truncated

**Solution 1 - Desktop:**
- Increase browser window width
- Text will expand with window
- Scroll in table if needed

**Solution 2 - Mobile:**
- Device showing in landscape orientation is better
- Text might be truncated for space
- This is normal on small screens

## 🔴 Deployment Issues

### Problem: App works locally but not on my website

**Solution 1 - File paths:**
- Check that all files are uploaded
- Check folder structure matches local
- Use relative paths (not absolute)

**Solution 2 - CORS errors:**
- Most hosting handles this automatically
- Contact hosting provider if persistent
- Try Netlify or Vercel (easier setup)

**Solution 3 - YouTube API:**
- Make sure you're connected to internet
- YouTube needs to be accessible
- Won't work on blocked/restricted networks

## 🔴 Data / Privacy Issues

### Problem: Is my data being tracked?

**Answer: No!**
- App has zero tracking
- No cookies used (except browser default)
- No data sent to servers
- Everything runs locally on your device

## 📊 Debug Information

### Open Browser Console (F12):
```
F12 or Ctrl+Shift+I (Windows/Linux)
Cmd+Option+I (Mac)
```

### Look for helpful logs:
```
"Initializing Power Hour app..."
"YouTube IFrame API is ready"
"YouTube player initialized"
"Loading playlist from: [URL]"
"Skipped to next video: [Title]"
```

### Common error patterns:
```
"Cannot load playlist" → Check URL or playlist is private
"Video not found" → Video removed or made private
"CORS error" → Try different browser or local server
"Failed to initialize player" → Check internet connection
```

## 📝 New Issue Checklist

Before reporting an issue, try:
- [ ] Refresh the page
- [ ] Clear browser cache
- [ ] Try different browser
- [ ] Try different playlist
- [ ] Check internet connection
- [ ] Check browser console (F12) for errors
- [ ] Restart browser
- [ ] Close other apps

## 🆘 When to Get Help

**Stuck? Get help:**
1. Check this guide first
2. Read [README.md](README.md)
3. Check [QUICK_START.md](QUICK_START.md)
4. Check [ARCHITECTURE.md](ARCHITECTURE.md) if technical
5. Open browser console (F12) for error details

**Then try:**
- Different browser
- Different playlist
- Restart computer
- Ask for help with error messages from console

---

**Still having issues?**

Most problems are solved by:
1. ✅ Refreshing the page
2. ✅ Clearing cache
3. ✅ Trying different browser
4. ✅ Checking internet connection
5. ✅ Trying different playlist

**Remember:** No installation needed, files are simple HTML/CSS/JS. If it's not working, it's usually something simple like browser cache!

**Good luck with your Power Hour! 🔥**
