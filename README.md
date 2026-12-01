# SpeakerNotes

A presenter view for **My Startup Journey — Play to Profession**: large, readable speaker notes with a per-slide countdown, built for phone and PC.

**Open it:** https://tylerkoa.github.io/SpeakerNotes/

## What it does
- A big countdown for the current slide shows time left. It turns amber near the end and red when you go over, and your phone vibrates when time is up.
- It shows total elapsed time out of 7:00, time left in the talk, and when to move on (matching the "Elapsed" column in the notes).
- A pace badge says whether you're **On pace**, **Behind**, or **Ahead** of schedule.
- A timeline strip and slide list show each slide's time budget and how long you actually spent on it.
- **Slide preview** (off by default): the picture button (or `S`) shows a small image of the current slide above the notes, for practicing when you don't have the slides open. Tap it to see it full size. The setting is remembered.
- Notes have bold labels highlighted. Text size is adjustable (A− / A+), with light and dark themes.
- It keeps your screen awake while presenting, remembers your place if you refresh, and works offline after the first visit.

## Controls
| Action | PC | Phone |
|---|---|---|
| Start / pause | `Space` | Start button |
| Next / previous slide | `→` `←`, `PageDown` `PageUp` (clickers) | Swipe notes left/right, or the Next/Prev buttons |
| Text size | `+` `−` | A+ / A− |
| Slide preview on/off | `S` | picture button |
| Reset | `R` | ↺ button |
| Slide list | always visible | ☰ button |

**Install on your phone:** open the link, then use *Share → Add to Home Screen* (iPhone) or *⋮ → Install app* (Android).

## Editing the notes
All content is in [`notes.js`](notes.js). Each slide has a `title`, a `duration` in seconds, `notes` (`**bold**` supported), and an optional `image` for the slide preview. Slide images live in [`slides/`](slides). Commit the change and the site updates in about a minute.
