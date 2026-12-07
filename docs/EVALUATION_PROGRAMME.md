# Aevora Agricultural Robotics Evaluation Programme

## Purpose

We are seeking technical feedback from developers and organisations building wheeled agricultural and outdoor robots.

The programme is intended to establish whether Aevora's per-wheel grip estimation, uncertainty representation and traction-aware torque recommendations are relevant to a prospective robot platform.

## Suitable evaluation partners

A relevant partner may have:
- A wheeled agricultural rover or outdoor mobile robot.
- Access to wheel-speed and IMU observations.
- Access to requested and preferably applied motor torque.
- A controls or autonomy engineer able to assess integration and safety.
- A defined terrain-adaptation or traction problem.

## Suggested evaluation stages

### 1. Discovery discussion

Understand the platform, current control architecture, operating conditions and the problem the engineering team wants to investigate.

### 2. Compatibility assessment

Review available sensor signals, units, update rates, vehicle parameters and control interfaces. No assumption is made that every robot is compatible.

### 3. Offline demonstration

Use the public simulation and documented benchmark to explain Aevora's current behaviour and limitations.

### 4. Controlled technical evaluation

If both parties agree, define a bounded evaluation using approved data or a controlled test environment. Agree metrics, baseline, data handling, responsibilities and safety requirements before any work begins.

### 5. Commercial discussion

Only after technical fit and value are established should the parties discuss paid feasibility work, integration, deployment licences or enterprise terms.

## What we need to learn

- How does the robot estimate wheel slip or ground conditions today?
- Which sensor signals are available, and at what update rates?
- Are requested and applied wheel torques separately observable?
- What operating conditions cause the current controller difficulty?
- Which outcomes matter most: progress, slip, energy, soil disturbance, uptime or another metric?
- What safety and validation process is required before trying a new control recommendation?

## Data and safety

Do not send confidential designs, credentials, personal information or proprietary datasets through public repository issues or discussions.

Any transfer of non-public data requires an agreed purpose, authorised access, appropriate security and written terms. No physical robot should be controlled by an experimental Aevora build without independent engineering review, hardware safety limits, emergency stop and a controlled test plan.

## Commercial status

This is an invitation to discuss technical evaluation. It is not a binding offer, a guarantee of performance, a commercial licence or a commitment to deliver a particular integration. Scope, fees, ownership, confidentiality and other terms must be agreed separately in writing.
