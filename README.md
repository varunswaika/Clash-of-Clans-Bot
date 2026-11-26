# Clash of Clans Base Layout Bot

> **Archived.** No longer maintained. This repository is kept as a record and is read-only.

A Python Discord bot that shares Clash of Clans base layouts. A separate collector script reads YouTube videos that list base layouts, pulls the layout links from each video's description, grabs a still frame of each base from the video, and stores the results for the bot to post.

## Why it is interesting

- The collector (`collector.py`) works from `videos.json`, an export of a Discord channel where YouTube base-layout videos were posted. For each video it uses the YouTube Data API (through `pafy`) to read the description, finds Town Hall 14 layout links (`link.clashofclans.com/...OpenLayout&id=TH14...`) and the `mm:ss` timestamps with regular expressions, and then uses OpenCV to read a frame from the video stream at each timestamp and save it as `images/base<n><time>.jpg`.
- Everything it finds is appended to `base_array.json` (title, layout links, timestamps, image names), which is the bot's only data source.
- The bot (`main.py`) answers `!base` by picking a random video from `base_array.json` and posting its title, then each layout link next to its screenshot, and answers `!hello` with a greeting. The screenshots are linked from a separate GitHub repository under an old account name, so those image links may no longer work.

## Run it

The bot needs Python 3.9 (see `runtime.txt`) and discord.py 1.7.3 (see `requirements.txt`):

```bash
pip install -r requirements.txt
export DISCORD_TOKEN=your-discord-bot-token
python main.py
```

The `Procfile` runs the same command as a Heroku worker.

The collector needs extra packages, a YouTube Data API key and an `images/` directory. It skips the first 794 videos in `videos.json` (hard-coded), and `pafy` relies on `youtube-dl`, which may no longer work with YouTube:

```bash
pip install pafy youtube-dl opencv-python
export YOUTUBE_API_KEY=your-youtube-api-key
mkdir -p images
python collector.py
```

## Tech

Python, discord.py, pafy (YouTube Data API), OpenCV.

## Context

Personal project, January 2022.

## License

MIT, see LICENSE.
