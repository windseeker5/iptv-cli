# KDTV CLI (`kdtv`)

One program for live TV, movies, series, YouTube, recordings, restreams and
downloads: the screen, the commands, the recorder, the timers' jobs and JP's
toolbox for the OMT site.

## Run it

```bash
cd rust && cargo build --release          # the program: target/release/kdtv
install -Dm755 target/release/kdtv ~/.local/bin/kdtv
cp kdtv.example.toml ~/.config/kdtv/kdtv.toml   # then set cli_dir
kdtv                                      # the full-screen interface
kdtv --help                               # every command; add --json for scripts
kdtv schedule repair                      # after installing: point the recording timers here
```

## The screen

A menu on the left, the list in the middle, details and action buttons on the
right, and a status bar (REC, RESTREAMING, downloads) at the bottom. `?` shows
every key; the bottom-right corner always shows the keys that work right now.

| # | Section | What | Keys |
| --- | --- | --- | --- |
| 1 | Search | live, movies, series and YouTube in one box | type · ↵ open |
| 2 | My list | what you saved: channels (what's on, time left), movies and series together | f remove · channel: ↵ watch · r record · n next · s restream · x stop restream |
| 3 | All | the provider's lists: Live, Movies, Series, then its categories; ♥ marks what's saved | f save · movie: ↵ watch · d download · series: [ ] season · d / s / D download episode, season, all |
| 4 | YouTube | search, watch, download | ↵ watch · d video · D best (4K, for Resolve) · a audio |
| 5 | Recordings | now, schedules, recent | x stop · space pause · d delete · c clear recent (the videos stay) |
| 6 | Downloads | the queue, one at a time; saved in USB_DOWNLOADS_PATH, a desktop notification when each is done or fails | x cancel · c clear finished (and the partial files of failed ones) |
| 7 | Library | what kdtv saved: recordings, downloads, YouTube | ↵ play · d delete the file (asks first) |
| 8 | Account | provider login, subscription, lists | u update list · g update guide · p password · e edit |
| 9 | Status | services, folders, today's log | |

Other commands worth knowing: `kdtv refresh [--guide | --everything]`,
`kdtv check`, `kdtv web`, `kdtv youtube <words>`, `kdtv download series <id> --season 3`.

Your provider allows **one connection**. Playing, recording or restreaming while
something else holds it asks first; a schedule that overlaps another is refused;
"record now" ends before the next scheduled recording; provider downloads pause
by themselves while a recording or restream runs, then resume. When the provider
cuts a download mid-file, it waits a minute and picks up where it stopped (up to 5 times).

No Nerd Font on a terminal (a Pi console)? Set `icons = false` in `kdtv.toml`.

## On the road: a laptop or a Raspberry Pi

`kdtv` runs on its own there: no Docker, no Jellyfin, no NGINX. It records to a
local folder and restreams by itself (a phone or TV on the same Wi-Fi opens the
address it shows).

```bash
# 1. What it needs (Raspberry Pi OS / Debian names)
sudo apt install git ffmpeg curl mpv
pipx install yt-dlp                     # or: sudo apt install yt-dlp
curl https://sh.rustup.rs -sSf | sh     # Rust, to build kdtv on the Pi itself

# 2. The code and your login
git clone https://github.com/windseeker5/iptv-cli.git ~/kdtv/cli && cd ~/kdtv/cli
cp .env.example .env                    # then put in IPTV_SERVER_URL / USERNAME / PASSWORD

# 3. Build kdtv (a few minutes on a Pi 4 or 5)
cd rust && cargo build --release && install -Dm755 target/release/kdtv ~/.local/bin/kdtv && cd ..
mkdir -p ~/.config/kdtv && cp rust/kdtv.travel.example.toml ~/.config/kdtv/kdtv.toml

# 4. Download your lists, check, go
kdtv refresh --everything
kdtv check
kdtv
```

`kdtv check` lists what's ready and what's missing. For timers to record while
you're logged out: `sudo loginctl enable-linger $USER`. No Nerd Font on a Pi
console: `icons = false` in `kdtv.toml`.

## Windows: kdtv lite

For a friend or family member on Windows: watch, record now, schedule and
download, with their own provider account. No JP, restream, Jellyfin, Discord,
Docker or YouTube (so the zip carries no yt-dlp to keep up to date and sign).

- **Get it**: the zip from GitHub Releases (`kdtv-windows.zip`): `kdtv.exe`
  with FFmpeg and mpv inside, plus `cheatsheet.pdf` (every key, kdtv and the
  player, on one printable page; made from `windows/cheatsheet.html`). Unzip,
  double-click `kdtv.exe`.
- **First launch**: a screen asks for the provider's server, username and
  password, checks them and downloads the lists. `e` in Account changes them.
- **Files**: login and lists in `%LOCALAPPDATA%\kdtv`; recordings in
  `Videos\kdtv`, downloads in `Videos\kdtv\Downloads`.
- **Background work**: recordings and downloads are kdtv's own hidden
  processes (`jobs.rs`), so they keep going when kdtv closes.
- **Schedules**: no timers. kdtv starts them itself while it is open (and keeps
  the PC awake for them); the status bar says "keep kdtv open", and `q` asks
  first when one is coming. kdtv also updates the guide when it's older than 12 h.
- **Build and test**: `.github/workflows/windows.yml` builds on a Windows
  machine, runs the tests, packs the zip (`windows/package.ps1`) and tests it
  end to end against a pretend provider (`windows/test/`). A tag `windows-vN`
  publishes the release.
- **Signing**: Windows 11's Smart App Control blocks unsigned programs. With
  the repository variable `WINDOWS_SIGNING=on`, a release signs kdtv, FFmpeg,
  FFprobe and mpv with Ken's Azure Artifact Signing account (`kdtv-signing`,
  certificate profile `kdtvwindows`), signing in through the GitHub environment
  `signing`. Timestamped signatures stay valid after the subscription ends;
  turn the variable off then, or releases fail at signing.

The same mode runs on Linux with `profile = "lite"` in `kdtv.toml`, which is
how to try the Windows behaviour here.

## Retiring the NGINX container

`kdtv web` does everything NGINX does for the restream: it serves `/hls`, the
`/live` pages and `iptv.m3u` from `nginx/html`, on the same port (8080), with the
same headers, and writes the same `hls_access.log` lines OMT and tv-counter read
to count viewers. So Caddy, OMT and the Android app don't change.

JP restreams through `kdtv` too, so the switch is only configuration:

1. `restream_via = "kdtv"` and `hls_dir = "../cli/nginx/hls-kdtv"` in `kdtv.toml`
2. `docker compose stop nginx-rtmp` (DEV folder), then remove its block from
   `docker-compose.yml` (keep a backup)
3. install and start `systemd/kdtv-web.service`
4. open https://live.dresdell.com and start a restream to check

## How the code is laid out

| File | Job |
| --- | --- |
| `main.rs` | the commands (`kdtv record`, `kdtv schedule add`, `kdtv youtube`, …) |
| `config.rs` | reads `kdtv.toml` and the CLI's `.env` |
| `db.rs` | the channel/movie/series database; game-channel names |
| `record.rs`, `schedules.rs` | record now, stop, schedules and their `kdcli-rec-*` timers |
| `recorder.rs`, `pipeline.rs`, `diary.rs`, `notify.rs` | the recorder: FFmpeg with retries, convert/join/place in Jellyfin, the run diary, Discord and Jellyfin calls |
| `preflight.rs`, `maxim.rs`, `qmjhl.rs` | the pre-flight check before recordings; Maxim's UMass schedule and Justin's Océanic schedule (QMJHL) for JP |
| `jp/` | JP: `tools.rs` (MCP server), `actions.rs` (proposals and Confirm), `eyes.rs` (owner's read-only checks), `runner.rs` (the OMT socket), `prompt.rs` |
| `restream.rs` | restream unit `kd-restream` (FFmpeg → NGINX-RTMP) |
| `downloads.rs` | download queue + worker unit `kd-downloads` (curl, yt-dlp) |
| `youtube.rs`, `provider.rs`, `refresh.rs` | YouTube search, series episodes, channel list and guide downloads |
| `web.rs`, `player.html` | the restream web server (replaces NGINX) and its player page |
| `check.rs` | `kdtv check`: is this machine ready? |
| `library.rs`, `runs.rs`, `status.rs`, `favorites.rs` | reading what's on disk |
| `jobs.rs`, `systemd.rs` | background jobs: systemd units at home, kdtv's own processes on Windows (lite) |
| `os.rs` | what Linux and Windows do differently: processes, keeping the PC awake, home folder |
| `play.rs`, `log.rs` | helpers: mpv, the JSON event log |
| `tui/` | the screen: one file per section, `modal.rs` for pop-ups, `theme.rs` for the look, `setup.rs` for the first-launch login |

Everything is logged as one JSON line in `data/logs/kd/kd-YYYY-MM-DD.jsonl`, with
the provider login removed.
