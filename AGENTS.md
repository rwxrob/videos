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

## No live streaming to YouTube

The user decided (2026-12-29) that nothing is ever live streamed to YouTube: live streams go to Twitch, and the recordings are uploaded to YouTube afterwards as ordinary videos. The channel's Live tab must always be empty to the public.

- Never create, schedule or start a YouTube live broadcast, and never suggest one. Do not set up a stream key for YouTube.
- When auditing the channel, check for anything that would show on the Live tab: a live or upcoming broadcast, or a video that was made by live streaming (`liveStreamingDetails` in the API). If one is public or unlisted, tell the user and ask before changing it; a privacy change needs the user's say-so, and the fix is to make it private, never to delete it.
- Uploaded recordings are not live streams, so they do not appear on the Live tab and need nothing.

## Archiving and skipping

When we archive or skip a video (reject it in `yt-review`, or drop it in `yt-publish`), keep it on YouTube but make it private. Never delete a video. `yt-review reject|skip` and `yt-publish drop` do this with `yt-update privacy`.

## Automations that commit to main

The user decided (2026-12-22) that two automations keep committing and pushing directly, even though the global rules say to use branches and pull requests: `bin/yt-enrich` (one commit per enriched video, on whatever branch is checked out) and `bin/yt-state save -p` (the backup in the private `videos-state` repo, straight to its `main`). Everything else goes on a branch with a pull request: code, docs, and data files written by hand, including new videos and Shorts. Never merge a pull request unless asked.

## Branch first, and stop when a step fails

On 2026-12-29 a commit went straight to `main` because a file was written while the repo was on `main`, the `git switch` to the work branch then failed (the new untracked file would have been overwritten), and the `git add`, `commit` and `push` after it, joined by `;`, ran anyway. To keep that from happening:

- Create the branch first (`git switch -c NAME main`) and check `git branch --show-current` before writing or editing any file. The file tools write to whatever branch is checked out.
- Join steps that depend on each other with `&&`, never `;`, so a failed `git switch` stops the commit and the push.
- Before any `git commit` or `git push`, make the command itself check the branch, for example `[[ $(git branch --show-current) != main ]] &&`.
- Use a flat branch name with hyphens and no slashes.

## Describing videos, playlists and the channel

Write every description (video, playlist and channel) in the third person, naming Rob. Start the summary of every new video description with "Rob" and a verb, for example "Rob reacts to the announcement that...", "Rob explains why...", "Rob walks through...". Say "Rob", never "I", "we", "my", "the speaker", "he" or "his". Do not guess pronouns; repeat "Rob" or rephrase. Addressing the viewer as "you" is fine. Older video descriptions that open with a bare verb ("Explains why...") or use "I" are left as they are unless the user asks for them to change; call them out when auditing. Always save the old text to `~/.cache/videos/youtube-backup/` before changing a playlist, section or channel on YouTube.

## Active IRL

Always call the project "Active IRL" (two words, capitalized) in titles, playlists and descriptions, so it matches what people search for. The command is `activeirl` and the main website is https://activeirl.app. Its first video, `hWS64a2t8p4`, announces it as an open source (Apache License) successor to Nomad IRL.

## Twitch channel settings

Title, category, tags, the Twitch login and the city emoji for IRL streams live in the `twitch` repo (`~/repos/github.com/rwxrob/twitch`, `rwxrob/twitch` on GitHub), with their own `AGENTS.md`. Read that repo's `AGENTS.md` and use its `bin/twitch-title`, `bin/twitch-login` and `bin/twitch-refresh` for any Twitch settings change. They keep their state (remembered titles) and backups in `~/.cache/twitch/`, which the `twitch` repo owns and backs up itself (`bin/yt-state` does not cover it). Never run a bare `twitch token`.

## Twitch clips for social posts

Clips the user downloads from the Twitch clips page always land in the Windows Downloads folder, `/mnt/c/Users/robmu/Downloads` in WSL, named `YYYYMMDD_<ClipName>-<id>_portrait.mp4` (vertical, the one for Instagram Reels) or `..._source.mp4` (the original). Sometimes a video short meant for YouTube, which first needs something done to it (music, for example), also shows up there; a name without that Twitch pattern is such a short, not a Twitch clip. When the user says "the clip" or "the video" without a name, take the newest `_portrait.mp4` there and say which file it is. Inspect a clip with `bin/clip-look` (no file given means the newest portrait clip), and look at the whole contact sheet before suggesting music.

Music for a clip:

- Any music is fine: use whatever audio file the user supplies and do not check licences or bring them up. When the user gives a link to a free-to-use track (for example one on YouTube's Audio Library channel), fetch it with `yt-dlp -x --audio-format mp3` into `/mnt/c/Users/robmu/Downloads` and then pick a 30 second start with `bin/music-pick TRACK` (it measures the loudness of every second and lists the steadiest stretches, skipping the intro and outro); make two or three versions with different starts when unsure, since the AI cannot hear. Do not capture protected commercial streams such as Spotify; for those the user supplies the file.
- Clips are already trimmed: never cut or re-encode the video (copy the video stream). Cut or loop the music to the clip's length instead.
- Add a fade in at the start and a fade out at the end, so the clip loops cleanly as an Instagram Reel.
- `bin/clip-music [-s START] [-k] CLIP MUSIC [OUT]` does all of this (`-k` keeps the clip's own voice under the music). `bin/clip-music -d CLIP [OUT]` instead drops the sound completely (a `_silent` copy with the video untouched). It leaves the video bit-identical, fits the music to the exact length, adds a 0.5 s fade in and a 1 s fade out, levels the music, and caps the peak well below full scale so a loud clip does not clip. It also logs each pairing (clip, track, verdict `pending`) in `~/.cache/videos/music-log.tsv`, which `bin/yt-state` backs up; ask the user for the verdict afterwards so choices improve over time.

Vertical copies and captions for Shorts and Reels: a 1080x1920 copy of a 16:9 recording is a crop around the speaker for a talking head, or the whole picture centred over a blurred fill for a screen recording (a crop would cut the text); leave the sound untouched (`-c:a copy`) when the whole recording is used. When cutting a piece out of a longer recording (`-ss`, `-to`), do not copy the audio: copying cuts on the source's audio packet boundaries and leaves about a second of extra audio at the front, so the sound runs ahead of the picture (this happened on 2026-12-26). Re-encode it instead (`-c:a aac -b:a 192k -af aresample=async=1:first_pts=0`), then check that `ffprobe` shows the audio and video both starting at 0 and ending together, and that a phrase lands at the same time in the clip as in the source. A Short must be 3 minutes or less, so if a recording is a few seconds over, offer a slight speed-up (`setpts` with `atempo`, 4% takes 3:05 to 2:58) before cutting speech. For on-screen captions, get short phrases with `WHISPER_ARGS="-ml 28 -sow" WHISPER_OUT_DIR=~/whisper-work/captions bin/transcribe-gpu FILE`, then run `bin/clip-captions [-s SPEEDUP] VIDEO PHRASES.srt`, which joins tiny fragments, fixes the spelling of names such as OpenCode and Anthropic, and burns bold white captions with a black outline into the lower third (above the Instagram and YouTube buttons). Check a frame of the result by eye before calling it done.

Measure audio on the file as it is: its own sample rate and every channel, as `ffmpeg` filters `astats`, `volumedetect` and `ebur128` do. Never downmix to mono to check levels or clipping: summing stereo channels adds up to 3 dB and once produced a false "this clip clips" report (clip B really peaks at -2.5 dBFS). Judge a finished mix by integrated loudness and true peak from `ebur128=peak=true` (the target is about -14 LUFS with the peak below -1 dBFS).

Keep these tools and the commands shown to the user in plain Bash with standard tools (`ffmpeg`, `ffprobe`, `awk`, `sed`, `jq`); no Python, because the user reads the commands and wants to understand them. Bash cannot do decimal arithmetic, so short, commented `awk` does the sums.

Every finished clip also goes into the videos collection: once it is on YouTube as a Short, it is a file in `shorts/` tagged `## Kind` / `short clip` (see the YouTube Shorts section).

## Posting to Instagram

The user decided (2026-12-22) how finished videos go to Instagram:

- Only a short goes to Instagram. Check first that it is one (vertical 9:16, 3 minutes or less; see the YouTube Shorts section). If it is not, say so and do not prepare it.
- It must already have burned-in captions (the `-captioned` file from `bin/clip-captions`). If it has none, say so and offer to add them first.
- The user uploads the video to Instagram by hand and then edits the text and title there afterwards, so do not post it and do not wait on a caption at upload time. Have the finished file and a suggested caption (the summary and hashtags from its `shorts/YT<UID>.md`) ready to paste.

## IRL videos: no transcripts, a good description instead

The user decided (2027-01-01) that IRL videos (rides, walks and other streams away from the desk, usually with a city emoji at the start of the title: 🏙️, 🌆 or 🌃) keep no transcript in this repository.

- The file `data/YT<UID>.md` of an IRL video has the title, the description, `## Category` and a `## Kind` section that says `irl`: no `## Transcription` section and no `.srt`. The `irl` kind tells `yt-check` not to count the missing transcript; `yt-update` works without one.
- Put the effort into the description. It has to be meaningful and easy to search: where and when (the date), the weather, the route and the places, and anything special that happened, such as people met, stories told, food, mishaps and things seen. Add chapters for the moments.
- To find those moments, transcribe the video on the side (`bin/transcribe-gpu`, into `~/whisper-work/out/`), read it, and leave the transcript out of the repository. Check for made-up lines over wind and road noise before relying on a passage, and confirm odd repeats against the audio.
- Every IRL stream and IRL clip goes in the public `🌆 IRL Streams` playlist (`PLMFi5SSflbc8`), which is on the channel front page. The user decided (2027-01-01) that it is always newest first: put each new video at position 0 (`playlistItems.insert` with `position` 0), never at the end. Check the order after adding, because the API can lag for a few seconds.
- Coding streams about Active IRL are not IRL videos and keep their transcripts.
- `bin/yt-sync` and `bin/yt-enrich` transcribe new public videos by themselves. For an IRL video, delete the transcript and `.srt` they write before the commit. (A way for the tools to skip IRL videos is not built yet.)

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
