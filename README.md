# Ronin Radio

**Your own music, your own radio, with your friends.**
Ronin Radio turns your Windows PC into a private music server. Your PC holds and plays your music files; your phone and your friends listen through it, at home or anywhere. No subscriptions, no ads, no algorithm deciding what you hear.

**[⬇ Download Ronin Radio v18 for Windows](https://github.com/Error1z1/Ronin_Radio/releases/download/v18/Ronin-Radio-Setup.exe)** · [Windows ZIP](https://github.com/Error1z1/Ronin_Radio/releases/download/v18/Ronin_Radio_v18.0_Windows.zip) · [Release notes](https://github.com/Error1z1/Ronin_Radio/releases/tag/v18) · [All versions](https://github.com/Error1z1/Ronin_Radio/releases)

---

## What you're getting into

Before you install, here's the honest picture:

| | |
|---|---|
| **What runs it** | A Windows 10 or 11 PC. It's the "station": your music lives on it and it has to be on (with Ronin Radio open, even just in the tray) for anyone to listen. |
| **Phones** | iPhone, Android and **Chromebooks** use it as a web app you add to the Home Screen. Nothing to install from an app store. A phone listens through a PC: yours or your crew's. |
| **Your music** | Your own files: MP3, M4A, AAC, FLAC, WAV, OGG, OPUS. Videos: MP4, M4V, WEBM, MOV. Ronin Radio doesn't sell or stream music from anywhere else. |
| **Away from home** | Uses [Tailscale](https://tailscale.com/download) (free) to connect privately. Each friend uses their own free account; you share just your one PC with them. |
| **Who can get in** | Only people you invite. Crews are private and invite-only. |
| **Cost** | Free. |
| **Status** | A personal project, built for sharing music with friends. Some features are marked **Test**. |

> Only share music you're allowed to share.

---

## Getting started

1. **Download** [Ronin-Radio-Setup.exe](https://github.com/Error1z1/Ronin_Radio/releases/download/v18/Ronin-Radio-Setup.exe) and run it.
2. **Choose how you'll listen:**
   - **Use my own music:** pick your music folders. Ronin Radio scans them and you're playing in seconds.
   - **Join a friend's crew:** paste the invite link they sent you. Ronin Radio joins by itself with your name and picture.
3. **On your phone:** Ronin Radio > Music and phone shows a QR code. Scan it, then add it to your Home Screen (the app walks you through it for iPhone, Android and Samsung).

---

## Features

### 🎵 Your library
- **Songs, Artists, Albums, Years, Videos and Stickers**, with search and sorting (A–Z, newest, oldest).
- Similar artist names are merged, so one artist doesn't end up spread across several spellings.
- **Stickers** turn any picture into a playlist: tag songs with it and it becomes its own radio station.
- **Song notes** the whole crew can read.
- **Covers for songs without one:** add up to 5 pictures or GIFs and each coverless song keeps one.

### 📻 Radio
- **Entire Library:** plays everything in random order before anything repeats.
- **Smart Shuffle:** spaces out artists and albums and holds back songs you just heard.
- **Build a station:** pick years and artists, watch the songs fly into a crate, and it becomes a station with its own icon.
- **Crossfade** (0–12 s) and **Automix**, which skips silence and blends songs where they naturally fade.
- **Equalizer:** 10 bands, bass boost, presets, and your own saved sounds.

### 🎨 Looks
- **Styles:** Glass, Cyberpunk, Minimal and Arcade. Then change anything: corners, buttons, fonts, neon glow, scanlines, glitches, a neon grid floor, HUD frames.
- **Backgrounds:** a picture, a GIF or a looping video. Floating GIFs that drift around the screen.
- **Visualizers:** circle spectrum, particles, waveforms, and a **3D beat effect** that tilts and punches with the bass.
- **Your own menu:** left, right, a top bar, a dock, or a floating tablet you drag anywhere. It can even shrink to a glowing icon that drifts like water. Reorder, rename or hide anything.
- **Idle mode:** leave a song playing and everything fades or floats away, leaving just the music and the background.
- Custom app icon (even an animated GIF) and window colors, matched on your phone too.
- Full screen, a hideable side panel, and a battery saver for phones.

### 👥 Crew (your friends)
- **Invites** that work once: on the same Wi-Fi, or anywhere with Tailscale. Watch your invite go from "waiting" to "someone is joining…" to your friend popping into the list.
- **Chat** with reactions, and notes when someone adds songs, requests a song or starts a watch party.
- **Your music on your own PC (new in 15.5):** each friend adds their own folders in Ronin Radio on their PC. The music **stays there** and the crew streams it live. Share **just me**, **everything** or **picked folders**, and any single song on or off. If a PC is off, its songs say so and come back by themselves.
- **Add to my library (new in 15.5):** copy a crew song into your own music on your PC. Owners can turn this off for their songs.
- **Drops (new in 15.5):** put out a few songs as a drop. Friends play it, save it, hide it, or keep it out of their radio.
- **Uploads, two ways:** 🔒 **My music** is just for you, with **no limit**. 👥 **Shared with the crew** is for everyone, up to 5 GB each. Add songs or whole folders, or drag them onto the window.
- **Whose music you hear:** turn off anyone's music, just for you. Nobody is told.
- **Go offline:** one tap and it's only your own music, until you come back.
- **Listening activity:** see what friends are playing now and lately (or turn yours off).
- **Moments:** share a picture with the crew, with or without a song.
- **Profiles and codes:** one profile on all your devices, with **handoff** ("Continue here" picks up the same song and spot).
- **Permanent friends** and **Share my design**, so friends can copy your backgrounds and colors.

### 📡 Crew Radio
- One live station everyone hears **at the same moment**, like real radio.
- **Song requests:** tuned in? Request a song and it plays next for everyone. Up next shows who asked for what.
- **Fair mix (new in 15.5):** takes turns between everyone's music, so one big library doesn't drown out the rest. Leave anyone's music or any drop out of your radio, just for you.
- **🎧 DJ booth (new in 15.5):** take the booth and play your set. **Pass the aux** rotates the turn after a few songs. While a DJ is on, requests go to the DJ to accept. **Reactions and shoutouts** show live for everyone.

### 🎬 Videos
- **Music videos:** name a video like its song (`Lucid Dreams.mp3` + `Lucid Dreams.mp4`) and it plays big, **in sync with the music**.
- **Subtitles:** a CC button (or press **C**) turns them on and off, with a language picker. Put `Song.srt` or `Song.en.vtt` next to a video.

### 🍿 Watch party
- Watch together, **in sync**: YouTube, Vimeo, video files, live streams (.m3u8), or an **API or web page link**. Your PC finds the video in what it returns.
- **Full control** for whoever runs it: play, pause, ±10 s, speed for everyone, loop, an **Up next** queue, and **give control** to someone else. Everyone sets their own volume and subtitles.
- **Video library:** ☆ star videos into **★ My favorites**, browse the **Crew library**, and start a party from any poster.
- Each person's device plays the video straight from the source. Nothing is downloaded or re-hosted.
- **Share your Kokoro:** everyone sees and hears your Kokoro live. Pick Data saver, Normal (720p), HD (1080p) or Smooth (1080p 60); each friend can lower the picture just for themselves. One person shares at a time. Only Kokoro's sound goes out.
- Streaming services with copy protection (Netflix, Disney+, Prime Video, Max and so on) **can't** play here or be shared: friends would see black.

### 🎨 Ronin Design Studio
- **Presets from 1999 to 2006**, one flagship for each year: Beige Box, Liquid Chrome, Hillside Multimedia, Classic Deck, Water Glass, Digital Stereo, Cyber Console and Web Gloss. Each changes the layout, the parts and the materials, so Ronin Radio looks like a different program.
- **Edit the player:** click any part (album art, song info, buttons, visualizer, up next, stickers) and change its shape, depth, border, material, background, reflection, shadow and glow. Album art can be a CD, flat art or vinyl. Song info can be a green LCD, a segment screen or a chrome plate. Buttons can be gel, chrome, pixel, rubber, neon and more.
- **Nine editors:** Layout, Materials, 2D Editor (corners, borders, scanlines, grain, CRT), 3D Editor, Lighting (one light for shine and shadows), Typography (pixel, LCD, segment, rounded…), Background (12 era backgrounds), Visualizers and Motion.
- **Mix anything:** "Borrow from…" copies one part, one editor or the layout from any preset. Undo and redo.
- **Your designs:** save, start from scratch, and share or import design files. Design files only hold settings, never code, so a friend's design is safe to open.

### 心 Kokoro (the Tablet, renamed in 15.0)
- **Applications (new in 15.0):** your PC's apps in Kokoro. **Favorites** and your own groups (Daily, Creative, Gaming, Utilities to start), **Recent** (real launches, with dates and counts), **Running** (each window, apart from background processes) and **All**.
  - Finds your apps by itself: Start menu, Microsoft Store, desktop shortcuts, plus portable programs you add or open. Each program shows once, and keeps its favorite, groups and tile through updates, moves and reinstalls.
  - Click to open or switch to it; right-click (or press and hold) for New window, Close, Force close, Rename, Category and tags, Hide, Details, Show file location and Uninstall (through Windows).
  - Tiles: size, shape, look, name, animation and your own icon. Drag to reorder or move between groups. Search by name, program file, category or tag.
  - **Private:** only on this PC, never for your crew. No window contents or keystrokes, ever. Pause, leave apps out, choose how long history is kept, or hide window titles. It checks less often while a fullscreen game is on.
- **3D Room (bigger in 16.0):** Kokoro as a room you build. Your app tiles, channels and widgets work just like flat Kokoro.
  - **Room designs:** Night Loft, Gaming Bedroom, Rooftop, Tatami Room, Club and Classic. Ready-made: Music Room, Gaming Room, Creative Workspace, Rooftop Cinema and Club Night.
  - **Time and weather:** day, sunset or night; clear, rain, thunderstorm or **snow that piles up** on everything while it falls (and frosts the windows).
  - **More than 30 things to add:** furniture, tech, decor, lights (neon signs with your words, LED strips, lamps) and living things. Colors and materials for each; your own pictures and GIFs on posters and frames.
  - **Projector and TV:** play YouTube, Twitch, Vimeo, a video link or your own videos. Click to watch and the room dims. Copy-protected services open full screen in Kokoro instead.
  - **Looks:** surfaces with real depth, soft shadows, lamp light on the floor and walls, a film look for each room.
  - **Walk** in first person, or look around with the mouse. Graphics: **Ultra**, High, Medium, Low or **Lightweight** (for gaming).
  - **3D room / Flat** switches any time; your apps, favorites and widgets are the same in both.
- **Kokoro's icon:** use any picture or GIF for its window and taskbar button, and add a **Kokoro** desktop shortcut that opens straight into it.
- A browser in its own window with a home screen of your channels (YouTube, Netflix, Twitch… or your own). Sign in to **your own** accounts and stay signed in. In the main menu on every PC with the app, the host's and friends'.
- **The whole Design Studio:** era presets, **Edit Kokoro** (click any part: top bar, clock, search, widgets, channel tiles, dock), Materials, 2D, Lighting, Typography, Background, Motion, 3D, Borrow from…, undo.
- **Follow my Ronin Radio design** keeps Kokoro matching the app, live.
- **Its own window, or inside Ronin Radio:** as a tab with your Design Studio outline that you can move, resize, fill, shrink to a chip or pop out.
- **Layout:** Grid, Rows or Dock; small, medium or large tiles; wide, square or round; widgets you can show, size and reorder; **tile pictures** (a screenshot of each site).
- **Shared history:** your crew sees the titles of what you watch (Crew → 📺 On Kokoro). Pause it, delete entries, or clear it. Sign-in, account and payment pages are never shared.
- **🎮 Xbox controller:** left stick moves the pointer, A clicks, B goes back, right stick scrolls, X plays/pauses, Y goes home.

### 🕹 Whole programs (new in 14.0)
Some years in the Design Studio aren't just a look: Ronin Radio becomes **that program**, with your music, queue and crew underneath.
- **Skin Deck 99:** a skinned desktop player with a green LCD, live spectrum, a working 10-band EQ and your queue as a playlist, on a 1999 desktop with a Start menu.
- **Gloss 06:** a real **3D CD** and jewel case with your album art, a rainbow that moves as the disc turns, on a wet floor in the rain.
- **Weather for any design:** rain, snow and a wet floor. Rain and snow fall behind the player, with drops on the glass in front. The 3D CD works on the usual player too.

### 📊 My stats
- Time listened, plays, songs, artists, your day **streak** and Crew Radio time, for 7 days, 30 days, a year or all time.
- Top songs, artists and albums, a listening chart, and the hours and days you listen most. Only real listening counts.
- **Connect to other apps:** an **OBS overlay** that shows what you're playing on stream, plus read-only "now playing" and stats links (JSON) for bots and websites. They can't open your account, and "New key" turns old links off.

### 📱 Phones
- Add to your Home Screen and it opens like a real app, already signed in.
- **Keeps playing with the screen locked** and shows on the lock screen.
- **No signal?** Phones save upcoming songs ahead of time to keep playing through dead zones.
- **Save for offline (new in 15.5):** keep songs and drops on your phone for good. If the owner stops sharing, they leave your phone too.
- **Chromebooks (new in 15.5):** join like a phone: Tailscale from the Play Store, the invite link in Chrome, then Install.

### 🌍 Away from home
- **Get ready for friends:** one screen that checks Tailscale, the secure link and Windows Firewall, and fixes them in one go.
- **Copy message for a friend:** writes the whole how-to with every link they need.
- Friends see a **"Waiting for the connection"** screen that checks each piece live and says exactly what to fix.

---

## Updates

Ronin Radio updates itself. It checks this page every few hours, downloads the new version, and installs it the next time it starts (or right away from the tray menu). Friends also get updates from the host's PC.

🔒 **Every update is signed by Ronin.** The app refuses any version that isn't, wherever it came from: a changed or fake zip never installs.

## Privacy and safety

- Your music stays on your PC. Crews are private and invite-only.
- Away from home, connections go through Tailscale's private, encrypted network. No ports are opened on your router.
- Songs in **My music** are only visible to you. Stats links show only what you choose to share, and can be switched off any time.
- Sign out of other devices any time from Edit my profile.

## Uninstall

Windows Settings > Apps > Ronin Radio > Uninstall. You can keep or remove your data (settings, crew and history).
