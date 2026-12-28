# Tony Sina

**Solutions engineer and technical product marketer in New York**

At BlueDolphin, I've run discovery, demos, and proofs of concept on prospects' own data. At PeerNova, I ran the training and wrote the sample scripts and plain-English docs that got more clients using the API. Before that, I spent 15 years in financial services, settling trades, running operations teams and managing IT projects.

In 2026 I started building software of my own with coding agents, mostly for hardware I use every day.

## Presales and product marketing

- [Great Demo skill](https://github.com/tonysina/agent-skills/tree/main/skills/great-demo): helps an AI assistant plan or critique a software demo using Peter Cohan's Great Demo! method. If a screen doesn't trace back to a business problem, it tells you to cut it.
- [Source check](https://github.com/tonysina/agent-skills/blob/main/docs/source-check.md): checks every factual claim in a draft against its original source, using a separate agent for each claim.

## Things I built

**[DockSentry](https://github.com/tonysina/dock-sentry)** is a Mac menu bar app, written in Swift. DisplayLink Manager normally runs all the time, even with no dock attached. DockSentry starts it when you plug the dock in and quits it when you unplug.

**[InterLeaf](https://github.com/tonysina/interleaf)** is firmware for the Xteink X3, a pocket e-reader. I used to switch between two firmwares on mine, one for reading and one for writing. InterLeaf does both: it opens a book where I stopped on another device, and takes notes from a Bluetooth keyboard. It's built on the open source CrossInk, with a note editor ported from MicroSlate.

**[Xteink Experiments](https://github.com/tonysina/xteink-xperiments)** is new firmware for using the same device as something other than a reader. The first idea I plan to build is a console that shows what a coding agent wants to do and lets me approve or deny it with a button. So far I've built the base in Rust: the X3 can show images sent over Wi-Fi, show text sent over Bluetooth, and act as a Bluetooth keyboard for a Mac.

## Merged into other people's projects

- [Crest](https://github.com/crest-browser/Crest/pull/792), an open source browser: the shortcut for a Quick Window used to work only when Crest was in front. Now it works from any Mac app.
- [Crest](https://github.com/crest-browser/Crest/pull/1523): keeps non-standard request headers, which can carry sign-in details, away from AI agents that read a page's network traffic.
- [Get Shit Done](https://github.com/gsd-build/get-shit-done/pull/1016): one automatic recovery attempt when a task in an AI workflow fails its check.

## Talks

- [Find Your Minimum Viable Hospital](https://switchonconf.com/switchon-americas), switchON Americas 2026
- [Making Architecture Matter in 2027](https://www.linkedin.com/events/7533148050886729728/), a LinkedIn Live roundtable I created and moderated

## Contact

[LinkedIn](https://www.linkedin.com/in/tony-sina)
