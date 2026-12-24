<p align="center">
  <img src="docs/images/logo.png" width="160" alt="Crimson Kitsune DJ Studio logo">
</p>

<h1 align="center">Crimson Kitsune DJ Studio</h1>

<p align="center">
  <b>An AI-assisted DJ studio for Windows. Mix it yourself, or let the AI DJ play a whole set<br>
  and stream it 24/7 to YouTube and Twitch with animated anime scenes.</b>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-Windows%20installer-e8204f?style=for-the-badge&logo=windows" alt="Download for Windows"></a>
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/FumikoEcho/crimson-kitsune-releases?style=for-the-badge&label=Latest&color=7b2ff7" alt="Latest version"></a>
</p>

<p align="center">
  Free to download and use &nbsp;·&nbsp; <a href="#credit-required">Credit required</a> when you publish &nbsp;·&nbsp; Not open source: see <a href="#license">License</a>
</p>

![The studio: two decks with Nightcore on, the mixer, waveforms, the library and the AI DJ panel](docs/images/studio.png)

## What it does

### 🎧 DJ like a pro, even on day one
- Two decks with hot cues, beat loops, beat jump, pitch, nudge and **Sync**.
- A 3-band EQ with kill switches, filter, crossfader and per-deck FX (echo, reverb, flanger, crush).
- Automatic **BPM, key and energy** detection, with Camelot keys and "Mixes with" suggestions.
- A **beatmatch helper** and coach tips in plain words. Made for complete beginners with a mouse and keyboard.
- Scrolling waveforms that show intros, drops, vocals and phrases.

### 🤖 An AI DJ that listens
- Press **AI DJ Start** and it plays a whole set: it picks songs that mix well, beatmatches them and chooses
  the best moment to blend.
- It listens to the music on your PC: it finds intros, drops and vocals, avoids two vocals clashing, and evens
  out loudness.
- Choose the set's energy (warm-up, journey, peak time, cool-down) and length, up to non-stop.
- **AI co-pilot** chat: ask what to play next or how to do a transition. Needs your own OpenAI API key.

### 🌸 Vibes: Nightcore and friends
![The Vibe menu: Nightcore, Sped up, Hyper, Chipmunk, Deep voice, Slowed + reverb, Daycore and Vaporwave](docs/images/vibes.png)

Turn any song into **Nightcore**, **Sped up**, **Hyper**, **Slowed + reverb**, **Daycore**, **Vaporwave**,
**Chipmunk** or **Deep voice**. Use the VIBE button on a deck, or let the AI DJ play a whole set in one style.
BPM, key and Sync follow the vibe.

### 📺 Stream 24/7
![The anime stream scene: falling cherry blossoms, lanterns, the now-playing card and the Crimson Kitsune character](docs/images/stream-scene.jpg)

- Go live to **YouTube, Twitch or both at once** straight from the app. No OBS needed.
- Animated anime-style scenes with characters, beat pulses and drop flashes that move with the music.
- **AI art studio:** draw your own stream backgrounds and characters (always exactly 1920×1080). Needs your own
  OpenAI API key.
- Uses your graphics card to encode, so the stream stays smooth while you play VRChat.
- Reconnects by itself if the internet drops, and the music never stops.
- Prefer OBS? Copy an **overlay link** (full scene, now-playing card or music bars) into an OBS Browser Source.

### 🎹 Play along
- A drum machine, synth keys and bass synth that lock to the track's key and tempo.
- A mic with effects that lowers the music while you talk.
- Sound pads.

### 🔴 And more
- Record your sets, with tracklists.
- A set planner and queue.
- VRChat OSC chatbox: shows the current song in VRChat.
- Neon glass look, with a "reduce effects" option.
- In-app updates with a download bar.

## Download and install

1. Download **`Crimson-Kitsune-DJ-Studio-Setup-<version>.exe`** from the
   [latest release](../../releases/latest).
2. Run it. Windows may show **"Windows protected your PC"**, because the installer isn't code-signed yet. Click
   **More info → Run anyway**.
3. Accept the license, choose where to install, and you're done.

Already have an older version? Run the new installer: it replaces the old version and keeps your library,
settings and recordings. From version 1.1.0 on, the app updates itself (Settings → Updates).

## System requirements

| | Minimum | Recommended for streaming |
|---|---|---|
| Windows | 10 or 11, 64-bit | 11, 64-bit |
| Processor | 4 cores | 6+ cores |
| Memory | 8 GB | 16 GB |
| Graphics | any | NVIDIA GTX 10-series or newer, Intel 7th-gen or newer, or AMD with a video encoder |
| Internet upload | none needed for DJing | 5 Mbps for 720p, 8 Mbps or more for 1080p |

The AI co-pilot and AI art studio use your own OpenAI API key, billed by OpenAI per use. Everything else,
including the AI DJ and its listening, runs on your PC for free.

## FAQ

**Is it free?** Yes. Crimson Kitsune DJ Studio is free to download and use, including for streams and live
shows. Just [credit it](#credit-required) when you publish.

**Can I use the code, or make my own version?** No. The app is not open source. Copying, changing,
repackaging or re-uploading it isn't allowed. See the [License](#license).

**Can I stream any music?** Only music you have the rights to stream. YouTube and Twitch mute or remove streams
with copyrighted music, and that's on the person streaming.

**Do I need OBS?** No: the app streams by itself. If you already use OBS, you can add the app's overlay as a
Browser Source instead.

**Where are my files?** Your music stays where it is; the app only reads it. Recordings go to
`Documents\Crimson Kitsune Recordings`.

**Something's broken. What do I do?** [Open an issue](../../issues/new/choose) and pick "Bug report".

## Credit required

The app is free, and there's one thing it asks in return. **When you post a stream, video or recording made
with Crimson Kitsune DJ Studio, put this line in its description.** If there's no description, put it in your
channel or profile bio:

```
Mixed with Crimson Kitsune DJ Studio by FumikoEcho: https://github.com/FumikoEcho/crimson-kitsune-releases
```

The **Stream** tab in the app has a **Copy** button for it. Practising at home needs no credit.

## License

**Copyright © 2026 FumikoEcho. All rights reserved.**
Registered with [ProtectMyWork.com](https://www.protectmywork.com), reference **19996241226S018**.

Crimson Kitsune DJ Studio is **free to download and use**, but it is **proprietary software, not open source**.

- ✅ You may download it from this page, install it, and use it for personal or commercial DJing, recordings and
  streams. You may share the link to this page.
- 📣 When you publish anything made with it, you must [credit it](#credit-required) in the description or bio.
- ❌ You may not copy, modify, decompile, reverse engineer, repackage, re-upload, sell or redistribute the app or
  any part of it. You may not reuse its code, artwork, logo, characters or name, or use any of it to train AI.

The full terms are in [LICENSE.txt](LICENSE.txt). New installers show them and ask you to accept them. The app includes
open-source components that keep their own licenses: see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

For permission requests, [open an issue](../../issues).
