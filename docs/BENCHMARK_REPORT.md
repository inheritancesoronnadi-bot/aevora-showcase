# Agricultural rover simulation benchmark (30-seed evaluation)

**Status:** Development benchmark prepared for public technical discussion.
**Evaluation condition:** Noisy simulation, 30 random seeds per controller.
**Duration:** 12 seconds per run.
**Benchmark date:** 7 December 2026.

## Scenario

- Four-wheel longitudinal rover model.
- Dry-ground friction coefficient: 0.8.
- Mud friction coefficient: 0.15.
- Five-metre mud patch from x = 5 m to x = 10 m under the left wheels.
- Uphill pitch: 0.15 rad (approximately 8.594 degrees).
- Simulator timestep: 0.02 seconds.
- 30 noisy runs per controller.
- Controllers: naive pass-through, rule-based slip-threshold traction control, and Aevora.

The evaluation comprised 90 noisy runs (30 per controller) plus three deterministic, noise-free reference runs (one per controller), for 93 runs total.

## Aggregate results

Values are mean ± sample standard deviation across the 30 noisy runs. Standard deviations describe variation across these simulation runs; they are not confidence intervals.

| Metric | Naive pass-through | Rule-based traction control | Aevora |
|---|---:|---:|---:|
| Distance travelled (m) | 22.328 ± 0.016 | 21.839 ± 0.297 | 21.249 ± 0.442 |
| Mean speed (m/s) | 1.861 ± 0.001 | 1.820 ± 0.025 | 1.771 ± 0.037 |
| Mean per-run peak slip in mud | 0.534 ± 0.003 | 0.230 ± 0.010 | 0.179 ± 0.013 |
| Mean mud-slip metric | 0.384 ± 0.003 | 0.178 ± 0.010 | 0.132 ± 0.008 |
| Total-run slip energy (J) | 166.63 ± 1.99 | 73.94 ± 2.23 | 64.72 ± 1.56 |
| Time from run start until x ≥ 10 m (s) | 5.747 ± 0.010 | 5.886 ± 0.154 | 6.105 ± 0.227 |
| Grip-detection delay (s) | Not applicable | Not measured | 0.119 ± 0.019 |

All three controllers completed 30 of 30 crossings in this scenario.

## Deterministic reference runs

The following are single noise-free reference runs, one per controller. They are not statistical samples and have no standard deviation.

| Metric | Naive pass-through | Rule-based traction control | Aevora |
|---|---:|---:|---:|
| Distance travelled (m) | 22.328 | 22.045 | 21.117 |
| Peak mud slip | 0.534 | 0.204 | 0.166 |
| Mean mud-slip metric | 0.384 | 0.188 | 0.132 |
| Total-run slip energy (J) | 166.80 | 78.75 | 64.14 |
| Time until x ≥ 10 m (s) | 5.74 | 5.80 | 6.06 |
| Grip-detection delay (s) | Not applicable | Not measured | 0.12 |

## Interpretation

Compared with the rule-based traction-control baseline in this specific simulation, Aevora's 30-run averages showed:

- Approximately 21.9% lower mean per-run peak mud slip.
- Approximately 25.7% lower mean mud-slip metric.
- Approximately 12.5% lower total-run slip energy.
- Approximately 2.7% less distance travelled.
- Approximately 3.7% longer time to reach x ≥ 10 m.

These results indicate a traction-versus-progress trade-off in this scenario. Aevora reduced the measured slip metrics, while the rover travelled somewhat less far and reached the mud-patch exit threshold later. The Aevora results also showed greater run-to-run variation in distance and exit time than the rule-based baseline.

This benchmark does not establish that Aevora is generally superior to commercial agricultural-robot controllers. It does not establish real-world performance.

## Metric definitions and caveats

- **Mean mud-slip metric:** At each in-mud timestep, the simulator takes the larger absolute slip of the two affected left wheels (wheels 0 and 2), then averages that time series. It is not an average across all four wheels.
- **Peak mud slip:** The maximum of that per-timestep larger-left-wheel slip within each run; the table reports the mean and sample standard deviation of the per-run peaks.
- **Slip energy:** The simulator's cumulative wheel-ground sliding-energy metric across the entire 12-second run, including dry ground. It is not mud-only energy.
- **Exit time:** Elapsed time from the beginning of the simulation until the rover reaches x ≥ 10 m, not just time spent inside the mud patch.
- **Grip-detection delay:** Aevora-only delay until both affected left-wheel grip estimates fall below 0.4, measured from the first recorded in-mud timestep. This is a simulation belief-threshold metric, not an independent physical sensor measurement.
- **Sample standard deviation:** Calculated across the 30 noisy runs for each controller. It is descriptive variation, not a confidence interval.
- **Noise-free references:** One deterministic run per controller, not repeated statistical samples.

## Reproducibility and scope

The benchmark runner used 30 noisy seeds per controller under the fixed scenario described above. The run completed 93 simulations: 90 noisy runs and three deterministic references. The generated output included raw run records and an aggregate summary.

A full reproduction requires the corresponding Aevora source version, dependencies, configuration and benchmark runner. This Showcase repository does not include the engine source or promise that a reader can reproduce the run from this repository alone.

This report describes the fixed configuration recorded for the 7 December 2026 benchmark. It does not make an additional claim about the simulator-to-agent tyre-stiffness or sensor-characteristic mismatch described in an earlier 10-seed development report.

## Limitations

1. This is a one-dimensional longitudinal simulation, not a physical rover evaluation.
2. The model does not include yaw, steering, lateral slip, load transfer, sinking or digging-in.
3. It does not establish performance across different soil types, slopes, tyres, vehicle geometries or operating speeds.
4. The simulator's slip-energy measurement covers the entire run.
5. Thirty seeds provide more preliminary evidence than the earlier ten-seed run, but do not constitute broad validation.
6. No hardware-in-the-loop test, field trial, safety certification or independent third-party replication is claimed.

## Appropriate public claim

A careful summary is:

> In a 30-seed noisy, one-dimensional agricultural rover simulation with a left-wheel mud patch, Aevora reduced the mean mud-slip metric by approximately 25.7% compared with the included rule-based traction-control baseline, while travelling approximately 2.7% less distance and taking approximately 3.7% longer to reach the mud-patch exit threshold. Physical-robot performance has not yet been validated.

Do not shorten this to an unqualified claim that Aevora reduces real-world agricultural-robot slip by 25.7%.
