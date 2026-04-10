# 🔥 Power Hour - YouTube Playlist Player

A responsive web app that recreates the "power hour" experience using YouTube playlists. Each video plays for exactly 60 seconds before automatically transitioning to the next one.

## Features

✨ **Core Functionality:**
- Load any public YouTube playlist via URL
- Automatic 60-second playback per video
- "Power Minute" notification at the end of each minute (audio + visual)
- Countdown timer with progress ring
- Playlist progress indicator
- Responsive, mobile-friendly design

🎮 **Controls:**
- Play / Pause
- Skip to next video
- Restart playlist
- Shuffle mode
- Real-time playlist view with video status

## Project Structure

```
power-hour/
├── index.html              # Main HTML file with layout
├── css/
│   └── styles.css         # Responsive styling with dark mode support
├── js/
│   ├── main.js            # Main application logic
│   ├── timer.js           # Countdown timer management
│   ├── youtube-api.js     # YouTube API integration
│── assets/
│   └── sounds/
│       └── power-minute.mp3  # Power minute notification sound
├── README.md              # This file
```

## Setup Instructions

### 1. Basic Setup

1. Clone or download this project to your computer
2. Open `index.html` in a modern web browser (Chrome, Firefox, Safari, Edge)
3. No server or dependencies required - runs entirely in the browser!

### 2. Power Minute Alert Sound

The app looks for an audio file at `assets/sounds/power-minute.mp3` for the end-of-minute notification.

**Option A: Download a ready-made sound**
1. Download a short beep/chime sound from:
   - [Freesound.org](https://freesound.org) - Search for "beep" or "chime"
   - [Zapsplat](https://www.zapsplat.com) - Search for notification sounds
   - [Pixabay](https://pixabay.com/sound-effects) - Free sound effects
2. Save it as `assets/sounds/power-minute.mp3`
3. Make sure it's less than 2 seconds long

**Option B: Create your own sound**
1. Use Audacity (free):
   - Create a simple tone: Generate > Tone > frequency 800Hz, duration 0.5s
   - Export as MP3 to `assets/sounds/power-minute.mp3`

**Option C: Use the Web Audio API fallback** (no file needed)
- The app has a fallback that generates a beep using the Web Audio API
- If the MP3 file is missing, the app will still play a notification sound

### 3. Using the App

1. **Load a Playlist:**
   - Go to YouTube and find a playlist you like
   - Copy the playlist URL (example: `https://www.youtube.com/playlist?list=PL...`)
   - Paste it into the app and click "Load Playlist"
   - The app will load all videos and display them in a table

2. **Play:**
   - Click the "Play" button to start
   - Each video plays for exactly 60 seconds
   - A countdown timer shows remaining time
   - At 60 seconds, you'll see the "⚡ POWER MINUTE! ⚡" notification with a chime

3. **Controls:**
   - **Play/Pause:** Control playback
   - **Skip:** Jump to the next video immediately
   - **Restart:** Start the playlist from the beginning
   - **Shuffle:** Randomize the order of remaining videos

4. **Progress:**
   - The progress bar shows how far you are through the playlist
   - The table shows up to 10 upcoming videos
   - Current video is highlighted in orange

## How It Works

### 1. Playlist Loading
- Extracts playlist ID from the YouTube URL
- Fetches video metadata from YouTube's public endpoint
- Handles various YouTube URL formats

### 2. 60-Second Timing
- Uses JavaScript timers for precise 60-second intervals
- Updates countdown display in real-time
- Progress ring shows visual feedback

### 3. Power Minute Notification
- Triggers at the end of each 60-second interval
- Plays audio notification (with fallback Web Audio if file missing)
- Shows full-screen notification overlay for 2 seconds
- Automatically advances to next video

### 4. Video Playback
- Uses YouTube IFrame Player API
- Automatically handles video transitions
- Skips unavailable videos without breaking the flow
- Adaptive to network conditions

## Technical Stack

- **HTML5** - Semantic markup with accessibility features
- **CSS3** - Grid/Flexbox, animations, dark mode support
- **Vanilla JavaScript** - No dependencies or frameworks needed
- **YouTube IFrame API** - Secure video playback
- **Web Audio API** - Fallback notification sound

## Browser Compatibility

| Browser | Support | Notes |
|---------|---------|-------|
| Chrome/Chromium | ✅ Full | Recommended |
| Firefox | ✅ Full | Works great |
| Safari | ✅ Full | iOS Safari supported |
| Edge | ✅ Full | Chromium-based version |

## Mobile Responsiveness

The app is fully responsive and works on:
- 📱 Phones (portrait and landscape)
- 📱 Tablets
- 💻 Desktop
- 📺 Large screens

## Tips for Best Experience

1. **Playlist URL:** Use a public playlist. Private playlists won't work.
2. **Video Format:** Works with standard YouTube videos. Some embedded videos may not be playable.
3. **Network:** Ensure stable internet connection - videos buffer from YouTube's servers
4. **Audio:** Use headphones or speakers to hear the power minute notification
5. **Full Screen:** Click the YouTube player's fullscreen button for immersive experience
6. **Mobile:** Keep your device awake while using the app (disable auto-sleep if possible)

## Customization

### Change Timer Duration
Edit `js/timer.js` line 9:
```javascript
this.duration = options.duration || 60; // Change 60 to another value
```

### Change Notification Duration
Edit `js/timer.js` around line 169:
```javascript
setTimeout(() => {
    // Adjust 2000 (milliseconds) to show notification longer/shorter
    this.notificationElement.classList.remove('show');
}, 2000);
```

### Customize Colors
Edit `css/styles.css` in the `:root` section to change the color scheme:
```css
:root {
    --primary-color: #ff6b35;      /* Orange accent color */
    --secondary-color: #004e89;    /* Blue for text/headers */
    --warning-color: #f39c12;      /* Yellow for warnings */
    /* ... etc ... */
}
```

## Keyboard Shortcuts

- **Enter** in playlist URL field - Load playlist
- **Space** (when player focused) - Play/Pause (if YouTube player supports it)

## Common Issues

### "No videos found in the playlist"
- **Solution:** Check that the playlist is public (not private)
- Some creator-made playlists may have restrictions

### "CORS Error" or "Cannot load playlist"
- **Solution:** This is a browser security restriction. Try:
  1. Using a different browser
  2. Using a different playlist
  3. Checking if playlist is public

### Audio notification not playing
- **Solution:** 
  1. Check browser permissions (audio allowed)
  2. Ensure volume is not muted
  3. The app will use Web Audio API fallback if file is missing

### Videos playing out of order or skipping
- **Solution:** This is normal. The app automatically skips unavailable/private videos
- The 60-second timer continues counting even if video is unavailable

## Features in Detail

### Countdown Timer
- Displays remaining seconds for current video
- Visual progress ring that fills as time passes
- Color changes: Orange (0-20s) → Yellow (20-10s) → Red (last 10s)

### Progress Tracking
- Overall playlist progress bar
- Shows "X of Y" videos
- Updates as you advance through playlist

### Video Information
- Displays current video title
- Shows in upcomingvideos table
- Marks completed/playing/upcoming status

### Shuffle Mode
- Randomizes remaining videos while keeping current video playing
- Can be toggled on/off at any time
- Great for variety in workouts!

## Future Enhancement Ideas

- 🎵 Create a built-in sound generation tool
- 💾 Save favorite playlists locally
- 📊 Track workout/study session statistics
- 🎨 Customizable timer duration per video
- 🔔 Different notification sounds
- 📱 PWA support for offline caching
- 🌐 Multi-language support
- 🎯 Custom workout difficulty levels

## Troubleshooting

**App won't load:**
- Check that you're opening `index.html` in a browser
- Ensure JavaScript is enabled
- Try a different browser if issues persist

**YouTube player shows black screen:**
- Wait for the video to load
- Check internet connection
- Try refreshing the page

**Timer not counting down:**
- Make sure you clicked "Play"
- Check browser console for errors (F12)
- Try a different playlist

**No sound notification:**
- Check volume level and ensure not muted
- Verify `assets/sounds/power-minute.mp3` exists (or app will use fallback)
- Check browser audio permissions

## Browser Console Logs

The app logs useful information to browser console (F12):
```
Initializing Power Hour app...
YouTube IFrame API is ready
YouTube player initialized
Loading playlist from: <URL>
Skipped to next video: <title>
```

Use these logs to debug issues.

## Performance Notes

- **Light on Resources:** Runs smoothly even on older devices
- **No Dependencies:** No need to install npm packages
- **Fast Load:** Loads instantly - no build process
- **Efficient Updates:** Updates only when necessary
- **Battery Efficient:** Minimal CPU usage compared to video streaming

## Privacy & Security

- **No Data Collection:** The app doesn't store or send your data anywhere
- **Client-Side Only:** Everything runs on your device
- **Public API Only:** Only uses public YouTube data
- **No Cookies:** Doesn't create cookies or local storage tracking

## License

This project is open source and free to use, modify, and distribute.

## Credits

- YouTube IFrame Player API
- Font: System fonts (native to your OS)
- Icons: Unicode/Emoji
- Inspired by the Power Hour concept

---

**Enjoy your power hour! 🔥💪**

For questions or issues, check the browser console (F12) for error messages.
