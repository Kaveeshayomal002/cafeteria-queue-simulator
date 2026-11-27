# Theory and mathematics

## 1. Problem formulation

Students arrive at a cafeteria during a lunch peak of length $T$, join a single first-come-first-served (FCFS) line, and are served at the first of $c$ identical counters to become free. The question is which $c \in \{1, 2, 3\}$ keeps the mean wait in the queue at most 2 minutes and the share of students waiting over 5 minutes at most 10%, while counter utilisation stays at least 50%.

Quantities of interest, per simulated peak: mean wait in queue $\bar W_q$, 90th-percentile wait, share of waits over 5 minutes, counter utilisation within $[0, T]$, and the time the last student is served.

## 2. Assumptions

1. **Poisson arrivals at constant rate $\lambda$.** Many students decide independently when to come; superposing many sparse independent streams gives an approximately Poisson process.
2. **Exponential service times, mean $1/\mu$.** The standard M/M/c assumption; conservative because real service is usually more regular (tested in notebook §5.6).
3. **One shared FCFS line, $c$ identical counters.** No jockeying, balking or reneging; unlimited queue space.
4. **Finite peak.** Empty at $t = 0$; arrivals stop at $T$; everyone who arrived is served.
5. **Synthetic parameters.** No field data; the baseline is an assumed, plausible value and every parameter is varied in the sensitivity and uncertainty analysis.

## 3. Model equations

**Load.** Offered load $a = \lambda/\mu$ and utilisation

$$\rho = \frac{\lambda}{c\,\mu}.$$

**Inverse-transform random variates.** If $U \sim \mathrm{U}(0,1)$ and $F(x) = 1 - e^{-\lambda x}$,

$$X = F^{-1}(U) = -\frac{\ln(1-U)}{\lambda} \sim \mathrm{Exp}(\lambda).$$

Arrival times are $A_n = \sum_{i \le n} X_i$; service times are $S_n \sim \mathrm{Exp}(\mu)$.

**Steady-state M/M/c (Erlang C), for $\rho < 1$.**

$$C(c,a) = \frac{\dfrac{a^c}{c!\,(1-\rho)}}{\displaystyle\sum_{k=0}^{c-1}\frac{a^k}{k!} + \frac{a^c}{c!\,(1-\rho)}}$$

$$L_q = C(c,a)\,\frac{\rho}{1-\rho}, \qquad W_q = \frac{L_q}{\lambda} = \frac{C(c,a)}{c\mu - \lambda}, \qquad P(W_q > t) = C(c,a)\,e^{-(c\mu-\lambda)t}.$$

For $c = 1$: $P(\text{wait}) = \rho$ and $W_q = \rho/(\mu - \lambda)$. For $\rho \ge 1$ there is no steady state.

**Little's law.** $L_q = \lambda W_q$. Along any run that ends empty, $\int_0^{t_\text{end}} Q(s)\,ds = \sum_n W_n$ exactly.

**Kiefer–Wolfowitz recursion (independent algorithm).** With $f_k$ the time counter $k$ next becomes free:

$$k^\ast = \arg\min_k f_k, \qquad B_n = \max(A_n, f_{k^\ast}), \qquad W_n = B_n - A_n, \qquad f_{k^\ast} \leftarrow B_n + S_n.$$

For $c = 1$ this is Lindley's recursion $W_{n+1} = \max(0,\, W_n + S_n - X_{n+1})$.

| Symbol | Meaning | Units | Value / range | Source |
|---|---|---|---|---|
| $\lambda$ | arrival rate | students/min | 1.6 (0.6–2.6) | assumed; varied |
| $1/\mu$ | mean service time | min | 1.0 = 60 s (0.67–1.5) | assumed; varied |
| $c$ | open counters | – | 1, 2, 3 | decision variable |
| $T$ | peak length | min | 90 (60–120) | assumed; varied |
| $\rho$ | utilisation | – | $\lambda/(c\mu)$ | derived |
| $W_q$ | wait in queue | min | output | – |
| $C(c,a)$ | probability of waiting | – | output | Erlang C |

## 4. Numerical method

**Next-event time advance.** The future event list is a binary heap of `(time, type, sequence, payload)`. Each step removes the earliest event, advances the clock directly to it, accumulates $\int Q\,dt$ and $\int(\text{busy counters})\,dt$, updates the state and schedules the follow-on events (next arrival; departure of a student who starts service). At equal times departures are processed before arrivals.

**Vectorised recursion.** The Kiefer–Wolfowitz recursion processes student $n$ for all $R$ replications at once with NumPy, about 40 times faster than the event loop with identical results; it is used for the large experiments.

**Output analysis.** Each replication is one complete peak. Results are means over $R$ independent replications with 95% intervals $\bar Y \pm t_{R-1,0.975}\, s/\sqrt{R}$; proportions use Wilson intervals. One, two and three counters are compared with common random numbers.

**Accuracy and stability.** There is no time step, so there is no discretisation error and no numerical stability limit. Errors come from Monte Carlo sampling (shrinking as $R^{-1/2}$, or $N^{-1/2}$ in students per run), from initialisation bias in steady-state runs (handled by a warm-up of 5,000 students) and from floating-point rounding (negligible). The *model* has no steady state when $\rho \ge 1$; the finite-peak simulation remains valid there.

**Sample sizes.** Steady-state checks use 10 × 50,000 students per case; the baseline comparison uses 2,000 peaks; sweeps 1,000 per point; the uncertainty analysis 400 Latin hypercube scenarios × 100 peaks; the web-demo reference 10,000 peaks.

## 5. Verification

| Check | Expected | Obtained | Pass? |
|---|---|---|---|
| Hand-traced case, $c = 1$ and $c = 2$ | exact waits | exact (both simulators) | yes |
| Inverse-transform variates | mean 0.625 min, exponential | 0.6246 ± 0.0027, KS p = 0.56 | yes |
| Arrivals per 90-min peak | Poisson: mean 144, var/mean 1 | 144.09, 1.005 | yes |
| M/M/1, $\lambda = 0.8$: $W_q$ | 4.000 min | 3.986 ± 0.145 (0.3%) | yes |
| M/M/2, $\lambda = 1.6$: $W_q$ | 1.778 min | 1.805 ± 0.086 (1.5%) | yes |
| M/M/3, $\lambda = 1.6$: $W_q$ | 0.196 min | 0.196 ± 0.005 (0.3%) | yes |
| $P(\text{wait})$, utilisation, $L_q$ | Erlang C values | within 0.01 / 0.01 / 5% | yes |
| Waiting-time distribution | Erlang C tail | max difference ≤ 0.004 | yes |
| Little's law along each run | exact identity | equal to $10^{-9}$ | yes |
| Limiting cases | $\lambda \to 0$ or $c = 20$: no wait | 0.0009 min; all zero | yes |
| Conservation, FCFS, no overlap | exact | exact | yes |
| Independent implementation | identical waits | max difference 0.0 min | yes |
| Monte Carlo error scaling | slope $-0.5$ | slope $-0.49$ | yes |

![Verification plot](figures/verification.png)

![Error scaling](figures/verification_error_scaling.png)

## 6. Concepts applied

| Concept | Where it is used in this project |
|---|---|
| Next-event time-advance discrete-event simulation | `simulate_des`, notebook §3.4; all steady-state verification |
| Input modelling and inverse-transform random variate generation | `exp_inverse_transform`, §3.2; tested in §4.2 |
| Queueing theory: M/M/1, M/M/c (Erlang C), Little's law | `mmc_analytic`, §3.3; verification §4.3–4.4 |
| Lindley / Kiefer–Wolfowitz recursion | `kw_waits`, §3.5; independent check §4.6 |
| Monte Carlo simulation, law of large numbers, confidence intervals | every result in §5; $N^{-1/2}$ scaling in §4.6 |
| Common random numbers | one, two and three counters compared on identical simulated days |
| Sensitivity and uncertainty analysis (Latin hypercube, rank correlation) | §5.4–5.6 |
| Performance engineering (vectorisation) | §5.7: measured speed-up of about 40× |

## 7. References

See [REFERENCES.md](REFERENCES.md).
