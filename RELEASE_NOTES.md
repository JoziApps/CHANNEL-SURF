# Channel Surf – Release Notes

## v1.0.0 – Initial Release (December 2026)

### What’s New
- Full Netflix-style IPTV player experience
- Live TV channels from iptv-org + custom M3U playlists
- Free movies from the Internet Archive
- Social / RSS feed reader (YouTube, Mastodon, Bluesky, Reddit, custom)
- Watch Party feature with real-time channel sync and chat (PeerJS)
- 30 carefully designed themes (Analog TV, Modern TV, Android, iOS)
- Simple view and Advanced view modes
- Recording, Picture-in-Picture, Cast, subtitles, media queue
- XMLTV / EPG support
- Favourites, country & category filters
- Fully client-side – no backend or accounts required
- Responsive design for desktop and mobile

### Technical Details
- Single-file application (`index.html`)
- hls.js 1.7.4
- PeerJS 1.5.5
- Persistent settings via localStorage

### Known Limitations
- Some streams may be offline, geo-blocked, or blocked by CORS / mixed content
- Watch parties require the app to be hosted on a real URL (not `file://`)
- Recording only works on streams that allow MediaRecorder capture

---

**How to use this file**
When creating a GitHub Release:
1. Go to your repository → **Releases** → **Draft a new release**
2. Tag version: `v1.0.0`
3. Release title: `Channel Surf v1.0.0`
4. Copy the content above into the description
5. Optionally attach the `index.html` file as a binary asset