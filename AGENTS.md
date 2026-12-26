# AGENTS.md

## Goal

For every video on YouTube: review it for selection, approve, transcribe, update title, description, tags and chapters, publish the video, and keep all of that in sync with this repo.

The end state is that every video is either public and synced, or private. None should be left unlisted: an unlisted video (including one left for "later" or "maybe") is unfinished and still needs a decision. A private video is finished. Reaching the goal does not skip approval: publishing and making videos private still need the user's say-so.

When the user approves a video's title, that approves the video for publishing with its prepared title and text; do not ask again. This covers only the titles the user actually approved, not ones merely listed without a reply.

A video is not "synced" until it has been fully transcribed and its title has been validated against the transcript, in addition to the description, tags and chapters matching what is on YouTube.

## Title emojis

Start the title of a new video with one emoji that says what kind of video it is:

| Emoji | Kind of video |
|---|---|
| `🚀` | Learning tech: tutorials, courses, upskilling sessions |
| `💡` | Tips and discoveries |
| `🤬` | Rants |
| `📰` | News |

Pick the one that fits best and use only one. Videos that fit none of these (IRL, gaming, chat) get none of them. Do not change older videos' emojis.

## YouTube Shorts

YouTube Shorts, including the ones from Twitch, go in `shorts/YT<UID>.md` (and `.srt`), never in `data/`, so they can be left out of searches and LLM builds. A Short is a video with `#shorts` in the description or a duration of 60 seconds or less. `yt-sync run` writes public Shorts to `shorts/` by itself. A Short that is still unlisted stays in `data/` until it is published; then run `bin/yt-sync sortshorts` to move it. `yt-update` and `yt-check` find Shorts in `shorts/` too.

A video of 30 seconds or less is a good bet to be a short or a clip: assume so unless the user says otherwise. A Twitch clip uploaded as a Short is `short clip`, any other short is `short`.

Every file in `shorts/` has a `## Kind` section (after `## Category`, before `## Transcription`) so searches can tell what a file is: `short` for a YouTube Short, `short clip` for a Twitch clip uploaded as a Short. Files in `data/` have none (they are plain videos). Kind is repo-only metadata: `yt-update` and `yt-check` ignore it and YouTube never sees it. `yt-sync` adds `short` to new Shorts, `yt-enrich` keeps the section, and `kind_insert` in `yt-sync` is the helper that adds one.

## Series titles

Videos in a numbered series use `<emoji> <Topic> (<Series Name> - #N)`, for example `🎄🚀 Shell Redirection, Pipes, Here Docs, and tee (Holiday Boost 2024 - #15)`. Use only `- #N` for the number, state it once, and keep the title within 100 characters.

## Archiving and skipping

When we archive or skip a video (reject it in `yt-review`, or drop it in `yt-publish`), keep it on YouTube but make it private. Never delete a video. `yt-review reject|skip` and `yt-publish drop` do this with `yt-update privacy`.

## Automations that commit to main

The user decided (2026-12-22) that two automations keep committing and pushing directly, even though the global rules say to use branches and pull requests: `bin/yt-enrich` (one commit per enriched video, on whatever branch is checked out) and `bin/yt-state save -p` (the backup in the private `videos-state` repo, straight to its `main`). Everything else goes on a branch with a pull request: code, docs, and data files written by hand, including new videos and Shorts. Never merge a pull request unless asked.

## Describing videos, playlists and the channel

Write every description (video, playlist and channel) in the third person, naming Rob. Start the summary of every new video description with "Rob" and a verb, for example "Rob reacts to the announcement that...", "Rob explains why...", "Rob walks through...". Say "Rob", never "I", "we", "my", "the speaker", "he" or "his". Do not guess pronouns; repeat "Rob" or rephrase. Addressing the viewer as "you" is fine. Older video descriptions that open with a bare verb ("Explains why...") or use "I" are left as they are unless the user asks for them to change; call them out when auditing. Always save the old text to `~/.cache/videos/youtube-backup/` before changing a playlist, section or channel on YouTube.

## Active IRL

Always call the project "Active IRL" (two words, capitalized) in titles, playlists and descriptions, so it matches what people search for. The command is `activeirl` and the main website is https://activeirl.app. Its first video, `hWS64a2t8p4`, announces it as an open source (Apache License) successor to Nomad IRL.

## Twitch titles for IRL streams

Put one city emoji at the start of an IRL stream title, chosen by the time of day where the stream is happening: 🏙️ in the day, 🌆 at dusk and 🌃 at night. Treat dusk as the hour before sunset through half an hour after it, and night as everything after that until about half an hour before sunrise. Work the times out for the actual city with `bin/city-emoji [LATITUDE LONGITUDE]` (plain Bash and awk, default Charlotte, NC at 35.2271, -80.8431; it prints the emoji and sends the sunrise and sunset times to stderr), then pass the result to `bin/twitch-title -e`; never guess. Change titles with the official Twitch CLI (`twitch api patch channels`, broadcaster id 447179030), back up the old title, category and tags to `~/.cache/videos/youtube-backup/` first, and read the result back. Twitch tags have no spaces and at most 10 per channel.

## Twitch login

Never run a bare `twitch token` or `twitch token -u` yourself: a bare one makes an app token, prints it and overwrites the saved user login and refresh token (this broke the login on 2026-12-25). The user signs in with `bin/twitch-login` at their own terminal (it opens a browser page and lists the scopes), and `bin/twitch-refresh` keeps the login alive. If `twitch-refresh` says there is no refresh token, ask the user to run `bin/twitch-login`. The bio (the short profile text) can be set through the API with the `user:edit` scope, after backing up the old one; back it up to `~/.cache/videos/youtube-backup/` and read the result back. The API cannot edit the panels, banner, profile picture or offline image; draft that text for the user to paste into the Creator Dashboard.

## Twitch titles from memory

When the user says to change the Twitch title to something that sounds like a past stream ("change title to coworking with xmas jazz"), run `bin/twitch-title -y WORDS...`. It finds the best matching past title in `~/.cache/videos/twitch/presets.tsv` (every past Twitch title with its category and tags, "exact" when it was really set, "inferred" from the old nomadirl category rules, "title-only" when unknown), applies title, category and tags, backs up the old ones, reads the result back and remembers it. `bin/twitch-title -l WORDS...` lists matches. For a brand new title use `-t TITLE -c CATEGORY -g TAG,TAG`. For an IRL title also pass `-e` with the city emoji for the time of day (see the section above). Tell the user which preset matched and what it set. The presets file is part of the cache, so `bin/yt-state save -p` backs it up. nomadirl is retired and is not used.

## Twitch tags for Active IRL coding

Any Twitch stream about coding Active IRL has the `ActiveIRL`, `IRL`, `Belabox`, `Kotlin`, `Golang` and `Android` tags, and never `IRLStreaming`, `LiveCoding` or `OpenSource`. `bin/twitch-title` enforces this: for a tag list containing `ActiveIRL` it drops those three, adds the missing ones, and, if the list would pass Twitch's limit of 10, drops `CoWorking` first and then `Coffee`.

## Twitch clips for social posts

Clips the user downloads from the Twitch clips page always land in the Windows Downloads folder, `/mnt/c/Users/robmu/Downloads` in WSL, named `YYYYMMDD_<ClipName>-<id>_portrait.mp4` (vertical, the one for Instagram Reels) or `..._source.mp4` (the original). Sometimes a video short meant for YouTube, which first needs something done to it (music, for example), also shows up there; a name without that Twitch pattern is such a short, not a Twitch clip. When the user says "the clip" or "the video" without a name, take the newest `_portrait.mp4` there and say which file it is. Inspect a clip with `bin/clip-look` (no file given means the newest portrait clip), and look at the whole contact sheet before suggesting music.

Music for a clip:

- Any music is fine: use whatever audio file the user supplies and do not check licences or bring them up. When the user gives a link to a free-to-use track (for example one on YouTube's Audio Library channel), fetch it with `yt-dlp -x --audio-format mp3` into `/mnt/c/Users/robmu/Downloads` and then pick a 30 second start with `bin/music-pick TRACK` (it measures the loudness of every second and lists the steadiest stretches, skipping the intro and outro); make two or three versions with different starts when unsure, since the AI cannot hear. Do not capture protected commercial streams such as Spotify; for those the user supplies the file.
- Clips are already trimmed: never cut or re-encode the video (copy the video stream). Cut or loop the music to the clip's length instead.
- Add a fade in at the start and a fade out at the end, so the clip loops cleanly as an Instagram Reel.
- `bin/clip-music [-s START] [-k] CLIP MUSIC [OUT]` does all of this (`-k` keeps the clip's own voice under the music). `bin/clip-music -d CLIP [OUT]` instead drops the sound completely (a `_silent` copy with the video untouched). It leaves the video bit-identical, fits the music to the exact length, adds a 0.5 s fade in and a 1 s fade out, levels the music, and caps the peak well below full scale so a loud clip does not clip. It also logs each pairing (clip, track, verdict `pending`) in `~/.cache/videos/music-log.tsv`, which `bin/yt-state` backs up; ask the user for the verdict afterwards so choices improve over time.

Vertical copies and captions for Shorts and Reels: a 1080x1920 copy of a 16:9 recording is a crop around the speaker for a talking head, or the whole picture centred over a blurred fill for a screen recording (a crop would cut the text); leave the sound untouched (`-c:a copy`). A Short must be 3 minutes or less, so if a recording is a few seconds over, offer a slight speed-up (`setpts` with `atempo`, 4% takes 3:05 to 2:58) before cutting speech. For on-screen captions, get short phrases with `WHISPER_ARGS="-ml 28 -sow" WHISPER_OUT_DIR=~/whisper-work/captions bin/transcribe-gpu FILE`, then run `bin/clip-captions [-s SPEEDUP] VIDEO PHRASES.srt`, which joins tiny fragments, fixes the spelling of names such as OpenCode and Anthropic, and burns bold white captions with a black outline into the lower third (above the Instagram and YouTube buttons). Check a frame of the result by eye before calling it done.

Measure audio on the file as it is: its own sample rate and every channel, as `ffmpeg` filters `astats`, `volumedetect` and `ebur128` do. Never downmix to mono to check levels or clipping: summing stereo channels adds up to 3 dB and once produced a false "this clip clips" report (clip B really peaks at -2.5 dBFS). Judge a finished mix by integrated loudness and true peak from `ebur128=peak=true` (the target is about -14 LUFS with the peak below -1 dBFS).

Keep these tools and the commands shown to the user in plain Bash with standard tools (`ffmpeg`, `ffprobe`, `awk`, `sed`, `jq`); no Python, because the user reads the commands and wants to understand them. Bash cannot do decimal arithmetic, so short, commented `awk` does the sums.

Every finished clip also goes into the videos collection: once it is on YouTube as a Short, it is a file in `shorts/` tagged `## Kind` / `short clip` (see the YouTube Shorts section).

## Posting to Instagram

The user decided (2026-12-22) how finished videos go to Instagram:

- Only a short goes to Instagram. Check first that it is one (vertical 9:16, 3 minutes or less; see the YouTube Shorts section). If it is not, say so and do not prepare it.
- It must already have burned-in captions (the `-captioned` file from `bin/clip-captions`). If it has none, say so and offer to add them first.
- The user uploads the video to Instagram by hand and then edits the text and title there afterwards, so do not post it and do not wait on a caption at upload time. Have the finished file and a suggested caption (the summary and hashtags from its `shorts/YT<UID>.md`) ready to paste.

## Recordings to skip

Recordings listed in `~/.cache/videos/ignored-recordings.txt` (backed up by `bin/yt-state`) were deliberately left unprocessed; do not transcribe them or ask about them again.

## Reviewing a video before publishing

Live chat shown on screen, with its usernames and messages, is fine in live session recordings; do not flag it or ask about it. Still flag real secrets (tokens, keys, passwords) shown or read aloud, home addresses and other private details, and anything said about other people that the user might not want public. Quote the timestamp for each flag.

## Deliberate spellings

Never "correct" these in transcripts, titles or descriptions; Whisper often mishears them, so fix the mishearing toward the spelling here:

- `Bonzai` (the CLI framework; not Bonsai or Banzai)
- `zet` (the Zettelkasten tool and repo)
- `boost` (the Beginner Boost repo and container)
- `Lynx` (the text web browser, `lynx.cfg`, `lynx.lss`; Whisper writes "links")
- `rwxrob`
- `sed` (the stream editor; Whisper writes "set", as in "set and awk" for "sed and awk"; fix it only where it is plainly the tool, since "set" is also a real word)
- `ripgrep` (the search tool, `rg`; Whisper writes "riprap" or "rip grep")
- `OpenCode`, `DeepSeek`, `Anthropic`, `Claude` (Whisper writes "open code" and "deep seek" and lowercases the others when it splits phrases)

## Adding a video

- Create `data/YT<UID>.md`, where `<UID>` is the YouTube video ID.
- Start the file with the video title as a `#` heading.
- Follow it with the YouTube description, then the hashtags on their own line, then a `## Transcription` heading with the timestamped transcript, one segment per line as `[HH:MM:SS] text`. Always keep timestamps so chapter headings can be created from them.
- Wrap the hashtag line in backticks so Markdown doesn't treat `#` as a heading.
- Blank line between each section. Example (transcript shortened):

  ```markdown
  # Use explicit ALE linters and fixers

  These days ALE linters and fixers are the way to keep your code clean...

  `#vim #tips #editors`

  ## Transcription

  [00:00:00] Okay, linters and fixers.
  [00:00:03] These are things that I did not really understand...
  ```
- Get the title and description from the YouTube page. No `yt-dlp` is needed.
- Always assume the latest recording (by modification time) is the video to transcribe. Do not ask for confirmation. On macOS recordings are in `~/Movies`; on WSL2 see below.
- On macOS, to open a file for the user, always use the full path `/usr/bin/open`.
- On WSL2, follow [On WSL2](#on-wsl2) for finding and transcribing recordings instead of the next step.
- On macOS, transcribe locally with `ffmpeg` and `whisper-cli` (whisper-cpp), keeping working files outside the repo:

  ```sh
  ffmpeg -i "$HOME/Movies/<file>.mov" -ar 16000 -ac 1 -c:a pcm_s16le audio.wav
  whisper-cli -m ~/whisper-work/models/ggml-base.en.bin -f audio.wav -osrt -of transcript
  ```

  Do not pass `-nt`. Convert the `.srt` into `[HH:MM:SS] text` lines for the markdown file, and also save the `.srt` as `data/YT<UID>.srt`.

## On WSL2

- Detect it by `WSL2` in `/proc/sys/kernel/osrelease`.
- OBS runs on Windows. Its config is in `%APPDATA%\obs-studio` (use `wslpath`). `user.ini` names the active profile (`ProfileDir`), and `basic/profiles/<ProfileDir>/basic.ini` has the recording folder: `FilePath` under `[SimpleOutput]` in Simple mode, `RecFilePath` under `[AdvOut]` in Advanced mode.
- Never print `service.json` or the websocket settings; they hold stream keys and passwords.
- Transcribe on the GPU with `bin/transcribe-gpu <file>...` (setup is in the [README](README.md#transcribing-on-wsl2-with-a-gpu)). It writes `~/whisper-work/out/<name>.srt`, and works before the video has a UID.
- Check for made-up lines over silence, such as "Thank you." repeating every 30 seconds. Confirm against the audio before removing them.
- Once the UID is known, copy the `.srt` to `data/YT<UID>.srt`, create the markdown header ending with `## Transcription`, and run `bin/yt-sync srt2md <UID>`.
- `bin/yt-sync` and `bin/yt-draft` use the GPU automatically on WSL2. Install `yt-dlp` with `uv tool install 'yt-dlp[default,deno]'` and put its `deno` on `PATH`.
- Run the pipeline on one machine at a time. Its state is in `~/.cache/videos`, outside Git, so decisions made on two machines diverge. The WSL2 machine with the GPU is the primary one.
- For the clipboard use `clip.exe`, converting first with `iconv -f utf-8 -t utf-16le`.

## After a video is processed

- Keep timestamps in the transcript. If the `.srt` is fixed by hand, run `bin/yt-sync srt2md <UID>` to rebuild the markdown transcript from it.
- Only public videos belong in `data/`. Unlisted ones are processed only if listed in `include.txt`; private ones never.
- To publish a description, run `bin/yt-update <UID>` (it shows the old and new text and asks first). Descriptions are built from the part of the markdown file before the first `##` heading; `## Category` sets the YouTube category.
- Background jobs (`yt-sync`, `yt-enrich`) are described in [README.md](README.md). Never run `yt-update` or change privacy for a video without the user's say-so.
