# SensiCode99

**Measure twice, cut once!**

By day I work in hospitality. By night I stream on Twitch and build software in the open — a small game studio, a music platform, and small tools — teaching myself as I go.

Everything here is a solo project, built with AI assistance and finished by hand: designed, tested, broken, fixed, and shipped in public. No inflated claims — if something is a v1, the README says so. If a test count is listed anywhere, it is a count of tests that actually ran.

---

## What I'm building

### 🎧 [SensiDose](https://sensidose.sensicode99.com)

An anonymous mood-room music platform — the opposite of a playlist embed. Pick a mood, pick a room, and listen through a hand-curated library of 2,200+ tracks filed by hand in the [SensiDose Discord](https://discord.gg/kvCYD4nV53). It has a video channel (VideoDose), a mini-player that follows you across my sites, and a Jam Layer that lets you play along with whatever song is on — a harmonized keyboard, mouse instruments, and MIDI support on the roadmap.

- Live: [sensidose.sensicode99.com](https://sensidose.sensicode99.com)
- Source: [SensiCode99/sensidose](https://github.com/SensiCode99/sensidose)
- Party server (real-time listening parties on Cloudflare Workers): [SensiCode99/sensidose-live](https://github.com/SensiCode99/sensidose-live)
- Curation bot (watches the Discord rooms, verifies links, queues new songs for review): [SensiCode99/sensidose-sync](https://github.com/SensiCode99/sensidose-sync)

### 🎮 [The game hub](https://games.sensicode99.com)

**33 free browser games** — no downloads, no accounts, all open source, all playable on a phone with touch controls. One shared leaderboard system across the hub.

- Play: [games.sensicode99.com](https://games.sensicode99.com)
- Source: [SensiCode99/sensicode99-games](https://github.com/SensiCode99/sensicode99-games)
- Studio site: [sensicode99.com](https://sensicode99.com)

A few favorites:

- **[GenePool](https://github.com/SensiCode99/genepool)** — a living tide-pool that evolves itself: creatures with tiny neural-network brains and genome-drawn bodies eat, reproduce, and mutate. Public from day one and developed live, in the open.
- **[Wooly the Bull](https://github.com/SensiCode99/wooly-the-bull)** — a 25-level original 2D platformer. The biggest game in the catalog.
- **[Dyno Theft Auto](https://github.com/SensiCode99/dyno-theft-auto)** — everyone in Dyno City is a dinosaur. Roam the city on foot or steal a car, chomp your neighbors, rack up CHAOS, and don't let the dino cops bust you. No guns. Only teeth.
- **[Survivor Valley](https://github.com/SensiCode99/survivor-valley)** — a top-down battle royale against 23 bot survivors, with an automated test harness and a playtest-driven fix loop.

### 🖱️ [SensiLaunch](https://github.com/SensiCode99/sensilaunch) — a free Windows tool

One tray icon that pops up a grid of every app pinned to your taskbar, so the taskbar itself only has to show what's running. A single AutoHotkey v2 script — no installer, no build step.

- Download: the latest release on [SensiCode99/sensilaunch](https://github.com/SensiCode99/sensilaunch/releases)
- Honest label: v1, Windows only, needs [AutoHotkey v2](https://www.autohotkey.com) installed. It's a small script, not a polished product — issues and suggestions welcome.

### 🔒 In private development

**Mise** — a back-office and inventory system for high-volume bars: every change logged, every bottle counted. Private repo while it's in development. The design rule is simple: software should propose, and a human confirms.

---

## How this works

I'm self-taught and learning in public. These projects are built **with AI assistance** — that's stated plainly because it's true, and because the interesting question isn't whether a tool helped, it's whether the thing works, is tested honestly, and keeps getting better. The workflow on everything here:

- Branch first, pull request to merge — never straight to main
- Small, atomic commits with semantic messages, so any change can be reverted on its own
- Tests that actually run, and results reported as they came out
- Issues filed before fixes, so the reasoning is on the record

I also write Lua for FiveM — my own dev tools ([prop_studio](https://github.com/SensiCode99/prop_studio), [rc_devcoords](https://github.com/SensiCode99/rc_devcoords)) and contributions to a live roleplay server's team codebase.

## The toolbox

Deliberately boring, on purpose: most projects are vanilla JavaScript in single files with no build step, so anyone can open one and read it.

`JavaScript` · `HTML/CSS` · `Node.js` · `Python` · `Lua` · `AutoHotkey` · Cloudflare Workers & Pages · Git & GitHub

Plus a shelf of small single-purpose web tools in the repos below — UUID generator, base64 and text tools, a JSON formatter, a WCAG contrast checker, a password generator — each one a page, each one free.

## Play, listen, follow

| | |
| :--- | :--- |
| 🎮 Games | [games.sensicode99.com](https://games.sensicode99.com) |
| 🎧 SensiDose | [sensidose.sensicode99.com](https://sensidose.sensicode99.com) |
| 🌐 Studio | [sensicode99.com](https://sensicode99.com) |
| 📺 Streams | [twitch.tv/Sensimillhai](https://www.twitch.tv/sensimillhai) |
| 💬 SensiDose Discord | [discord.gg/kvCYD4nV53](https://discord.gg/kvCYD4nV53) |

Most repos here are MIT licensed. If a game made you smile or a tool saved you a minute, a star or a follow is the whole business model right now — and it's appreciated.
