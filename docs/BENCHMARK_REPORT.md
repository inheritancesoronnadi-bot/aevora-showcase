# Initial agricultural rover simulation benchmark

**Status:** Internal development benchmark prepared for public technical discussion.  
**Evaluation condition:** Noisy simulation, 10 random seeds per controller.  
**Duration:** 12 seconds per run.

## Scenario

- Four-wheel longitudinal rover model.
- Dry-ground friction coefficient: 0.8.
- Mud friction coefficient: 0.15.
- Five-metre mud patch from x = 5 m to x = 10 m under the left wheels.
- Uphill pitch: approximately 8.6 degrees.
- Simulator timestep: 0.02 seconds.
- Ten noisy seeds: 0–9.
- Controllers: naive pass-through, rule-based slip-threshold traction control, and Aevora.

The simulator deliberately differs from the agent's internal model in tyre stiffness and sensor characteristics to introduce model mismatch.

## Aggregate results

Values below are means across 10 noisy runs.

| Metric | Naive | Rule-based traction control | Aevora |
|---|---:|---:|---:|
| Distance travelled (m) | 22.327 | 21.780 | 21.254 |
| Mean speed (m/s) | 1.861 | 1.815 | 1.771 |
| Mean per-run peak slip in mud | 0.534 | 0.231 | 0.184 |
| Mean mud-slip metric | 0.384 | 0.182 | 0.135 |
| Total-run slip energy (J) | 166.66 | 74.79 | 65.18 |
| Time from run start until x ≥ 10 m (s) | 5.744 | 5.920 | 6.116 |
| Mud grip-detection delay (s) | Not applicable | Not measured | 0.118 mean |

All three controllers completed 10 of 10 crossings in this scenario.

## Interpretation

Compared with rule-based traction control in this specific simulation:
- Aevora's mean mud-slip metric was approximately 26% lower.
- Aevora's mean per-run peak-slip metric was approximately 21% lower.
- Aevora's total-run slip-energy metric was approximately 13% lower.
- Aevora travelled approximately 2.4% less distance and reached x ≥ 10 m approximately 3.3% later.

These results show a traction-versus-progress trade-off. They do not establish that Aevora is generally superior to commercial agricultural-robot controllers.

## Metric definitions and caveats

- **Mean mud-slip metric:** At each in-mud timestep, the simulator takes the larger absolute slip of the two left wheels; it then averages that time series. This is not an average across all four wheels.
- **Peak slip:** The maximum of that per-timestep larger-left-wheel slip within each run; the table reports the mean of those per-run peaks.
- **Slip energy:** The simulator's existing cumulative wheel-ground sliding-energy metric across the entire 12-second run, including dry ground. It is not mud-only energy.
- **Exit time:** Elapsed time from the beginning of the simulation until the rover reaches x ≥ 10 m, not just the time spent inside the mud patch.
- **Detection delay:** Aevora-only metric based on the simulation's grip-belief threshold. It is not an independent physical sensor measurement.

## Reproducibility and scope

The underlying development benchmark used the same scenario and ten random seeds for each controller. A full reproduction requires the corresponding Aevora source version, dependencies, configuration and benchmark runner. This Showcase repository does not include the engine source or promise that a reader can reproduce the run from this repository alone.

## Limitations

1. This is a one-dimensional longitudinal simulation, not a physical rover evaluation.
2. The model does not include yaw, steering, lateral slip, load transfer, sinking or digging-in.
3. It does not establish performance across different soil types, slopes, tyres, vehicle geometries or operating speeds.
4. The simulator's slip-energy measurement covers the entire run.
5. Ten seeds are useful preliminary evidence, not broad validation.
6. No hardware-in-the-loop, field trial, safety certification or independent third-party replication is claimed.

## Appropriate public claim

A careful summary is:

> In a 10-seed noisy, one-dimensional agricultural rover simulation with a left-wheel mud patch, Aevora reduced the mean mud-slip metric by approximately 26% compared with the included rule-based traction-control baseline, while travelling approximately 2.4% less distance. Physical-robot performance has not yet been validated.

Do not shorten this to an unqualified claim that Aevora reduces real-world agricultural-robot slip by 26%.
