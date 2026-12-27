# Changelog

## 1.8.0
- **Fixed: black screen after many hours.** Recordings are now written to disk as you play instead of being kept in memory.
  A recording cut off by a crash or power cut shows up in Recordings the next time you open the app.
- If the app's page crashes it reloads by itself, and the AI DJ goes back on air with your queue. Stream scenes draw
  themselves again after the graphics driver resets.
- **Your stream in its own window:** press Pop out under the preview in the Stream tab. Good for a second monitor or
  sharing on Discord.
- **New stream scenes:** Night Train, Bamboo Moon, Maple Lake, Crystal Cavern, Ringed Planet and New Year Fireworks
  (December 27 to January 6).

## 1.7.0
- **Song requests from chat** (off unless you turn it on): viewers type `!sr song name` in Twitch or YouTube chat, the song
  plays next, and the stream shows who asked. Set it up in Settings → Requests. Works with Restream.
- **History tab:** your sets with songs and times, most played songs, hours played, and one-click YouTube chapters.
- **Smart crates** in the Library: Fresh, Favourites, Suno songs, Chill, Peak time and Fits the key. The AI DJ can play
  from one crate.
- **Your artist name** on your own songs (Settings → Library). Your music files are never changed.

## 1.6.0
- **Suno songs:** sign in with your own Suno account (Settings → Suno) to see your Suno songs, add them to your library,
  and make new ones from the new Suno tab. Downloads that need a download credit always ask you first.
- **AI DJ makes its own songs** (off unless you turn it on): when it runs out of fresh music it asks Suno for 2 new songs
  that match the tempo and key it's playing, sung in the voices you tick (it takes turns). There's a daily limit.
- **App colour themes** (Settings → Look): Crimson Kitsune, Spirit Blue, Jade Forest, Violet Night, Fox Fire,
  Sakura Bloom and Midnight Steel.
- **New stream scenes:** Deep Sea Glow, Firefly Forest, Sky Islands and Ember Volcano. The scene picker is easier to browse.
- **Date and time** in the top bar, in your PC's time zone. The output device picker moved to Settings → Audio.
- **Easter eggs** to find, with an on/off switch in Settings → Learning.
- **Notice what's happening on this PC** (off unless you turn it on): tips when VRChat, OBS or Discord opens, and a
  welcome back after a break. It only checks a short list of apps, and nothing leaves your PC.

## 1.5.0
- **Christmas scenes:** Christmas Eve (snowy village, beat-chasing lights, a sleigh across the moon) and Christmas Morning
  (tree, fireplace, snow outside the window). They join the rotation from December 1 to January 6.
- **Smoother mixing once every song has played:** a song too far apart in tempo gets a Sped up or Slowed sound so the
  AI DJ can beatmatch it instead of just fading.

## 1.4.0
- **New scenes:** Aurora Peaks, Rainy Neon Alley and Arcade Galaxy.
- **AI paints new backgrounds by itself** every few hours if you turn it on (needs your OpenAI key; it only removes pictures it made).
- **AI DJ makes up its own titles** for the stream picture while it mixes, if you turn it on.
- **Date and time** under the set clock, in your PC's time zone.
- **Fixed:** "Building waveform..." getting stuck on long streams; waveforms now rebuild themselves.
- **Fixed:** fresh-version rounds keep tempos closer, and the OBS link now shows the date/time and the short-break card.

## 1.3.0
- **On-time endings:** when the set time is up, the AI DJ fades out on the next phrase instead of playing the rest of the song.
- **Short breaks:** after a set it can take a 5, 10 or 15-minute break. Viewers see a "Short break, back in 4:59" countdown
  on the stream (and the OBS link), the VRChat chatbox says so too, and a new set starts by itself.
- **Takes over when you're away:** if music is playing (or you're live) and nobody touches the app for a few minutes, the AI DJ
  keeps the music going. It also steps in when a song is about to end with nothing lined up.
- **Instruments:** the AI DJ plays drum fills, extra hats and claps, and chord stabs in the song's key, in time with the music.
- **Fresh versions:** once every song has been played, each new round gets its own sound (Nightcore, Slowed + reverb, Sped up, ...).
- New options in the AI DJ tab: After (stop or break), Away (when to take over), Instruments and Fresh versions.

## 1.2.2
- **Copy OBS link** right under the stream preview in the Stream tab: stream the exact preview picture from OBS
  as a Browser Source (1920×1080). OBS follows the app's theme, background and character as they change.
- Shows how many OBS pages are connected.

## 1.2.1
- The installer shows the license and asks you to accept it.
- New **Give credit** box in the Stream tab: copy the credit line for your video or stream description.
- The license notes the ProtectMyWork registration.

## 1.2.0
- **Vibes:** Nightcore, Sped up, Hyper, Nightcore (same tempo), Chipmunk, Deep voice, Slowed + reverb, Daycore
  and Vaporwave, per deck or as the AI DJ's style for a whole set. BPM, key and Sync follow the vibe.
- **Twitch:** stream to YouTube, Twitch or both at once.
- **Steadier streams:** encoding on your graphics card (NVIDIA, Intel or AMD), and each site reconnects on its own.
  The status says whether your PC or your upload is behind.
- **OBS overlay:** Browser Source links for the full anime scene, a now-playing card and music bars.

## 1.1.0
- Neon glass look, with an animated background and music visualizer.
- 24/7 YouTube Live streaming with animated anime scenes and characters.
- AI art studio for stream backgrounds and characters (exactly 1920×1080).
- Instruments: drum machine, synth keys, bass synth and a mic with effects.
- The AI DJ listens to your songs to find intros, drops and vocals.
- In-app updates.
- Fixes: the window no longer grows too wide, the queue skips repeated songs, and mixer labels no longer overlap.

## 1.0.0
- First release: two decks, mixer, FX, BPM/key analysis, AI DJ, auto-mix, set planner, recordings, sound pads,
  AI co-pilot and the VRChat OSC chatbox.
