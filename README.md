# Aevora

**Adaptive intelligence for physical AI — starting with agricultural robotics.**

Aevora is an experimental adaptive traction-intelligence layer for wheeled robots operating across changing ground conditions.

It uses wheel-speed, inertial and optional GPS observations to estimate per-wheel grip, represent uncertainty, and recommend torque adjustments within configured limits.

> **Status:** Developer Preview preparation. The results published here are from simulation only. Aevora has not yet been validated on a physical agricultural robot and is not a safety-certified controller.

## The problem

A wheeled agricultural robot can encounter different ground conditions beneath different wheels. A fixed traction response may not account for changing wheel-ground interaction, while a robotics team may not want to build and maintain a specialised grip-estimation and adaptive-planning subsystem from scratch.

Aevora explores that subsystem: estimate wheel-ground grip from robot observations, track uncertainty, and use those estimates when recommending traction-aware actions.

## What Aevora currently does
- Maintains per-wheel grip estimates.
- Represents grip uncertainty and joint covariance.
- Fuses IMU, GPS (when available) and wheel-odometry information for longitudinal speed estimation.
- Evaluates candidate throttle scales with a risk-plus-information heuristic.
- Applies per-wheel traction and motor torque caps to recommendations.
- Exposes an embedded Python agent and a separate HTTP API/client integration path.
- Includes a one-dimensional rover simulator and controller comparisons.

The planner is **EFE-inspired**; it is not presented as a formally derived Expected Free Energy implementation. The Gaussian grip-estimation update is mathematically close to an iterated extended Kalman filter. See [Architecture and technical notes](docs/ARCHITECTURE.md).

## How it fits into a robotics stack

Aevora is not a replacement for ROS 2, navigation, perception, localisation, motor drivers, or an independent safety system.

```mermaid
flowchart TD
    A[Robot sensors: wheel speeds, IMU, optional GPS] --> B[Robot application / integration layer]
    B --> C[Aevora grip and speed estimation]
    C --> D[Uncertainty-aware, risk-plus-information planner]
    D --> E[Recommended per-wheel torques]
    E --> F[Robot's existing controller and independent safety limits]
    F --> G[Motors and wheels]
    G --> A
```

The robot manufacturer retains responsibility for command validation, motor control, emergency stop, and all hardware safety functions. The embedded agent is intended for local use in a control application; the HTTP API is for integration, session management, telemetry and testing, not as a hard real-time motor-control bus.

## Updated simulation evidence

In a 12-second, 30-seed noisy simulation of a rover crossing a five-metre left-wheel mud patch on an approximately 8.6-degree uphill slope, Aevora was compared with a pass-through controller and a rule-based slip-threshold controller. Values below are mean ± sample standard deviation across 30 noisy runs.

| Controller | Mean distance in 12 s | Mean of per-run peak mud slip | Mean mud-slip metric | Mean total-run slip energy |
|---|---:|---:|---:|---:|
| Naive pass-through | 22.328 ± 0.016 m | 0.534 ± 0.003 | 0.384 ± 0.003 | 166.63 ± 1.99 J |
| Rule-based traction control | 21.839 ± 0.297 m | 0.230 ± 0.010 | 0.178 ± 0.010 | 73.94 ± 2.23 J |
| **Aevora** | **21.249 ± 0.442 m** | **0.179 ± 0.013** | **0.132 ± 0.008** | **64.72 ± 1.56 J** |

Against the rule-based controller in this particular simulation, Aevora's mean mud-slip metric was approximately **25.7% lower**, and its mean per-run peak-slip metric was approximately **21.9% lower**. Its total-run slip-energy metric was approximately **12.5% lower**. Aevora travelled approximately **2.7% less distance** and took approximately **3.7% longer** to reach the mud-patch exit threshold. These results demonstrate a simulated traction-versus-progress trade-off, not physical-world performance.

The 30-seed evaluation comprised 90 noisy runs plus three deterministic, noise-free reference runs. See the [full benchmark report](docs/BENCHMARK_REPORT.md) for the scenario, standard deviations, deterministic references, metric definitions and limitations.

## Demonstration

The intended developer demonstration follows this sequence:

1. Run the rover simulation with the naive and rule-based baselines.
2. Run the same scenario with Aevora.
3. Inspect per-wheel grip beliefs and uncertainty as the rover enters the mud patch.
4. Inspect recommended wheel torques and the planner's selected throttle scale.
5. Compare slip, distance, speed and total-run slip energy.

A suggested two-minute narration is in [DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md).

## Who should evaluate Aevora?

We are looking for technical feedback from:

- Agricultural rover and autonomous implement manufacturers.
- Outdoor mobile-robot developers.
- Robotics controls and autonomy engineers.
- Robotics system integrators and research groups.

The most relevant initial use case is a wheeled robot with access to wheel-speed, IMU and commanded/applied motor-torque observations. Compatibility with any particular robot must be assessed individually.

## Evaluation enquiries

See [the evaluation programme](docs/EVALUATION_PROGRAMME.md). For now, use the repository's public discussion/contact route once enabled. **Do not post API keys, credentials, private logs, proprietary designs or confidential sensor datasets in public issues.**

## Current limitations
- Simulation only; no physical rover validation.
- The simulator models one-dimensional longitudinal dynamics. It does not model yaw, steering, lateral slip, load transfer or sinking/digging-in.
- Grip estimates can be confounded with tyre stiffness; the current estimate is not a calibrated universal friction measurement.
- The model assumes known vehicle mass, wheel radius and equal per-wheel load distribution.
- The planner uses a simplified short-horizon model and an EFE-inspired heuristic.
- Reported latency is from a development test environment, not an embedded target or real-time certification.
- Aevora is not a safety-certified controller. An independent safety controller, hard motor limits and emergency stop are required.

## Repository scope and software access

This Showcase repository contains public-facing documentation and evaluation material only. It does **not** contain the Aevora engine source code, customer data, credentials or a distributable SDK.

The software licensing and public source-distribution model are still being reviewed. No software licence is granted by this Showcase repository. Do not infer commercial-use or redistribution rights from access to these documents.

## Roadmap

1. Developer evaluation and integration feedback.
2. Better benchmark coverage and metric definitions.
3. ROS 2 integration path, subject to developer demand.
4. Real-rover logging, replay and controlled hardware validation.
5. Commercial deployment and OEM licensing model, after legal and technical review.
