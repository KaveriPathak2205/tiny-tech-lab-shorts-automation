# Tiny Tech Lab: AI-Powered YouTube Shorts Automation

**An AI production pipeline that turns a one-line topic into a researched, fact-checked, narrated and rendered YouTube Short, with a person approving every important step.**

It runs the YouTube channel **Tiny Tech Lab** ("technology explained simply"), publishing one Short a day, and runs entirely on a single Windows laptop with no GPU.

> This repository documents the product. The source code is private.

## Demo

<!-- Drag the demo video into this spot when editing the README on GitHub -->
_Demo video: from a Telegram request to a finished Short._

---

## Contents

- [The problem](#the-problem)
- [What it does](#what-it-does)
- [How it works](#how-it-works)
- [The creator's experience (Telegram)](#the-creators-experience-telegram)
- [Human in the loop](#human-in-the-loop)
- [Lifecycle of a Short](#lifecycle-of-a-short)
- [Making AI output reliable](#making-ai-output-reliable)
- [Video production](#video-production)
- [Publishing](#publishing)
- [Series and playlists](#series-and-playlists)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Privacy and security](#privacy-and-security)
- [Status and roadmap](#status-and-roadmap)
- [What I learned](#what-i-learned)

---

## The problem

A daily Shorts channel needs a research, script, voice-over, edit, title, thumbnail and upload for every single video. Done by hand, that's 2-3 hours per Short, which makes a one-a-day schedule unrealistic for one person.

Fully automated "AI content farms" solve the time problem but create worse ones: made-up facts, generic content and channels that get flagged. The goal was a middle path: **automate the repetitive work, and keep a human in charge of every decision that affects quality or trust.**

## What it does

| Step | Done by the system | Done by the creator |
| --- | --- | --- |
| Find topics | Suggests a weekly slate of 7 topics from the channel's content pillars | Picks the ones worth making |
| Research and write | Gathers sources, writes a 20-60 second script, fact-checks each claim | Approves, asks for a rewrite, or supplies their own script |
| Produce | AI narration, animated scenes, captions, background music, render | Watches the result |
| Package | Title options, description, hashtags, cover image | Approves, or sets their own title |
| Publish | Schedules into the daily 18:30 slot, groups series into playlists | Final approval before anything goes live |

Result: the creator's work per Short drops from hours to **a few taps in Telegram**.

## How it works

```mermaid
flowchart LR
    A[Topic or series request<br/>via Telegram] --> B[Research<br/>Wikipedia sources]
    B --> C[LLM writes script<br/>Gemini, local Ollama fallback]
    C --> D[Fact-check each claim<br/>against sources]
    D --> E{Creator approves<br/>script}
    E -- rewrite --> C
    E -- approve --> F[AI voice<br/>Kokoro TTS]
    F --> G[Storyboard and render<br/>FFmpeg, 1080x1920]
    G --> H[Title, description,<br/>hashtags, cover]
    H --> I{Creator approves<br/>video}
    I -- redo --> F
    I -- approve --> J[Scheduled publishing<br/>YouTube]
```

## The creator's experience (Telegram)

Everything is controlled from a private Telegram bot, so the channel can be run from a phone.

| Command | What it does |
| --- | --- |
| `/series topic 5` | Plans a 5-part series (becomes a playlist) |
| `/series topic \| part 1 \| part 2 \| ...` | A series with parts the creator chooses |
| `/series` · `/series list` | Series ideas · progress of current series |
| `/script N` + narration | Use the creator's own words for a video; the system still fact-checks and produces it |
| `/title N Your title` | Override the generated title |
| `/status` | How many videos are at each stage |
| `/calendar` | What publishes when |
| `/retry` · `/retry N` | Retry failed videos |
| `/kit N` | Resend a video's upload kit |
| `/youtube` | Check the YouTube connection |

Every approval arrives as a message with buttons (Approve, Rewrite, Redo video, Reject), so most days need no typing at all.

## Human in the loop

The system never publishes on its own. There are three checkpoints:

1. **Topic:** the creator chooses what gets made.
2. **Script:** the creator sees the script together with its fact-check results before any production starts.
3. **Final video:** the creator watches the finished Short, with its title and cover, before it's scheduled.

`require_human_approval` is on by default, and automatic publishing stays off until the YouTube API audit is passed and the creator opts in.

## Lifecycle of a Short

Each video moves through a strict state machine, so the system always knows what to do next and nothing is skipped or done twice. Every change is logged.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> idea
    idea --> approved_topic
    approved_topic --> scripted
    scripted --> fact_checked
    fact_checked --> voiced
    voiced --> rendered
    rendered --> packaged
    packaged --> awaiting_approval
    awaiting_approval --> approved
    approved --> uploaded
    uploaded --> published
    published --> measured
    awaiting_approval --> rejected
    rejected --> approved_topic: re-script with note
    awaiting_approval --> fact_checked: redo video
    scripted --> approved_topic: rewrite
```

Any working step can fail into an `error_<step>` state, from which it can be retried or archived.

## Making AI output reliable

- **Fact-checking:** scripts are split into individual claims, and each one is checked against its sources. Claims that can't be verified are flagged for the creator instead of being silently published.
- **Model fallback chains:** each task tries a list of models in order (several Google Gemini models, then a local Ollama model on the laptop), so a rate limit or outage doesn't stop production.
- **Free-tier budgeting:** the system tracks requests per model per day and stops calling a model before hitting its free limit. Every LLM call is logged for cost and quality review.
- **Automatic retries:** temporary failures (network drops, rate limits) are retried automatically after 30 minutes, up to 3 times. Real errors are reported in Telegram with a one-tap Retry.
- **Self-healing:** a scheduled task checks every 5 minutes that all services are running and restarts any that stopped. A daily health check and database backup run automatically.

## Video production

- **Format:** vertical 1080x1920 at 30 fps, 20-60 seconds depending on the series.
- **Voice:** Kokoro text-to-speech running locally, with a custom blended voice for a consistent channel identity, normalised to streaming loudness (-16 LUFS).
- **Visuals:** a storyboard turns the script into scenes with diagrams, icons and on-screen key phrases, then FFmpeg renders the video.
- **Speed:** about 1-3 minutes per Short on a laptop CPU (no GPU).
- **Packaging:** generated title options, a description, hashtags and a cover image in the channel's style.

## Publishing

- Shorts are scheduled into a daily publishing slot (18:30 Gulf Standard Time).
- The YouTube Data API is connected with OAuth 2.0. Until a project passes Google's API audit, YouTube keeps every API upload private, so the system also produces an **upload kit** (video, title, description, tags, cover) for a 1-minute manual upload. After uploading, the creator pastes the link in Telegram and the video is tracked from then on.
- The app has its own home page, privacy policy and terms, as Google requires for OAuth verification.

## Series and playlists

Multi-part series are first-class: the system plans the parts, writes each episode so it builds on the previous one but still stands alone, numbers them (Part 1/5, 2/5...) and groups them into a playlist. Examples: *Semiconductors*, *NFC and RFID*, and a full beginner learning path, *From Zero to AI PM*.

## Content strategy

Content is organised into five pillars (Everyday tech decoded, AI without the hype, The invisible internet, Follow the money, Why it's designed that way) and recurring series formats with set lengths, all configurable in one settings file.

## Architecture

```mermaid
flowchart TB
    subgraph Phone
        T[Telegram app]
    end
    subgraph Laptop[Windows laptop, no GPU]
        N[n8n<br/>schedules and workflows]
        W[Python FastAPI worker<br/>state machine, AI, render]
        DB[(SQLite<br/>videos, scripts, claims,<br/>sources, LLM log)]
        O[Ollama<br/>local LLM]
        K[Kokoro TTS]
        F[FFmpeg]
    end
    subgraph Cloud services
        G[Google Gemini API]
        WK[Wikipedia API]
        YT[YouTube Data API]
    end
    T <--> W
    N -- HTTP + shared key --> W
    W --- DB
    W --> O & K & F
    W --> G & WK & YT
```

- **n8n** decides *when* things happen (schedules, daily checks, error handling).
- **The worker** decides *how* (all the logic, AI calls, rendering and the database).
- **Telegram** is the only interface the creator needs.

## Tech stack

| Area | Tools |
| --- | --- |
| Orchestration | n8n |
| Backend | Python, FastAPI, SQLite with versioned schema migrations |
| AI | Google Gemini API, Ollama (local LLM), Kokoro text-to-speech |
| Video | FFmpeg, programmatic storyboards and cover images |
| Integrations | YouTube Data API v3 (OAuth 2.0), Telegram Bot API, Wikipedia API |
| Operations | PowerShell setup, autostart, update and backup scripts |
| Quality | 130+ automated tests (pytest) |

## Privacy and security

- Everything runs locally; there is no server and no third-party database.
- Secrets (API keys, bot token, Google credentials) are kept in local files outside the code and outside cloud-synced folders.
- The Google sign-in happens on Google's own page; the app never sees the password.
- The worker only accepts requests from the local machine, with a shared key.

## Status and roadmap

| Milestone | Status |
| --- | --- |
| Foundation: worker, database, n8n, Telegram | Done |
| Topic research and script writing | Done |
| AI voice, animation and rendering | Working |
| Titles, descriptions, hashtags and covers | Done |
| Publishing to YouTube | Working (upload kits; API uploads after audit) |
| Series and playlists | Working |
| Autostart and self-healing | Done |
| Analytics: learning from views and retention | Next |
| Full end-to-end test | Planned |

## What I learned

- **AI product design:** where to trust AI, where a human must step in, and how to make failures visible rather than silent.
- **Delivery:** breaking a large build into milestones, tracking decisions and shipping step by step.
- **Integration:** OAuth, API quotas and platform policies (YouTube, Google Cloud, Telegram).
- **Reliability:** state machines, retries, model fallbacks and self-healing services.
- **Building on a budget:** a production pipeline on free tiers and a laptop without a GPU.

---

Built by [Your Name] · Channel: **Tiny Tech Lab** on YouTube
