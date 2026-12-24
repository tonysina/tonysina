# Tony Sina

I build Mac apps, embedded software and tools for AI-assisted development. These projects started with hardware I use every day.

## Three problems I've worked on

**What happens if you unplug a dock while its software is still starting?**  
I built [DockSentry](https://github.com/tonysina/dock-sentry), a Swift menu bar app that watches USB events and manages DisplayLink Manager. Unplugging the dock can race with a launch already in progress. I test that timing with stand-ins for the dock and the running application so the tests leave the developer's displays alone.

**Can an e-reader double as a writing machine?**  
I built [InterLeaf](https://github.com/tonysina/interleaf) on top of CrossInk for the Xteink X3. I added Bluetooth keyboard notes and KOReader progress sync. On a device where the display buffer alone takes 52,272 bytes of RAM, I track both free memory and the largest block the firmware can allocate.

**Why could the X3 get an IP address but fail to serve a page?**  
In [Xteink Experiments](https://github.com/tonysina/xteink-xperiments), I compared two Wi-Fi stacks on the same hardware. The Rust driver could receive requests, but outgoing frames were missing acknowledgments. The ESP-IDF control completed 1,005 transmissions without a missed acknowledgment. I kept Rust for the application and chose ESP-IDF for the radio.

## Open source

- [Crest](https://github.com/crest-browser/Crest/pull/792) · Added a keyboard shortcut that opens a Quick Window from any Mac app.
- [Get Shit Done](https://github.com/gsd-build/get-shit-done/pull/1016) · Added a recovery step for failed tasks in autonomous workflows.
- [Agent Skills](https://github.com/tonysina/agent-skills) · I maintain a collection of writing and research tools, including a workflow for checking claims against their sources.
