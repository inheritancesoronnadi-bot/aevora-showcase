# Two-minute Aevora technical demonstration

## Objective

Show the relationship between observations, grip beliefs, planner recommendations and measured simulation outcomes. Do not present the simulation as a physical-robot result.

## Suggested sequence

**0:00–0:20 — Problem**

Show the simulated four-wheel rover and explain that the left wheels encounter a five-metre low-grip patch while the right wheels remain on dry ground.

**0:20–0:45 — Baselines**

Show the naive pass-through controller and the rule-based traction controller. Explain that the same simulated scenario and random-seed set are used for comparison.

**0:45–1:15 — Aevora estimation**

Show the four per-wheel grip estimates and uncertainty as the rover enters the mud. Point out that the left and right wheels receive different estimates in this simulation.

**1:15–1:40 — Planning and action**

Show the recommended per-wheel torques and selected throttle scale. Explain that the planner uses an EFE-inspired risk-plus-information heuristic and per-wheel torque caps.

**1:40–2:00 — Results and limitations**

Show the benchmark table. State the measured slip reduction and distance trade-off. Finish by saying the results are simulation-only and invite developers to discuss whether this capability is relevant to their robot.

## Narration guardrails

- Say “simulation” whenever presenting benchmark results.
- Do not claim field-tested, production-ready, safety-certified or universally superior performance.
- Do not imply that Aevora replaces navigation or the robot's independent safety controller.
- Do not show API keys, private source code, local file paths, customer data or credentials.
