# Videos

Searchable flat-text (YFM) database of all rwxrob videos.

## About the channel

Learn the Linux command line in the age of AI. Rob streams live on Twitch, and the best videos land here, recorded live and unedited, mistakes included.

Start with the Linux Command Line Field Guide, a free guide to the most common Linux commands, built live with viewers: <https://github.com/rwxrob/linux-command-line-field-guide>

Then Agentic Terminal Velocity Boost, where an AI agent like Claude with OpenCode explains the command pipelines it runs, the agentic AI literacy tech jobs ask for now.

Also here: Learning to Hack from Zero, live Capture the Flag sessions, live coding in Go and shell, and Active IRL, an open source app for IRL streamers (<https://activeirl.app>). Rob is rwxrob everywhere.

Beginners and veterans meet here, and sometimes that helps people get jobs. Every video has a searchable transcript and chapters: <https://github.com/rwxrob/videos>

## Sample video metadata markdown file

The text files that contain information about a video are designed to be cut and pasted directly into a YouTube description field.

Each file lives at `data/YT<UID>.md`, named for the YouTube video ID, and has four parts: the title as a heading, the description, the hashtags (in backticks so Markdown doesn't treat `#` as a heading), and the timestamped transcript, one `[HH:MM:SS] text` line per segment, under a `## Transcription` heading. The timestamps make it possible to generate chapter headings. An optional `## Category` section (before `## Transcription`) holds a YouTube category name such as `Science & Technology`; `yt-update` maps it to the numeric ID. An optional `## Tags` section holds comma-separated keywords (at most 500 characters in all) that `yt-update` writes to YouTube's hidden keyword field; without it the video's tags are left alone. Files in `shorts/` also have a `## Kind` section (`short`, or `short clip` for a Twitch clip uploaded as a Short) so searches can tell them from long videos; it is never sent to YouTube. The description sent to YouTube ends at the first `##` heading. The raw captions are also saved alongside as `data/YT<UID>.srt`.

```markdown
# Use explicit ALE linters and fixers

These days ALE linters and fixers are the way to keep your code clean...

`#vim #tips #editors`

## Category

Science & Technology

## Transcription

[00:00:00] Okay, linters and fixers.
[00:00:03] These are things that I did not really understand...
```

YouTube video descriptions are capped at **5,000 characters** (or 5,000 bytes via the API) and prohibit angle brackets (`<` and `>`), while supporting lightweight Markdown-like syntax for text styling, lists, timestamps, and links.

### Core limitations

* **Total Length:** Videos and playlists allow up to **5,000 characters** (roughly 800 words), whereas channel "About" descriptions are capped at **1,000 characters**. The YouTube Data API enforces this strictly as **5,000 bytes**—meaning emojis and non-Latin characters (2–4 bytes each) consume your limit faster.
* **Visible Preview Cutoff:** Only the first **125 to 157 characters** (about 2–3 lines) appear before viewers must click "...more" to expand the text.
* **Restricted Characters:** Angle brackets (`<` and `>`) are completely blocked to prevent HTML injection (so emoticons like `<3` will trigger a save error).
* **Hashtag Limits:** You can add up to **60 hashtags** in a description; if you exceed 60, YouTube ignores *all* of them. Only the first three appear above your video title.
* **Clickable Links:** External links only become clickable once your channel unlocks YouTube Advanced Features (via video verification, valid ID, or channel history) and must include `http://` or `https://`.
* **Policy Restrictions:** Tag stuffing (listing blocks of unformatted keywords), doxing, excessive profanity, and links to spam or prohibited sites violate YouTube's metadata policies.

#### Special syntax & formatting

YouTube uses simple inline syntax to trigger rich features in descriptions:

| Feature            | Syntax                          | Rules & Behavior                                                                                                                                                       |
| :----------------- | :------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Bold**           | `*text*`                        | No spaces between the asterisks and the text; avoid touching punctuation directly against the outer asterisks.                                                         |
| **Italics**        | `_text_`                        | Wrap words or phrases in single underscores.                                                                                                                           |
| **Strikethrough**  | `-text-`                        | Wrap words or phrases in single hyphens.                                                                                                                               |
| **Bullet Lists**   | `* Item`, `- Item`, or `+ Item` | Must be placed at the very start of a new line, immediately followed by a single space.                                                                                |
| **Video Chapters** | `0:00 Chapter Title`            | Must start with `0:00`, include at least **3 timestamps** in ascending order, and each chapter must be at least **10 seconds** long.                                   |
| **Mentions**       | `@ChannelHandle`                | Creates a clickable badge linking directly to that creator's channel.                                                                                                  |
| **Hashtags**       | `#Topic`                        | No spaces allowed; spaces break the tag.                                                                                                                               |
| **Corrections**    | `Correction:` + timestamp       | Adding `Correction:` on a line with a timestamp (e.g., `Correction: 1:45 - Fixed the audio`) triggers an interactive "View corrections" info card on the video player. |

> [!TIP]
> On desktop in YouTube Studio, you can also highlight text and use the formatting toolbar at the bottom of the description box to apply bold, italics, and strikethrough without typing symbols manually.

### Video production workflow

For those interested in knowing how I produce videos so that they can be consumed quickly while still being developed quickly without any editing at all, read this section.

1. Record a video with OBS (usually while live streaming)
1. Upload to YouTube using web interface
1. Add a simple title and description with three main hashtags
1. Copy the UID of video
1. Create a new empty YFM (`.md`) file under [data](data) named for UID of video
1. Wait for upload to complete
1. Task AI to fill the YFM file: it pulls the title and description from the YouTube page and transcribes the latest video in `~/Movies` locally (see [AGENTS.md](AGENTS.md))
1. Have AI add a summary and chapters (from the timestamps) to the description in the YFM file
1. Update the YouTube description to match, either by pasting it in or with `bin/yt-update <UID>` (see [Updating YouTube from the command line](#updating-youtube-from-the-command-line))

### Transcribing on WSL2 with a GPU

`bin/transcribe-gpu <file>...` transcribes recordings from WSL2 using the Windows build of [whisper.cpp](https://github.com/ggml-org/whisper.cpp) with Vulkan, which works with AMD GPUs and needs no `sudo`. On a Radeon RX 9070 XT with the `large-v3-turbo` model, about seven hours of recordings took about 32 minutes.

One-time setup:

1. Create `%USERPROFILE%\whisper-gpu` with `bin` and `models` folders.
1. Extract `whisper-v1.8.4-windows-vulkan-x64.zip` from [lemonade-sdk/whisper.cpp-rocm v1.8.4](https://github.com/lemonade-sdk/whisper.cpp-rocm/releases/tag/v1.8.4) into `bin`. This is not an official whisper.cpp release. The SHA-256 of the zip used here is `e0d20a0f92e31b98adc0faf71172efc810b701e6391a9d858ca045bff26f77cd`.
1. Download `ggml-large-v3-turbo.bin` from [ggerganov/whisper.cpp](https://huggingface.co/ggerganov/whisper.cpp) into `models`.
1. With [uv](https://docs.astral.sh/uv/) installed, create the Python environment that extracts the audio:

   ```sh
   uv venv --python 3.12 ~/whisper-work/venv
   uv pip install --python ~/whisper-work/venv/bin/python 'av<17'
   ```

`bin/yt-sync` and `bin/yt-draft` call it automatically on WSL2, so they need no `ffmpeg` or `whisper-cli` there. They do need [yt-dlp](https://github.com/yt-dlp/yt-dlp) and a JavaScript runtime:

```sh
uv tool install 'yt-dlp[default,deno]'
ln -s "$(uv tool dir)/yt-dlp/bin/deno" ~/.local/bin/deno
```

### Updating YouTube from the command line

`bin/yt-update <UID>` pushes the title and description (including chapters and hashtags) from `data/YT<UID>.md` to YouTube using the YouTube Data API. It is optional; everything else here works without it. It needs `bash`, `curl`, and [`jq`](https://jqlang.org) (`brew install jq`).

One-time setup, because changing a video requires OAuth as the channel owner (an API key is not enough):

1. In the [Google Cloud console](https://console.cloud.google.com) create a project.
1. Go to **APIs & Services → Library** and enable **YouTube Data API v3**.
1. Go to **APIs & Services → OAuth consent screen** (Google Auth Platform), choose **External**, and fill in the required fields. Add your own Google account as a test user.
1. **Publish the app** (set publishing status to "In production"). Left in "Testing", refresh tokens expire after 7 days. Google will warn that the app is unverified when you sign in; that is fine for your own use.
1. Go to **Credentials → Create credentials → OAuth client ID**, choose **Desktop app**, and download the JSON. (A **Web application** client also works if you add `http://127.0.0.1:8085` as an authorized redirect URI.)
1. Save the download outside the repo and lock it down:

   ```sh
   mkdir -p ~/.config/videos && chmod 700 ~/.config/videos
   mv ~/Downloads/client_secret_*.json ~/.config/videos/client_secret.json
   chmod 600 ~/.config/videos/client_secret.json
   ```

1. Run `bin/yt-update auth`. It opens your browser, you sign in as the account (or brand account) that owns the channel, and it saves the refresh token to `~/.config/videos/token.json`. You never copy a token by hand.

If the token is ever missing, expired, or revoked, `bin/yt-update` logs in again automatically. Set `YT_CONFIG_DIR` to use a different config directory.

Usage:

```sh
bin/yt-update -n <UID>   # dry run: only show the parsed title and description
bin/yt-update <UID>      # show current vs. new description, confirm, then update
bin/yt-update -y <UID>   # skip the confirmation prompt
bin/yt-update channel    # update the channel description from channel.md (same confirm step)
bin/yt-update privacy <file> [unlisted|public|private]   # set privacy for every ID in a file (-n previews)
bin/yt-update auth       # log in again and exit
```

`<UID>` can also be a data file name or path, such as `data/YT-RqoPoOQd7w.md`, which is the easy way to pass an ID that starts with `-` (a bare `-RqoPoOQd7w` is read as an option unless you write `--` first). `yt-enrich one` and `yt-sync srt2md` accept the same forms.

The script fetches the video's current metadata first and sends it back with only the title and description changed, so category and tags are preserved. Each update costs about 50 of the 10,000 daily API quota units. Never commit the credentials file.

### Checking that YouTube matches the repo (`bin/yt-check`)

`bin/yt-check` fetches every video in `data/` from YouTube (read-only) and reports any whose title, description or category differs from `data/YT<UID>.md`, that is not public, or that has no transcript. It exits non-zero if anything differs. Pass UIDs or data file paths to check just those.

### Backfilling a whole channel (`bin/yt-sync`)

`bin/yt-sync` builds `data/YT<UID>.md` (and `data/YT<UID>.srt`) for every video already on your channel. It only reads from YouTube; it never changes anything there (use `yt-update` for that). Anyone can use it for their own channel: do the one-time [OAuth setup](#updating-youtube-from-the-command-line) above, install the dependencies below, and run it from a clone of this repo.

```sh
bin/yt-sync list         # fetch every upload into a manifest (~/.cache/videos/manifest.json)
bin/yt-sync meta         # write data/YT<UID>.md with title, description, hashtags (never overwrites)
bin/yt-sync transcribe   # yt-dlp + ffmpeg + whisper-cli, adds timestamped transcripts (slow)
bin/yt-sync run          # list, meta, transcribe; safe to re-run, resumes where it left off
bin/yt-sync srt2md <UID> # rebuild a data file's transcript from its (hand-fixed) .srt
bin/yt-sync status       # counts
bin/yt-sync -l 5 run     # stop after 5 transcriptions (good for a first try)
bin/yt-sync launchd      # print a macOS launchd plist that runs `run` hourly in the background
```

Things worth knowing:

* **Privacy.** Public means in the database: by default only `public` videos are processed, because the data files are meant to be committed. List an ID in `include.txt` to prepare an unlisted video (for example one you are about to re-publish); `YT_PRIVACY=public,unlisted` includes every unlisted video. Private videos are never processed. Think before publishing text from unlisted videos.
* **YouTube bot checks.** If YouTube answers `yt-dlp` with "confirm you're not a bot", the run stops and tries again next time (nothing is marked failed). To get past it, export your YouTube cookies (Netscape format) to `~/.config/videos/cookies.txt` with mode 600; they are used automatically. Keep that file out of the repo. Downloads are paced with a short random pause to avoid triggering the check.
* **No speech.** A clip whisper hears no speech in gets a `(no speech detected)` line instead of being retried forever.
* **Time.** Transcription is the slow part, roughly 10x real time on Apple Silicon with the `base.en` model. Use `YT_MAX_MINUTES=60` to skip very long videos, or a smaller model via `YT_WHISPER_MODEL`.
* **Resumable.** A video that already has a timestamped transcript is skipped. A video that fails is recorded in `~/.cache/videos/failed/` and not retried until you delete its marker file.
* **Overrides.** `YT_CONFIG_DIR`, `YT_CACHE_DIR`, `YT_DATA_DIR`, `YT_WHISPER_MODEL`.
* **Not committed for you.** It only writes files; review and commit them yourself.

Extra dependencies for this script: [`yt-dlp`](https://github.com/yt-dlp/yt-dlp) (`brew install yt-dlp`) in addition to the tools under Dependencies below.

### Backing up the pipeline state (`bin/yt-state`)

Every decision (approved, rejected, skipped, published), the AI triage, review notes, enrich markers, the original descriptions from before enrichment, and the transcripts of dropped videos live in `~/.cache/videos`, outside Git. `bin/yt-state` keeps that from being lost to a disk failure or a new machine:

```sh
bin/yt-state list         # what would be saved (about 1,900 files, a few MB)
bin/yt-state save -p      # copy to $YT_STATE_DIR, commit, and push
bin/yt-state restore      # copy it back into the cache on a new machine
```

`YT_STATE_DIR` defaults to `~/repos/github.com/rwxrob/videos-state`, which should be a **private** repository: the state includes transcripts and notes for videos that are private. `save` refuses to run if that repository is not private. It leaves out what can be rebuilt (the manifest, `drafts/`, logs) and never copies `~/.config/videos` (`client_secret.json`, `token.json`); keep those in a password manager. After restoring, run `bin/yt-sync list` to rebuild the manifest, and `bin/yt-update auth` if the token is gone.

### Enriching with AI (`bin/yt-enrich`)

`bin/yt-enrich` uses Claude (`claude -p`, no tools, no saved session) to turn each transcript into a better description: a short summary merged with the original description, chapters, hashtags (best three first), and a `## Category`. It never touches YouTube.

```sh
bin/yt-enrich one <UID>   # enrich a single video
bin/yt-enrich run         # enrich up to 10 videos not yet done (YT_ENRICH_MAX, -l N)
bin/yt-enrich status      # counts
bin/yt-enrich launchd     # print a macOS launchd plist that runs `run` hourly
```

Videos listed in `disclaimers.txt` (opinion or status videos from the past) get "From {YYYY}. I may have changed my mind on some of this." as the first line of the description. Results are written to `data/YT<UID>.md` and committed, one commit per video, on the current branch (only that file is committed). Output is validated (chapters start at 0:00, at least 3, at least 10 seconds apart, within the 5,000-byte limit, category from YouTube's list) and retried once. Review with `git log`, then publish a video with `bin/yt-update <UID>`.

### Dependencies

Transcription runs entirely locally; no accounts or API keys are needed. Only `bin/yt-update` talks to YouTube.

* **[OBS](https://obsproject.com)** records the video (usually while live streaming).
* **[Homebrew](https://brew.sh)** installs the tools below on macOS.
* **[ffmpeg](https://ffmpeg.org)** extracts 16 kHz mono WAV audio from the video file (`brew install ffmpeg`).
* **[whisper-cpp](https://github.com/ggml-org/whisper.cpp)** provides `whisper-cli`, which transcribes the audio locally (`brew install whisper-cpp`).
* **[ggml-base.en model](https://huggingface.co/ggerganov/whisper.cpp)** is the Whisper model `whisper-cli` loads (about 141 MB). Larger models are more accurate with technical terms.
* **An AI coding agent** fetches the title and description from the YouTube page and fills the YFM file (see [AGENTS.md](AGENTS.md)).

### Support

If you find this useful, I'd rather you [sponsor me on GitHub](https://github.com/sponsors/rwxrob) than any other way, because GitHub doesn't take a cut of sponsorships. More ways to support are at [linktr.ee/rwxrob](https://linktr.ee/rwxrob).

### Future plans

* Review the unlisted (about 2,050) and private (about 150) videos with AI and decide which, if any, to make public; only public videos are in this database until then (`yt-sync` skips the rest by default)
* Have AI add summaries and chapters to the back-filled data files, then push them with `yt-update` (the files themselves come from `yt-sync`)
* Write an ALE linter for the YouTube-flavored Markdown in descriptions and data files (see the [limitations](#core-limitations) above)
* Try a larger Whisper model for better accuracy on technical terms
* Create an MCP that's based on the data and transcriptions from all published videos
* Command-line tool and web frontend that fronts the MCP for queries against video data.
