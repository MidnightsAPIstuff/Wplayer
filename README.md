<div align="center">

```
██╗    ██╗██████╗ ██╗      █████╗ ██╗   ██╗███████╗██████╗
██║    ██║██╔══██╗██║     ██╔══██╗╚██╗ ██╔╝██╔════╝██╔══██╗
██║ █╗ ██║██████╔╝██║     ███████║ ╚████╔╝ █████╗  ██████╔╝
██║███╗██║██╔═══╝ ██║     ██╔══██║  ╚██╔╝  ██╔══╝  ██╔══██╗
╚███╔███╔╝██║     ███████╗██║  ██║   ██║   ███████╗██║  ██║
 ╚══╝╚══╝ ╚═╝     ╚══════╝╚═╝  ╚═╝   ╚═╝   ╚══════╝╚═╝  ╚═╝
```

# WPlayer — Working Player

**The video player that actually works.**  
Zero buffering. Zero lag. Zero freezes. Built for the real web.
-#  (not guarenteed all marketing / advertiseing for main readme)
[![Version](https://img.shields.io/badge/version-2.0.0-ff3b57?style=flat-square)](https://github.com/yourname/wplayer/releases)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Size](https://img.shields.io/badge/size-~18kb-brightgreen?style=flat-square)](wplayer.js)
[![No Dependencies](https://img.shields.io/badge/dependencies-none-orange?style=flat-square)](package.json)
[![MSE](https://img.shields.io/badge/MSE-native-purple?style=flat-square)](#)

</div>

---

## Why WPlayer?

Most video players let the browser handle buffering. That means stalls, freezes, and the dreaded spinning circle — especially on slower connections.

WPlayer takes **full control** via [MediaSource Extensions](https://developer.mozilla.org/en-US/docs/Web/API/MediaSource), fetching segments itself, measuring your bandwidth in real time, and switching quality levels *before* you ever run out of buffer. It keeps 20 seconds of video pre-loaded at all times and has an active stall recovery engine that escapes frozen playback within 2 seconds.

---

## Features

| System | What it does |
|---|---|
| ⚡ **Adaptive Bitrate (ABR) Engine** | Measures bandwidth with EMA and switches quality before buffering starts |
| 🔮 **Predictive Preloader** | Keeps a 20-second lookahead buffer filled at all times |
| 🛡️ **Stall Recovery Engine** | Detects frozen playback in 2s, jumps to next buffered range automatically |
| 🗜️ **LRU Segment Cache** | In-memory cache avoids re-downloading on backward seeks |
| 📡 **MSE Streaming Engine** | Byte-accurate SourceBuffer control — same tech as YouTube & Netflix |
| ♻️ **Buffer Memory Manager** | Evicts old segments to keep memory bounded during long sessions |
| 🔄 **Exponential Retry** | Network failures trigger backoff retries before surfacing an error |
| 📺 **HLS / MP4 Support** | Parses M3U8 master/media playlists, falls back to native for Safari/iOS |
| 💬 **VTT / SRT Subtitles** | Full caption parser with GPU-composited DOM overlay |
| 🎚️ **Audio Normalizer** | Web Audio API dynamics compressor for consistent volume |
| 📺 **Picture-in-Picture** | Native PiP API — float the video while you work |
| ⌨️ **Keyboard Shortcuts** | Full keyboard navigation (see [shortcuts](#keyboard-shortcuts)) |
| 📊 **Live Debug Stats** | Real-time bandwidth, buffer depth, quality, stalls, cache size overlay |
| 🎨 **Themeable UI** | Fully custom via CSS variables, dark/light built in |
| 📱 **Mobile / Touch** | Gesture controls, `playsinline`, responsive layout |

---

## Quick Start

### Drop-in Script Tag

```html
<!-- 1. Include WPlayer -->
<script src="wplayer.js"></script>

<!-- 2. Add a container -->
<div id="player"></div>

<!-- 3. Initialize -->
<script>
  const player = new WPlayer('#player', {
    src: 'https://example.com/stream.m3u8',
    type: 'hls',
  });
</script>
```

### NPM / Module

```js
import WPlayer from './wplayer.js';  // ESM-ready, no bundler required

const player = new WPlayer('#player', {
  src: 'https://example.com/stream.m3u8',
  type: 'hls',
});
```

---

## Full Options Reference

```js
const player = new WPlayer('#container', {

  // ── Source ──────────────────────────────────────────────
  src:    'https://example.com/stream.m3u8', // Required. HLS, MP4, or WebM URL
  type:   'auto',   // 'auto' | 'hls' | 'dash' | 'mp4' — auto-detects from URL

  // ── Playback ─────────────────────────────────────────────
  autoplay:     false,
  muted:        false,
  loop:         false,
  poster:       'https://example.com/thumb.jpg',
  preload:      'auto',     // 'auto' | 'metadata' | 'none'

  // ── Quality ──────────────────────────────────────────────
  quality:      'auto',     // 'auto' | '1080p' | '720p' | '480p' | '360p' | '240p'

  // ── Buffering ────────────────────────────────────────────
  bufferGoal:   20,         // Seconds to keep ahead of playhead (default: 20)
  maxBuffer:    60,         // Max buffer before GC eviction (default: 60)
  stallTimeout: 2000,       // ms before stall recovery fires (default: 2000)

  // ── Network ──────────────────────────────────────────────
  retryAttempts:    5,      // Segment fetch retries before error
  retryDelay:    1000,      // Base ms for exponential backoff

  // ── Cache ────────────────────────────────────────────────
  enableCache:      true,   // In-memory LRU segment cache
  segmentCacheSize: 50,     // Max segments to cache

  // ── UI ───────────────────────────────────────────────────
  theme: 'dark',            // 'dark' | 'light'
  playbackRates: [0.25, 0.5, 0.75, 1, 1.25, 1.5, 1.75, 2, 3, 4],

  // ── Captions ─────────────────────────────────────────────
  captions: [
    { src: 'subtitles.vtt', label: 'English', srclang: 'en' },
  ],

  // ── Audio ────────────────────────────────────────────────
  enableNormalization: false, // Web Audio API dynamics compressor

  // ── Analytics ────────────────────────────────────────────
  analytics: (event, data) => {
    console.log(event, data);
    myTracker.send(event, data);
  },

  // ── Callbacks ────────────────────────────────────────────
  onReady:         (player) => {},
  onPlay:          (player) => {},
  onPause:         (player) => {},
  onEnded:         (player) => {},
  onError:         (err, player) => {},
  onBuffering:     (player) => {},
  onQualityChange: (quality, player) => {},
  onTimeUpdate:    (currentTime, player) => {},

});
```

---

## JavaScript API

### Playback

```js
player.play()               // Start playback
player.pause()              // Pause
player.toggle()             // Play if paused, pause if playing
player.seek(seconds)        // Jump to exact timestamp
player.skip(seconds)        // Seek relative to current time (+/-)
player.retry()              // Retry after an error
```

### Volume

```js
player.setVolume(0.8)       // Set volume 0.0 → 1.0
player.getVolume()          // Returns current volume
player.toggleMute()         // Mute / unmute
```

### Quality

```js
player.setQuality('720p')   // '1080p' | '720p' | '480p' | '360p' | '240p' | 'auto'
player.getQuality()         // Returns current quality label
```

### Playback Rate

```js
player.setPlaybackRate(1.5) // 0.25× → 4× supported
player.getPlaybackRate()    // Returns current rate
```

### Captions

```js
player.toggleCaptions()                    // Show/hide captions
player.addCaption('subs.vtt', 'English')   // Load a new caption track
```

### Fullscreen & PiP

```js
player.toggleFullscreen()   // Enter/exit fullscreen
player.togglePip()          // Picture-in-Picture (if supported)
```

### Source Switching

```js
// Load a new video without creating a new player
player.load('https://example.com/other.m3u8', 'hls')
```

### Getters

```js
player.currentTime    // Current playback position (seconds)
player.duration       // Total duration (seconds)
player.paused         // Boolean
player.volume         // Current volume
player.playbackRate   // Current rate
player.buffered       // TimeRanges object
player.videoElement   // The raw <video> DOM element
```

### Cleanup

```js
player.destroy()            // Remove DOM, abort fetches, free memory
```

---

## Static Properties

```js
WPlayer.version         // '2.0.0'
WPlayer.isSupported     // true if browser supports HTML5 video
WPlayer.capabilities    // { mse, pip, idb, safari, ios }
```

---

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `Space` / `K` | Play / Pause |
| `←` / `→` | Seek ±10 seconds |
| `Shift + ←` / `Shift + →` | Seek ±30 seconds |
| `↑` / `↓` | Volume ±10% |
| `M` | Toggle mute |
| `F` | Toggle fullscreen |
| `P` | Toggle Picture-in-Picture |
| `C` | Toggle captions |
| `0`–`9` | Jump to 0%–90% of duration |
| `Home` | Jump to start |
| `End` | Jump to end |
| `,` / `.` | Decrease / increase playback rate by 0.25× |

---

## Analytics Events

Every event emitted to your `analytics` callback includes a `currentTime` and `src` field alongside event-specific data:

```js
new WPlayer('#p', {
  analytics: (event, data) => {
    switch (event) {
      case 'ready':         /* player loaded       */ break;
      case 'play':          /* playback started    */ break;
      case 'pause':         /* playback paused     */ break;
      case 'ended':         /* video finished      */ break;
      case 'seek':          /* data.time           */ break;
      case 'buffering':     /* stall started       */ break;
      case 'canplay':       /* stall ended         */ break;
      case 'stall':         /* data.count          */ break;
      case 'qualitychange': /* data.quality        */ break;
      case 'ratechange':    /* data.rate           */ break;
      case 'captionschange':/* data.enabled        */ break;
      case 'bandwidth':     /* data.bps            */ break;
      case 'error':         /* data.error          */ break;
      case 'destroy':       /* player torn down    */ break;
    }
  }
});
```

---

## Theming

WPlayer uses CSS custom properties. Override them on `.wp-player` or globally:

```css
.wp-player {
  --wp-accent:  #ff3b57;              /* Progress bar, active states  */
  --wp-bg:      rgba(10,10,15,0.92);  /* Controls background          */
  --wp-text:    #ffffff;              /* Controls text color          */
  --wp-radius:  4px;                  /* Player border radius         */
}
```

Built-in themes:

```js
new WPlayer('#p', { theme: 'dark' });   // Default — dark controls
new WPlayer('#p', { theme: 'light' });  // Light controls, blue accent
```

---

## How the Anti-Buffer Engine Works

```
                     ┌─────────────────────────────────────────┐
                     │           WPLAYER ENGINE                 │
                     │                                          │
  Network ──────────►│  BandwidthEstimator                      │
                     │  (EMA over last 10 segments)             │
                     │         │                                │
                     │         ▼                                │
                     │  ABR Quality Selector                    │
                     │  (picks level at 1.5× bandwidth margin)  │
                     │         │                                │
                     │         ▼                                │
                     │  HLS Parser ──► Segment URLs             │
                     │                     │                    │
                     │                     ▼                    │
                     │  LRU Cache  ◄──  fetchWithRetry          │
                     │  (hit?) ──────────────────────────►      │
                     │                     │                    │
                     │                     ▼                    │
                     │           SourceBuffer.appendBuffer()    │
                     │                     │                    │
                     │                     ▼                    │
  <video> ◄──────────│  Buffer GC (evict > maxBuffer behind)    │
                     │                                          │
                     │  StallDetector (500ms watchdog)          │
                     │  └─► recoverStall() if frozen 2s+        │
                     └─────────────────────────────────────────┘
```

**The result:** the player always has 20 seconds ready to play. Quality adjusts automatically. If anything freezes, recovery is instant and invisible to the viewer.

---

## Browser Support

| Browser | HLS (MSE) | MP4 | PiP | Notes |
|---|---|---|---|---|
| Chrome 80+ | ✅ | ✅ | ✅ | Full support |
| Firefox 75+ | ✅ | ✅ | ✅ | Full support |
| Edge 80+ | ✅ | ✅ | ✅ | Full support |
| Safari 14+ | ✅ native | ✅ | ✅ | Uses native HLS (no MSE needed) |
| iOS Safari | ✅ native | ✅ | ⚠️ | `playsinline` enabled automatically |
| Samsung Internet | ✅ | ✅ | ✅ | Full support |

---

## Performance Tips

**For the lowest possible latency and buffering:**

```js
const player = new WPlayer('#p', {
  src:          'stream.m3u8',
  type:         'hls',
  bufferGoal:   30,         // Increase on slower connections
  maxBuffer:    90,         // Allow more buffer for long-form content
  stallTimeout: 1500,       // Recover faster
  retryAttempts: 7,         // More retries on flaky networks
  quality:      'auto',     // Always use ABR — never hardcode quality
});
```

**For live streams**, reduce buffer goal so viewers stay closer to the live edge:

```js
{
  bufferGoal: 6,     // Stay within ~6s of live edge
  maxBuffer:  20,
}
```

---

## License

MIT — free for personal and commercial use. See [LICENSE](LICENSE).

---

<div align="center">

Made with zero tolerance for buffering.

**[Demo](wplayer-demo.html) · [Report a Bug](../../issues) · [Request a Feature](../../issues)**

</div>
