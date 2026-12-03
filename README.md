# 🎵 Muussiqa Bot (@Muussiqa_bot)

A simple Telegram music bot written in Python with `python-telegram-bot`.

**Features**
- `/start` welcome, `/help` instructions, `/language` (O'zbekcha / English), `/search`
- Type any song or artist name to search
- Song info (artist, album, genre, year, length) with cover art
- Official listening links: Apple Music, Spotify, YouTube Music
- Official 30-second preview clip
- Users can send audio files; the bot shows their details and can search for them

Song data comes from the free Apple iTunes Search API (no API key needed).

## 1. Create the bot on Telegram
1. Open **@BotFather** in Telegram and send `/newbot`.
2. Name: `Muussiqa Bot`, username: `Muussiqa_bot` (it must end in "bot"; if taken, BotFather will ask for another).
3. Copy the **token** BotFather gives you.

## 2. Install (Python 3.10 or newer)
```bash
cd muussiqa-bot
python -m venv venv

# Windows:
venv\Scripts\activate
# macOS / Linux:
source venv/bin/activate

pip install -r requirements.txt
```

## 3. Add your token (securely)
Copy `.env.example` to `.env` and paste your token:
```
BOT_TOKEN=123456:ABC-your-real-token
```
**Never share the token or upload `.env` to GitHub.** If you use git, add `.env` to `.gitignore`.
If the token ever leaks, revoke it with `/revoke` in @BotFather.

## 4. Run
```bash
python bot.py
```
Open @Muussiqa_bot in Telegram and send `/start`. Press `Ctrl+C` to stop.

## Customize
- All texts are in the `TEXTS` dictionary at the top of `bot.py`. Edit them or add a new language there.
- The number of search results is the `limit` value in `itunes_search`.
