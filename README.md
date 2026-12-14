# FaultPop

**Interactive engineering labs with a new repair challenge every day.** A personal project by [@mustaali23](https://github.com/mustaali23).

[Launch FaultPop](https://faultpop.com/) · [Try the GPU puzzle](https://faultpop.com/showcase/#demo) · [Project overview and worked example (PDF)](FaultPop.pdf) · [Mobile view](stream.png) · [Hard labs](hard.png)

![FaultPop’s daily circular buffer challenge and interactive lab library](library.png)

## Why I built it

I wanted a way to practice the moment between understanding a formula and diagnosing a real problem. A failing board, a frozen video and a slow service all give you something to investigate. In FaultPop you can change one setting, compare the readings and explain why the fix worked. A second task tests that explanation under a different constraint.

**22 labs** · **6 Hard labs** · **9 four-lab missions** · **1,200 daily configurations**

## One memory request, three layouts

A GPU warp needs 32 four-byte values. Why does moving the starting address by just four bytes make the model request **160 bytes instead of 128**?

![A recording of Warp Coalescing showing the layout changes and the resulting lab notebook](coalescing.gif)

| Memory layout | 32-byte sectors | Requested | Useful share |
| --- | ---: | ---: | ---: |
| Stride two, offset one word | 8 | 256 B | 50% |
| Stride one, offset one word | 5 | 160 B | 80% |
| Stride one, aligned | 4 | 128 B | 100% |

In the middle row, the last four bytes spill into a fifth sector. The final change removes that spill. These are simulated sector counts. Actual GPU performance also depends on caching, occupancy and the surrounding workload.

## From coursework to engineering decisions

| Concept | Lab | Decision |
| --- | --- | --- |
| Queues and deadlines | Retry Storm | How long can clients wait before retrying a failed read? |
| Digital logic | Timing Closure | Can a short path meet hold timing after a clock adjustment? |
| Memory allocation | KV Cache Crunch | Can more chat requests fit when prompts share physical pages? |
| Sampling and filters | Sampling & Aliasing | Is the low-frequency signal real or a sampling artifact? |
| Networking | Stream Buffer | How much video should load before playback starts? |

![A recorded retry policy change with per-window readings and automatic feedback](retry.gif)

In this incident both policies complete **48 of 50 reads**. The repair cuts retries from 14 to six, but p95 latency rises from 300 to 400 ms. That tradeoff is easy to miss if you only measure successful requests.

## What I built

- **Simulation engine.** JavaScript models drive the SVG instruments, readings and pass conditions. Learners can pin a baseline and save observations to a local notebook.
- **Daily service.** A Cloudflare Worker picks one of 120 configurations for each of ten recurring topics. Everyone gets the same board until midnight UTC. The server replays submitted actions. Each topic has its own art and three follow-up question formats.
- **Web and mobile.** The installable web app supports offline practice. Capacitor packages the same practice interface for Android and iOS. The hosted daily service requires a connection.
- **Verification.** Automated checks solved 1,200 boards in 3,568 moves and checked 1,200 distinct follow-ups. Independent calculations checked 5,029 combinations of cache, timing and retry settings. Chromium runs covered all 43 lab screens from 320 to 1,280 pixels wide.

The web app is live at [faultpop.com](https://faultpop.com/). Mobile store releases are pending. This repository contains documentation and demo media. The application source is proprietary. AI tools assisted with implementation, content, artwork, documentation and verification.
