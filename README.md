# grok-bot-content-studio

Notes and working rules from a one-person AI content studio run with [Grok Bot](https://grok.com).

This repository is a public write-up, not a product. I do not write code. I built a team of Grok Bots from my phone and use them to find topics, draft scripts, and produce short videos. The pages and skills here are the parts I can share honestly.

If you arrived from my [Grok for Builders](https://grok.com/builders) application, this is the work I pointed to.

**English is first. A Chinese version follows in [README.zh-CN.md](README.zh-CN.md).**

---

## Who I am

I'm Sheng Gao ([@allenxi01041037](https://x.com/allenxi01041037)). I'm not a programmer. I work mainly from a phone, with Douyin, WeChat, X, and Grok Bot. The goal is simple: let AI do the repetitive craft work — writing, editing, voiceover — so one person can ship video content consistently.

I started using Grok Bot in October 2026. On 14 October I posted that I had built a 14-bot team from my phone in one week: a daily X digest, fact-checks, short videos, and manager bots for Grok Build, Codex, and Claude Code. By early December a review of the whole team counted about 28 bots. That count may have changed since; I will update it if it does.

[The October 14 post](https://x.com/allenxi01041037/status/2110514662421004328)

---

## How the team is organized

One manager bot takes my requests, breaks them into jobs, and assigns them. Specialist bots each own one kind of work. I am the last approval step. Nothing is sent, published, spent, or deleted unless I say yes.

```mermaid
flowchart TD
  Sheng[Sheng: human approval]
  Kitty[Kitty: manager]
  Sheng -->|assigns work| Kitty
  Kitty --> TR[Topic Radar]
  Kitty --> SM[Script and research managers]
  Kitty --> VS[Video Studio]
  Kitty --> CR[Content reader]
  Kitty --> DL[Downloader]
  Kitty --> Style[Style stand-in]
  Kitty --> Backup[Free-model backup]
  SM --> GB[Grok Build manager]
  SM --> Agy[Gemini manager]
  SM --> Codex[Codex manager]
  SM --> CC[Claude Code manager]
  TR -->|topics that passed the rules| SM
  SM -->|approved script| VS
  VS -->|draft only| Sheng
```

The hand-off format is fixed. Every assignment carries six items; every report carries four. The full standard is in [docs/bot-handoff.md](docs/bot-handoff.md). If a job fails two rounds, the bot stops and comes to me instead of retrying.

### One-line duties

| Bot | One-line duty |
|---|---|
| Kitty | Manager: takes a task, breaks it down, assigns it, and checks the result |
| Topic Radar | Daily short-video topic ideas from public posts on X |
| Video Studio | Short videos and covers |
| Content reader | Pulls text and transcripts from a link |
| Downloader | Fetches audio or video for research or production |
| Style stand-in | Drafts posts in a studied writing style |
| Free-model backup | Light text jobs, plus a daily check of free models |
| Grok Build manager | Command-line work with Grok Build |
| Gemini manager | Summaries, translation, research, and later also scripts |
| Codex manager | Code, scripts, and data |
| Claude Code manager | Fallback command-line agent; also runs skills |
| dr eggbot v2 | Designs and adjusts bots |

Other bots exist or existed (for example older X-feed bots that have been merged). The table lists the ones that do the daily work.

---

## A real pipeline: topic to script to film

This is the path that actually runs, not a design sketch.

1. **Topic Radar** wakes on its own daily routine (since 24 October 2026, around 09:00 Beijing time, weekends included). It reads only public posts on X from the last three days, from accounts I follow plus a few search queries. There is a cap of about 60 X calls per run.
2. A script on free models does the heavy breakdown, so the bot itself only checks the result. Chat replies are at most three lines plus a file path. If nothing qualifies, it stays silent.
3. Before delivery, every topic must pass three hard rules I set:
   - free methods only;
   - every topic has an original post link, and the link opens;
   - every topic has concrete steps, a case, or numbers — not vague opinions.
   Only then does the bot end with "rules check: passed".
4. Daily reports and a log of used topics have been saved since 18 October 2026, so the same angle is not offered twice. A later rebuild of this routine, which moved the breakdown step off the bot, cost $0 in extra spend.
5. An approved topic is handed off for a spoken script (the owner bot for scripts has changed over time; I route by job type rather than always using the same one).
6. **Video Studio**, or a special production run, turns the script into a film. Music and sound effects come only from free, commercially usable sources (see the `free-media-search` skill). A credits file is generated with the film.
7. I review a draft. Nothing is published without my approval.

I have not published a finished film from this pipeline yet, so I am not attaching a public video link. What I can point to is a completed internal sample: a 1080×1920, 30 fps, 115.3-second vertical film, now at its fifth cut. Grok Bot wrote the first build and editing scripts. A second model took over editing decisions and reviewed each cut on its own. The review caught a real problem: in cut 4 the closing line was on screen for only one second. The fix went into cut 5.

---

## Safety rules

These are standing rules for every bot, not optional manners.

- Anything that sends a message, publishes, spends money, or deletes is drafted first and waits for my yes.
- One assignment, one job. The six-item dispatch and four-item report are required; if any item is missing, the receiving bot asks before starting.
- After two failed rounds, stop and tell me. Do not keep retrying.
- Long material is saved to a file. Chat carries the conclusion and the path, not a wall of text.
- Only free, commercially usable media is used in films, with an attribution list. I do not log into stock sites or buy paid clips for this pipeline.
- I do not publish other people's private information, and this repository does not contain sign-in details, credentials, or private machine addresses.

---

## What I learned, and feedback for Grok Bot

In early December 2026 I had a bot read all 24 official guides at [grok.com/guides/bot](https://grok.com/guides/bot) and compare them with my team (28 bots at the time). The findings were concrete, and I acted on some of them.

- **A team of bots starts to overlap fast.** Mine grew from 14 to about 28, and in under two months I had four overlapping X-reading feeds that had been idle for about five weeks, two generations of the same bot, and a bot with an empty description. I merged three of the feeds into Topic Radar's daily run plus one weekly roundup. A simple inventory view — last time each bot did work, which routines are running, whether anyone reads the output — would make this obvious sooner.
- **A non-coder needs one small step at a time.** Long, dense text is hard for me to take in, so every bot of mine replies with at most three lines plus a file path. Long tasks work better when they lead with the conclusion and the next step, and put details in a file.
- **I had to write quota rules myself.** I wrote a shared list of quota-saving rules and moved heavy work to free models. Showing rough use per bot and per routine would help people without a technical background decide what to cut.
- **Consistency across shots is the costly part of video.** The same person, outfit, or prop changing between shots is the biggest cause of rework in my films. An easier way to lock a reference would help.
- **Approval on a phone works well.** I do most things from my phone. "Draft first, run only after I say yes" suits people who don't write code. I would like that to stay.

If these notes are useful, reuse the hand-off standard and the three topic rules. Please do not treat the bot count or the unpublished film as a claim of scale. They are what I actually ran.

---

## What's in this repository

| Path | What it is |
|---|---|
| [docs/bot-handoff.md](docs/bot-handoff.md) | The six-item dispatch and four-item report standard |
| [skills/](skills/) | Sanitized copies of four shared skills I wrote for this studio |
| [LICENSE](LICENSE) | MIT, copyright allen520kitty |

The skills are `bot-handoff`, `free-media-search`, `free-model-offload`, and `voicestudio-draft-tts`. Paths and environment-specific details were removed or generalized before publishing. They are not official xAI or Cursor skills, and they do not include third-party skill packs.

Tools I installed and tried on a shared machine, but did not copy into this repository, include a free Kaggle T4 image command (one 512×768 test image took 159 seconds end to end, about 16 seconds of that in generation; the safety checker stays on; prompts use fictional people only), video2seedance, [kanvis-director](https://github.com/Kanvis-chen/kanvis-director) (MIT), and motion-skill for 15-second animated clips. I always try the free open-source route first.

---

## License

[MIT](LICENSE) © 2026 [allen520kitty](https://github.com/allen520kitty)
