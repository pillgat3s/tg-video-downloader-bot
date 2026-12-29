# tg-video-downloader-bot

## Hosting & backups

- Repo: https://github.com/pillgat3s/tg-video-downloader-bot (public, kept public on purpose).
- Production: Railway project `pilly-video-bot`, deployed from branch `main`.
- Branch `pi` is the Raspberry Pi version (home server `pi-server`, systemd service; see the pi-server folder's HANDOVER.md). It differs from `main`: no /text, an SD/HD quality switch in /settings (SD default on the Pi via PREFER_H264=1), configurable x264 speed (X264_PRESET/X264_THREADS) and longer Telegram timeouts. Pushing `pi` does not deploy anywhere; Railway only follows `main`.
- The `beta` branch used to run as Railway project `video-bot-BETA`. It was taken down on 2026-12-14 because it was barely used (one message in its last week). The `beta` branch still exists; to bring it back, create a new Railway project from that branch with the same env vars as `pilly-video-bot`.
- Note: httpx INFO logs print the full Telegram API URL, which includes the bot token, into the Railway logs. Set the `httpx` logger to WARNING to stop that.
- Vault note: `/Users/andri/core/Projects/tg-video-downloader-bot/tg-video-downloader-bot.md`.
