# Aevora architecture and technical notes

## Product boundary

Aevora is intended to be an adaptive traction-intelligence component inside a larger wheeled-robot system. It is not a complete autonomy stack.

The integrating robot application remains responsible for perception, localisation, mission planning, steering, low-level motor control, emergency stop and hardware safety.

## Current processing path

```mermaid
flowchart TD
    O[Observation: wheel speeds, IMU, optional GPS, torque request, pitch] --> S[SpeedFusion]
    S --> V[Longitudinal speed estimate]
    O --> E[GripEstimator]
    V --> E
    E --> M[Per-wheel grip means, variances and covariance]
    M --> P[Planner]
    V --> P
    O --> P
    P --> L[Per-wheel traction caps and motor caps]
    L --> A[Action: recommended torques and diagnostics]
```

### 1. Speed estimation

The agent predicts speed using IMU acceleration and corrects it with GPS when available and wheel odometry. Odometry is down-weighted when wheel demand approaches the estimated grip limit.

### 2. Grip estimation

Each wheel has a grip belief represented by a mean and uncertainty. The estimator compares observed wheel slip and acceleration with model predictions and updates the grip beliefs. The implementation uses a Gaussian approximation and Gauss–Newton optimisation; it is mathematically close to an iterated extended Kalman filter.

The estimator also maintains joint covariance. Shared acceleration observations can create cross-wheel correlations.

### 3. Planning

The planner evaluates candidate throttle scales using:
- Predicted speed deviation from the requested target.
- Predicted slip under a conservative grip estimate.
- A local Gaussian information-gain approximation.
- A throttle-change smoothing penalty.

The combined objective is an **EFE-inspired risk-plus-information heuristic**, not a formally derived Expected Free Energy objective.

### 4. Torque constraints

The planner limits each wheel's requested torque using a conservative grip estimate and configured traction-safety factor, while also respecting the configured motor torque limit. The resulting values are recommendations; the robot's independent safety controller must validate them before actuation.

## Integration modes

### Embedded agent

The Python agent can run in the robot application so that the control loop does not depend on network latency. The robot application supplies observations and decides how to validate and apply recommendations.

### HTTP service and client

The FastAPI service provides session creation, observation steps, state inspection, reset, deletion, health and simulation endpoints. Protected `/v1` endpoints use the `X-API-Key` header when keys are configured. The health endpoint is public.

The HTTP interface is intended for integration, session management, monitoring and testing. It should not be treated as a hard real-time motor-control bus.

## Current technical constraints

- The simulator is longitudinal and one-dimensional.
- There is no yaw, lateral dynamics, steering or load transfer.
- The current model assumes equal static normal load per wheel.
- Grip and tyre stiffness can be confounded.
- No physical robot deployment or hardware-in-the-loop evaluation has been completed.
- No safety certification is claimed.

## Suggested integration inputs

A prospective integration should establish whether the robot can provide:
- Per-wheel rotational speeds.
- IMU longitudinal acceleration, with a clear gravity-compensation convention.
- Requested and, preferably, actually applied wheel torques.
- Optional GPS/vehicle speed.
- Vehicle mass, wheel radius, wheel count and relevant geometry.
- Pitch or slope information where available.

These inputs are a starting point for a technical compatibility assessment, not a guarantee that every platform is supported.
