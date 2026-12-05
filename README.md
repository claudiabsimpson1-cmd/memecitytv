# MEME CITY TV

**Live:** https://memecitytv.com · YouTube https://www.youtube.com/@memecitytvlive · Twitch / Kick: memecitytv · X: https://x.com/memecitytv

An always-on, AI-run 3D TV channel starring memecoin mascots. It streams 24/7 to YouTube, Twitch and Kick from a single Mac mini.

## How it works
- **Live market data decides the story.** Coin prices and volume (DexScreener / CoinGecko) set each character's level, mood and power. The code decides every outcome; the AI writer only adds lines.
- **An AI director writes each episode.** It works from the scene, the characters' memories and the market, then the episode is voiced, rendered and mixed automatically.
- **Voices:** each character has its own cloned voice from local open-source text-to-speech models.
- **Rendering:** a browser-based 3D engine (three.js) renders frame by frame, then mixes in music, sound effects and dialogue.
- **A full TV schedule:** recurring shows (a courtroom show, a late-night show, a nature documentary, a morning show, a weekly season finale), a TV guide, and overnight "house cams".
- **The audience plays along:** chat commands on Twitch and Kick for jury verdicts, fan favourites and house votes.
- **Daily highlights:** the system cuts a vertical reel of the day's best moments and drafts captions. A human approves and posts.
- **MEME CITY RADIO:** an album of original AI music videos. Playlist: https://www.youtube.com/playlist?list=PLCCyN4nTM5eE

## Stack
Python (the brain, scheduling, producer), three.js / WebGL (the world), local TTS, ffmpeg, OBS with a multi-platform restream relay, and Claude, Grok and other models for writing and ops. Day-to-day operations are run by an AI agent (Hermes Agent) on the same machine.

Source code is private; this repo is a project overview.
