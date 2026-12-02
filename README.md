# Telegram HLS / Direct Link Downloader Bot

Send the bot a direct file link or an HLS (`.m3u8`) link. It downloads (or converts to MP4 with ffmpeg) and replies with a **Download button**. Includes a status dashboard that auto-refreshes every 5 minutes.

## Project layout

```
bot.py              Bot + web server (main entry point)
config.py           All settings (env vars / .env)
messages.py         Telegram message templates
webui.py            Template renderer for the dashboard
utils.py            Small helpers
templates/status.html   Bot status dashboard template
requirements.txt    Python dependencies
Dockerfile          Python 3.12 + ffmpeg image
render.yaml         Render blueprint
.env.example        Example local configuration
```

## Usage

```
https://example.com/video/master.m3u8
https://example.com/file.zip my_custom_name
```

Commands: `/start`, `/help`, `/status`

## Deploy on Render (from GitHub)

1. Create a bot with [@BotFather](https://t.me/BotFather) and copy the token.
2. Push this folder to a GitHub repository.
3. On Render choose **New → Blueprint**, select the repo (it reads `render.yaml`).
4. Enter `BOT_TOKEN` when prompted and deploy.
5. Open your Render URL to see the dashboard; `/health` is the health check, `/api/status` returns JSON.

A Dockerfile is used so ffmpeg and Python 3.12 are installed (Render's native Python runtime has no ffmpeg).

## Configuration

| Variable | Default | Description |
|---|---|---|
| `BOT_TOKEN` | – | Telegram bot token (**required**) |
| `BASE_URL` | `RENDER_EXTERNAL_URL` | Public URL used for Download buttons |
| `ALLOWED_USERS` | empty (everyone) | Comma-separated Telegram user IDs |
| `MAX_FILE_MB` | 4096 | Max file size in MB; `0` = unlimited |
| `FILE_TTL_MIN` | 60 | Minutes a download link stays valid |
| `JOB_TIMEOUT_MIN` | 180 | Per-job timeout |
| `MAX_CONCURRENT` | 2 | Simultaneous jobs |
| `SEND_TO_TELEGRAM` | true | Also upload to chat if ≤ 49 MB |
| `REFRESH_SECONDS` | 300 | Dashboard auto-refresh |
| `KEEPALIVE_SECONDS` | 600 | Self-ping interval |

Edit `messages.py` to change bot replies and `templates/status.html` to restyle the dashboard.

## Run locally

```bash
pip install -r requirements.txt   # ffmpeg must be installed
cp .env.example .env              # put your BOT_TOKEN in it
python bot.py                     # dashboard: http://localhost:8080
```

## Notes

- Telegram's standard bot API only accepts uploads up to ~50 MB, so larger files are delivered through the Download button.
- Render's free tier sleeps after ~15 min without traffic and has small, temporary disk. For true 24/7 and multi-GB files use a paid instance with a disk, or add an external pinger (e.g. UptimeRobot) on `/health`.
- Set `ALLOWED_USERS` so strangers can't use your bandwidth.
- Only download content you have the right to download.
