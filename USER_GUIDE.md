# User guide: Cafeteria Queue Simulator web demo

**Open the demo:** [https://kaveeshayomal002.github.io/cafeteria-queue-simulator/](https://kaveeshayomal002.github.io/cafeteria-queue-simulator/), or double-click `docs/index.html` in a downloaded copy. It runs entirely in your browser (current Chrome, Edge or Firefox), works offline, and nothing is installed or uploaded.

![Labelled screenshot of the demo](figures/demo-screenshot-labelled.png)

1. Scenarios and inputs · 2. Start / Pause / Reset, Skip to end and speed · 3. Live animation · 4. Queue length chart · 5. Wait of each student · 6. Results for the run · 7. About / How to use · 8. Check against the notebook

## Controls

| Control | What it does | Range | Default |
|---|---|---|---|
| Scenarios | four one-click presets: Baseline, One counter, Busy day (λ = 1.8), Three counters | — | Baseline |
| Arrival rate λ | students arriving per minute | 0.4–2.6 /min | 1.6 |
| Mean service time | average time per student at a counter (exponential) | 30–120 s | 60 s |
| Open counters c | counters serving the single line | 1–4 | 2 |
| Peak length T | minutes during which students keep arriving | 30–150 min | 90 |
| Random seed | replays the same random day; **New seed** picks another day | any integer ≥ 1 | 42 |
| Start / Pause | runs or pauses the simulation (keyboard: Space) | — | — |
| Reset | clears the run; changing any input also resets it (keyboard: R) | — | — |
| Skip to end | finishes the peak at once | — | — |
| Speed | simulated minutes per real second | 0.5–20 | 3 |
| Dark / Light | switches the colour theme; the page starts in your system's theme | — | — |

## Reading the outputs

- **Live animation:** the cafeteria floor, with the entrance on the left and four counter bays on the right. Blue dots are students waiting, first in line nearest the counters. A dot turns orange with a light centre once that student has waited over 2 minutes. A green dot is a student being served, and the ring around it fills as the service progresses. Open counters are labelled *serving* or *free*; closed counters are dashed.
- **Students waiting in line:** queue length over time. The dashed line marks the end of arrivals; after it the line drains. Point at the chart to read the queue length at any minute.
- **Wait of each student:** one dot per student, at their arrival time, showing how many minutes they waited. The dashed line is the 2-minute target, and dots above it are orange. Point at a dot to read that student's arrival time and wait.
- **Results for this run:** the large number is the mean wait so far (minutes, students who have reached a counter). The meter beside it runs from 0 to 4 minutes with the 2-minute target marked, and the label says whether the run is within or over the target. Below are the longest wait, students in line now and the longest line, arrivals and departures, the share of time the open counters were busy, and the analytic steady-state wait for the current inputs from the Erlang C formula ("none" when $\rho \ge 1$, where the line has no steady state).
- **Check against the notebook:** *Run 10,000 peaks* simulates 10,000 complete peaks for each of 1 to 4 counters with the current inputs. The table gives the mean wait per peak with a 95% confidence interval, whether it meets the 2-minute target, and, at the baseline inputs, the notebook value and whether the page is within 5% of it.

## Try this

1. Click the **One counter** scenario and press **Start**. Students arrive 1.6 times faster than one counter can serve them, so the line grows all peak and the last students wait close to an hour.
2. Click **Baseline** (2 counters). The mean wait falls to about 1.5 minutes. Now click **Busy day** (λ = 1.8): the mean wait passes the 2-minute target (about 2.6 minutes over 10,000 peaks), showing how little margin two counters have.
3. Click **Three counters**: the mean wait stays near 0.2 minutes, with counters busy only about half the time. Raise λ to **2.0** and it is still only about 0.4 minutes.
4. Press **New seed**: each seed is a different random day. Single days vary a lot, which is why decisions should rest on the 10,000-peak check rather than one animation.

## Check against the notebook

With the default inputs (λ = 1.6/min, 60 s, T = 90 min), *Run 10,000 peaks* should give the following, matching notebook §5.8 within ±5%:

| Counters | Notebook mean wait (min) | Demo (seed 42) |
|---|---|---|
| 1 | 28.182 ± 0.174 | 28.265 ± 0.175 |
| 2 | 1.476 ± 0.022 | 1.480 ± 0.022 |
| 3 | 0.187 ± 0.003 | 0.188 ± 0.003 |

The demo uses its own seeded random number generator, so the values agree statistically rather than digit for digit.

## Limitations

- Same assumptions as the notebook: constant arrival rate, exponential service, one shared line, nobody leaves the line.
- The animation shows one random day; compare the 10,000-peak check, not a single day, with the notebook.
- With ρ ≥ 1 (for example one counter at λ = 1.6) there is no steady state; the steady-state value shows "none" and only the finite-peak simulation is meaningful.
- The line display shows up to the number of dots that fit and then "+N more".
