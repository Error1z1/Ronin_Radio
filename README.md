[README.md](https://github.com/user-attachments/files/36250312/README.md)# Ronin Radio

**Your own music, your own radio, with your friends.**
Ronin Radio turns your Windows PC into a private music server. Your PC holds and plays your music files; your phone and your friends listen through it, at home or anywhere. No subscriptions, no ads, no algorithm deciding what you hear.

**[⬇ Download Ronin Radio for Windows](https://github.com/Error1z1/Ronin_Radio/releases/latest/download/Ronin-Radio-Setup.exe)** · [All versions](https://github.com/Error1z1/Ronin_Radio/releases)

---

## What you're getting into

Before you install, here's the honest picture:

| | |
|---|---|
| **What runs it** | A Windows 10 or 11 PC. It's the "station": your music lives on it and it has to be on (with Ronin Radio open, even just in the tray) for anyone to listen. |
| **Phones** | iPhone and Android use it as a web app you add to the Home Screen. Nothing to install from an app store. |
| **Your music** | Your own files: MP3, M4A, AAC, FLAC, WAV, OGG, OPUS. Videos: MP4, M4V, WEBM, MOV. Ronin Radio doesn't sell or stream music from anywhere else. |
| **Away from home** | Uses [Tailscale](https://tailscale.com/download) (free) to connect privately. Each friend uses their own free account; you share just your one PC with them. |
| **Who can get in** | Only people you invite. Crews are private and invite-only. |
| **Cost** | Free. |
| **Status** | A personal project, built for sharing music with friends. Some features are marked **Test**. |

> Only share music you're allowed to share.

---

## Getting started

1. **Download** [Ronin-Radio-Setup.exe](https://github.com/Error1z1/Ronin_Radio/releases/latest/download/Ronin-Radio-Setup.exe) and run it.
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
- **Your music, two ways:** 🔒 **My music** is just for you, with **no limit**. 👥 **Shared with the crew** is for everyone, up to 5 GB each. Add songs or whole folders, or drag them onto the window.
- **Whose music you hear:** turn off anyone's music, just for you. Nobody is told.
- **Go offline:** one tap and it's only your own music, until you come back.
- **Listening activity:** see what friends are playing now and lately (or turn yours off).
- **Moments:** share a picture with the crew, with or without a song.
- **Profiles and codes:** one profile on all your devices, with **handoff** ("Continue here" picks up the same song and spot).
- **Permanent friends** and **Share my design**, so friends can copy your backgrounds and colors.

### 📡 Crew Radio
- One live station everyone hears **at the same moment**, like real radio.
- **Song requests:** tuned in? Request a song and it plays next for everyone. Up next shows who asked for what.

### 🎬 Videos
- **Music videos:** name a video like its song (`Lucid Dreams.mp3` + `Lucid Dreams.mp4`) and it plays big, **in sync with the music**.
- **Subtitles:** a CC button (or press **C**) turns them on and off, with a language picker. Put `Song.srt` or `Song.en.vtt` next to a video.

### 🍿 Watch party <sup>Test</sup>
- Watch together, **in sync**: YouTube, Vimeo, video files, live streams (.m3u8), or an **API or web page link**. Your PC finds the video in what it returns.
- **Full control** for whoever runs it: play, pause, ±10 s, speed for everyone, loop, an **Up next** queue, and **give control** to someone else. Everyone sets their own volume and subtitles.
- **Video library:** ☆ star videos into **★ My favorites**, browse the **Crew library**, and start a party from any poster.
- Each person's device plays the video straight from the source. Nothing is downloaded or re-hosted.
- Streaming services with copy protection (Netflix, Disney+ and so on) **can't** play here.

### 📊 My stats
- Time listened, plays, songs, artists, your day **streak** and Crew Radio time, for 7 days, 30 days, a year or all time.
- Top songs, artists and albums, a listening chart, and the hours and days you listen most. Only real listening counts.
- **Connect to other apps:** an **OBS overlay** that shows what you're playing on stream, plus read-only "now playing" and stats links (JSON) for bots and websites. They can't open your account, and "New key" turns old links off.

### 📱 Phones
- Add to your Home Screen and it opens like a real app, already signed in.
- **Keeps playing with the screen locked** and shows on the lock screen.
- **No signal?** Phones save upcoming songs ahead of time to keep playing through dead zones.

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
