# Technical Architecture

This document explains how Power Hour is built and how components interact.

## Architecture Overview

```
┌─────────────────────────────────────────────┐
│         Power Hour App                       │
│                                              │
│  ┌────────────────────────────────────────┐  │
│  │  UI Layer (index.html + styles.css)    │  │
│  │  - Input controls                      │  │
│  │  - Video player container              │  │
│  │  - Timer display                       │  │
│  │  - Progress indicators                 │  │
│  └────────────────────────────────────────┘  │
│           ↓         ↓         ↓              │
│  ┌────────────────────────────────────────┐  │
│  │  Controller (main.js)                  │  │
│  │  - User input handling                 │  │
│  │  - State management                    │  │
│  │  - Event coordination                  │  │
│  └────────────────────────────────────────┘  │
│      ↙     ↓      ↓     ↙     ↓              │
│  ┌──────┐ ┌───────────┐ ┌──────────────┐    │
│  │Timer │ │YouTubeAPI │ │   DOM        │    │
│  │      │ │           │ │ Updates      │    │
│  └──────┘ └───────────┘ └──────────────┘    │
│      ↓          ↓            ↓               │
│  ┌─────────────────────────────────────────┐ │
│  │  External Services                      │ │
│  │  - YouTube IFrame API                   │ │
│  │  - Web Audio API (notifications)        │ │
│  └─────────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

## Module Breakdown

### 1. **timer.js** - Countdown Timer Module

**Purpose:** Manages 60-second countdown and power minute notifications

**Main Classes:**

#### `Timer`
- Core timer functionality
- Manages the countdown logic
- Methods:
  - `start()` - Begin countdown
  - `pause()` - Pause countdown
  - `resume()` - Continue countdown
  - `reset()` - Reset to full duration
  - `complete()` - Mark as done

**State:**
```javascript
{
  duration: 60,           // Total seconds
  remainingTime: 60,      // Current countdown
  isRunning: false,       // Is timer active
}
```

#### `ProgressRing`
- Visual circular timer (SVG)
- Shows progress as ring fills
- Methods:
  - `setProgress(percent)` - Update fill amount
  - `setColor(color)` - Change ring color
  - `reset()` - Clear progress

**Visual States:**
- 0-20 seconds: Primary Color (Orange)
- 20-10 seconds: Warning Color (Yellow)
- 10-0 seconds: Danger Color (Red)

#### `CountdownManager`
- Combines Timer + ProgressRing + Audio/Visual Notifications
- Handles "Power Minute" experience
- Methods:
  - `start()` / `pause()` / `resume()` - Control countdown
  - `showPowerMinuteNotification()` - Trigger alert
  - `playWebAudioNotification()` - Fallback sound generation

**Event Flow:**
```
User clicks Play
    ↓
Timer starts
    ↓
Every 1 second: onTick() → Update display
    ↓
At 0 seconds: onComplete() → Play notification → Advance video
```

### 2. **youtube-api.js** - YouTube Integration Module

**Purpose:** Handle YouTube playlist loading and video playback

**Main Class:**

#### `YouTubePlaylistLoader`

**Key Methods:**

```javascript
// Initialization
initPlayer(containerId, options)  // Create YouTube player

// Playlist Management
extractPlaylistId(url)            // Parse playlist from URL
fetchPlaylist(playlistUrl)        // Load videos from playlist
fetchPlaylistVideos(playlistId)   // Scrape video data
shuffle()                         // Randomize remaining videos
restart()                         // Go to first video

// Playback Control
playVideo(videoId)                // Load and play specific video
play() / pause()                  // Control playback
nextVideo() / previousVideo()     // Navigate playlist
getCurrentVideo()                 // Get current video info
getProgress()                     // Get percentage through playlist
```

**Data Structure:**

```javascript
{
  playlistId: "PL...",
  videos: [
    {
      id: "dQw4w9WgXcQ",           // YouTube video ID
      title: "Never Gonna Give You Up",
      duration: 60,                // Always 60 for app
      status: "upcoming"           // upcoming | playing | completed
    },
    // ... more videos
  ],
  currentIndex: 0,                 // Which video playing
  player: YT.Player               // YouTube IFrame player
}
```

**URL Format Support:**
- `https://youtube.com/playlist?list=PL...`
- `https://youtu.be/VIDEO?list=PL...`
- `https://youtube.com/watch?v=VIDEO&list=PL...`
- Direct playlist ID: `PL...`

**Error Handling:**
- Invalid URL → Error message
- Private playlist → "No videos found"
- Unavailable video → Skip automatically
- Network error → Retry up to 3 times

### 3. **main.js** - Application Controller

**Purpose:** Orchestrate all modules and manage app state

**Main Class:**

#### `PowerHourApp`

**Initialization Sequence:**
```
DOMContentLoaded
    ↓
new PowerHourApp()
    ↓
setupEventListeners()
    ↓
waitForYouTubeAPI()
    ↓
initPlayer()
    ↓
new CountdownManager()
    ↓
loadPlaylistFromURL()  [if URL param exists]
```

**State Management:**
```javascript
{
  isPlaying: false,      // Currently playing
  isLoaded: false,       // Playlist loaded
  isShuffled: false,     // Shuffle enabled
  currentMinute: 0       // For future tracking
}
```

**Event Handling:**

| Event | Handler | Action |
|-------|---------|--------|
| Load Playlist Click | handleLoadPlaylist() | Fetch + Display videos |
| Play Click | loader.play() + countdown.start() | Begin playback |
| Pause Click | loader.pause() + countdown.pause() | Stop playback |
| Skip Click | goToNextVideo() | Advance video |
| Restart Click | loader.restart() | Go to first video |
| Shuffle Click | toggleShuffle() | Randomize remaining |
| Countdown Complete | onCountdownComplete() | Auto-advance video |

**YouTube Player Events:**

```javascript
onPlayerReady()         // Player initialized
onPlayerStateChange()   // Play/Pause/Buffering/Ended
onPlayerError()         // Video unavailable, skip
```

## Data Flow

### Scenario 1: Loading a Playlist

```
User enters URL and clicks "Load Playlist"
    ↓
handleLoadPlaylist()
    ↓
YouTubePlaylistLoader.fetchPlaylist(url)
    ↓
extractPlaylistId(url)
    ↓
fetchPlaylistVideos(playlistId)
    ↓
Scrape YouTube page for video IDs/titles
    ↓
Store in this.videos array
    ↓
updateVideoInfo()  [Update title display]
    ↓
updatePlaylistTable()  [Show upcoming videos]
    ↓
playVideo(firstVideoId)  [Start first video]
```

### Scenario 2: 60-Second Playback

```
User clicks "Play"
    ↓
loader.play()  [Start YouTube video]
    ↓
countdown.start()  [Begin 60-second timer]
    ↓
Every 1 second:
    timer.remainingTime--
    onTick() → Update timer display
    
At 60 seconds (remaining = 0):
    showPowerMinuteNotification()  [Display + Audio]
    onCountdownComplete()
    goToNextVideo()
    Reset countdown
    Repeat...
```

### Scenario 3: Shuffle Functionality

```
User clicks "Shuffle"
    ↓
toggleShuffle()
    ↓
loader.shuffle()
    ↓
Keep current video at position 0
    ↓
Fisher-Yates shuffle remaining videos
    ↓
Reconstruct playlist array
    ↓
updatePlaylistTable()  [Show new order]
```

## DOM Structure

```
index.html
├── Container
│   ├── Header
│   │   ├── Title (h1)
│   │   └── Subtitle (p)
│   ├── Input Section
│   │   ├── URL Input
│   │   ├── Load Button
│   │   └── Messages (error/success)
│   ├── Player Section (hidden initially)
│   │   ├── YouTube Player Container
│   │   │   └── <div id="youtubePlayer"/>
│   │   ├── Power Minute Notification
│   │   ├── Player Info
│   │   │   ├── Video Title
│   │   │   ├── Progress (X of Y)
│   │   │   ├── Timer Display
│   │   │   │   └── SVG Progress Ring
│   │   │   ├── Control Buttons (Container)
│   │   │   │   ├── Play
│   │   │   │   ├── Pause
│   │   │   │   ├── Skip
│   │   │   │   ├── Restart
│   │   │   │   └── Shuffle
│   │   │   ├── Progress Bar
│   │   │   └── Playlist Table
│   └── Initial State (welcome card)
```

## CSS Architecture

### CSS Variables (Design System)
```css
--primary-color: #ff6b35       /* Orange - accent */
--secondary-color: #004e89     /* Blue - headers */
--success-color: #2ecc71       /* Green - success */
--danger-color: #e74c3c        /* Red - urgent */
--warning-color: #f39c12       /* Yellow - warning */
```

### Layout Strategy
- **Mobile First:** Start with mobile, enhance for desktop
- **Flexbox:** For control buttons and layouts
- **Grid:** For responsive spacing
- **Aspect Ratio:** YouTube player maintains 16:9

### Responsive Breakpoints
```css
Max width tablets: 768px
Max width phones: 480px
```

## API Integration

### YouTube IFrame Player API

**Initialization:**
```javascript
new YT.Player('youtubePlayer', {
  videoId: '',
  events: {
    onReady: callback,
    onStateChange: callback,
    onError: callback
  }
})
```

**Methods Used:**
```javascript
player.loadVideoById(videoId)   // Load video
player.playVideo()              // Start playback
player.pauseVideo()             // Pause
player.getPlayerState()         // Get current state
player.getCurrentTime()         // Time in seconds
```

**Player States:**
```
-1 = Unstarted
0 = Ended
1 = Playing
2 = Paused
3 = Buffering
5 = Video queued
```

### Web Audio API (Fallback Notification)

**Used When:** MP3 file unavailable

**Implementation:**
```javascript
const ctx = new AudioContext()
const osc = ctx.createOscillator()  // Sound generator
const amp = ctx.createGain()        // Volume control

osc.frequency.value = 1000          // Hz
osc.type = 'sine'                   // Wave shape

amp.gain.setValueAtTime(0.3, time)
osc.connect(amp)
amp.connect(ctx.destination)
osc.start(time)
osc.stop(time + duration)
```

## Performance Considerations

### Optimizations Implemented
- ✅ No framework overhead
- ✅ Event delegation on buttons
- ✅ CSS transitions instead of JS animations (where possible)
- ✅ Debounced message display
- ✅ Efficient DOM queries (cached elements)
- ✅ Lazy-loaded resources

### Memory Management
- Countdown timer cleared on destroy
- Event listeners cleaned up
- No circular references
- Garbage collection friendly

### Network
- Minimal API calls (only to YouTube)
- Cached player instance
- Efficient DOM updates

## Error Handling

### Input Validation
```javascript
// Check URL format
if (!url) → Show error
if (invalid format) → Show error
```

### Network Errors
```javascript
fetchPlaylist() → Try 3 times
If all fail → Show user-friendly error
```

### YouTube Player Errors
```javascript
Error 100 → Video not found → Skip
Error 101 → Video not embedable → Skip
Other errors → Log to console
```

### Audio Errors
```javascript
MP3 play fails → Try Web Audio API
Web Audio API unavailable → Continue (just no sound)
```

## Extension Points

### Adding Custom Features

**1. Custom Timer Duration:**
Edit `timer.js` line 9:
```javascript
this.duration = options.duration || 60  // Change 60
```

**2. Custom Notification Sound:**
Replace `assets/sounds/power-minute.mp3` or enhance `playWebAudioNotification()`

**3. Custom Colors:**
Edit CSS `:root` variables

**4. Volume Control:**
Add slider:
```javascript
const gainNode = context.createGain()
gainNode.gain.value = volumeSlider.value
```

**5. Custom Playlist Filtering:**
Extend fetch function:
```javascript
// Filter by duration, language, etc.
```

## Testing Checklist

- [ ] Load playlist with 10+ videos
- [ ] Play button starts countdown
- [ ] 60 seconds triggers notification
- [ ] Pause stops timer
- [ ] Skip goes to next video
- [ ] Restart goes to first video
- [ ] Shuffle randomizes order
- [ ] Responsive on mobile
- [ ] Dark mode works
- [ ] No console errors

## Browser Compatibility

### Required APIs
- `fetch()` - Load playlists
- `Promise` - Async operations
- `ES6 Classes` - Object structure
- `Web Audio API` - Notification sound fallback
- `SVG` - Progress ring

### Minimum Requirements
- Chrome 45+
- Firefox 40+
- Safari 10+
- Edge 15+

### Tested On
- Chrome (latest)
- Firefox (latest)
- Safari (iOS 13+)
- Edge (latest)

## Debugging

### Enable Console Logs
Browser Developer Tools → Console (F12)

### Key Log Messages
```
"Initializing Power Hour app..."
"YouTube IFrame API is ready"
"YouTube player initialized"
"Loading playlist from: [URL]"
"Skipped to next video: [Title]"
```

### Common Issues
1. Player shows black screen
   - Check internet connection
   - Playlist may be private/removed

2. Videos not loading
   - Check playlist URL format
   - Verify playlist is public

3. Timer not counting
   - Check console for JS errors
   - Refresh page

---

**For usage questions, see README.md or QUICK_START.md**

**For deployment, see DEPLOYMENT.md**
