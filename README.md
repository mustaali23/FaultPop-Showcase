# FaultPop

**Interactive engineering labs with a new repair challenge every day.** A personal project by [@mustaali23](https://github.com/mustaali23).

[Launch FaultPop](https://faultpop.com/) · [Try the GPU puzzle](https://faultpop.com/showcase/#demo) · [Project overview and worked example (PDF)](FaultPop.pdf) · [Mobile view](stream.png) · [Hard labs](hard.png)

![Daily challenge, friend races and topic filters above the first three labs](library.png)

## Why I built it

I wanted a way to practice the moment between understanding a formula and diagnosing a real problem. A failing board, a frozen video and a slow service all give you something to investigate. In FaultPop you can change one setting, compare the readings and explain why the fix worked. A second task tests that explanation under a different constraint.

**35 labs** · **42 interview cases** · **18 coding problems** · **15 guided missions** · **1,200 daily configurations**

## Investigate a GPU blackout

[Open the incident lab](https://faultpop.com/interview/#incident). A training job stopped at 91 °C while the dashboard showed 68 °C. Scrub through the sensor history to find the first discrepancy. Fix the alert using controls or your own code. Six traces test whether it catches sustained heat without overreacting to brief spikes. Copy an incident report explaining the result.

## Try an engineering interview

[Choose a role](https://faultpop.com/interview/) in electrical engineering, software engineering, data center operations, embedded systems, machine learning, computer hardware or site reliability. Each track has six cases, worked answers and a timed mock.

In **One unit unavailable**, a data center has a 400 kW heat load and four cooling units rated at 150 kW each. How much more heat can the room handle if one unit fails? After you calculate the margin, explain what could make your estimate too optimistic.

In **Coding problems**, try **Thermal Trip**. A chip reports one temperature per second. Find the longest run at or above a limit, including a run that ends on the final reading.

- Run JavaScript, Python, C, C++ or Java directly in a browser. QuickJS, MicroPython, Clang and javac with TeaVM execute locally in isolated workers.
- Replay a failed test with one click, edit the input and run it again. Drafts stay on the device.
- Switch languages without losing your draft. Compare your answer with a reference implementation in the same language.

## Start with a small experiment

| Experiment | Next engineering decision |
| --- | --- |
| [Build a resistor](https://faultpop.com/labs/resistor/) and check the tolerance interval | Will an LED draw too much current? |
| [Trace a program](https://faultpop.com/labs/values/) in Python, JavaScript, C or C++ | Which input exposes the wrong calculation? |
| [Set bits](https://faultpop.com/labs/binary/) and combine logic signals | Can parity locate a corrupted reading? |
| [Fit a model](https://faultpop.com/labs/fit/) and inspect its errors | Does the model still work on unseen data? |
| [Select slow requests in SQL](https://faultpop.com/labs/query/) | Which index reduces the work done by the database? |

Labs are sorted from easiest to hardest within each topic. Workplace problems appear alongside the concepts they use. In guided labs the controls generate a simulated trace. In the two introductory programming labs, a complete program can also be copied into a local development environment.

[Try the daily race](https://faultpop.com/daily/?race=1). Practice and competition use different versions of the same topic. Each account has one timed run per UTC date. The server ranks fewer submitted checks first, then faster times. Use **Race a friend** to share a link. Sign in with email and password to create an invite-only group. Members can compare daily results on a group board. Ranked finishes also appear on the public leaderboard.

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
- **Progress and competition.** Cloudflare D1 enforces unique usernames and stores progress and bookmarks. Wrong checks reduce available practice XP while experiments and hints stay free. Notebook text stays on the device. A repeated request after a connection failure counts as one submission.
- **Browser support.** The website runs on phones and laptops and supports offline practice after the first visit. Daily play and sign-in need an internet connection.
- **Verification.** Automated checks solved 1,200 boards in 3,568 moves and checked 1,200 distinct follow-ups. Independent calculations checked 5,029 combinations of cache, timing and retry settings. Chromium runs covered all 69 lab screens from 320 to 1,280 pixels wide.

The web app is live at [faultpop.com](https://faultpop.com/). This repository contains documentation and demo media. The application source is proprietary. AI tools assisted with implementation, content, artwork, documentation and verification.
