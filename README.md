# Tony Sina

**Solutions engineer and technical product marketer in New York**

At BlueDolphin, I've run discovery, demos, and proofs of concept on prospects' own data. At PeerNova, I ran the training and wrote the sample scripts and plain-English docs that got more clients using the API. Before that, I spent 15 years in financial services, settling trades, running operations teams and managing IT projects.

In 2026 I started building software of my own with coding agents, mostly for hardware I use every day.

## Presales and product marketing

- [Great Demo skill](https://github.com/tonysina/agent-skills/tree/main/skills/great-demo): helps an AI assistant plan or critique a software demo using Peter Cohan's Great Demo! method. If a screen doesn't trace back to a business problem, it tells you to cut it.
- [Source check](https://github.com/tonysina/agent-skills/blob/main/docs/source-check.md): checks every factual claim in a draft against its original source, using a separate agent for each claim.

## Things I built

**[DockSentry](https://github.com/tonysina/dock-sentry)** is a Mac menu bar app, written in Swift. DisplayLink Manager normally runs all the time, even with no dock attached. DockSentry starts it when you plug the dock in and quits it when you unplug.

**[InterLeaf](https://github.com/tonysina/interleaf)** is my own reading firmware for the Xteink X3, a pocket e-reader. I started from the open source CrossInk, cut it down to that one device, and made each button do the same job on every screen. If I've read further on another device, the book can jump to that spot when the X3 wakes, using KOReader sync. I can also pair a Bluetooth keyboard and write notes on it.

**[Xteink Experiments](https://github.com/tonysina/xteink-xperiments)** is new firmware for the same device, for uses other than reading. So far it's the groundwork. I tried three foundations on the X3, one in C and two in Rust, and chose Rust on Espressif's own framework. It runs Wi-Fi, Bluetooth, a web server and the display together with more than 50 KB of memory free.

## Merged into other people's projects

- [Crest](https://github.com/crest-browser/Crest/pull/792), an open source browser: the shortcut for a Quick Window used to work only when Crest was in front. Now it works from any Mac app.
- [Crest](https://github.com/crest-browser/Crest/pull/1523): keeps non-standard request headers, which can carry sign-in details, away from AI agents that read a page's network traffic.
- [Get Shit Done](https://github.com/gsd-build/get-shit-done/pull/1016): one automatic recovery attempt when a task in an AI workflow fails its check.

## Talks

- [Find Your Minimum Viable Hospital](https://switchonconf.com/switchon-americas), switchON Americas 2026
- [Making Architecture Matter in 2027](https://www.linkedin.com/events/7533148050886729728/), a LinkedIn Live roundtable I created and moderated

## Contact

[LinkedIn](https://www.linkedin.com/in/tony-sina)
