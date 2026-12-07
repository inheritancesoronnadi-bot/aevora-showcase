# Developer Preview status

**Target:** December 11, 2026  
**Current status:** Preparation and release validation.

The project has passed 57 automated tests in the local development environment, and has completed simulation diagnostics and a preliminary throttle-smoothing sweep. Those results do not replace a clean-machine installation test, an independent developer evaluation, security review or physical validation.

## Release gates

- [ ] Clean installation tested in a fresh environment.
- [ ] SDK example completed from documented instructions.
- [ ] API authentication tested with missing, incorrect and correct keys.
- [ ] Full automated test suite rerun on the exact release commit.
- [ ] `.env`, keys, tokens, local databases and private logs excluded.
- [ ] Public documentation checked against actual package behaviour.
- [ ] Benchmark report and limitations reviewed.
- [ ] Software ownership, third-party notices and licence decision completed.
- [ ] Hosted-service availability and terms clearly described, if offered.
- [ ] Independent safety responsibilities documented.

A target date is not a claim that these gates have passed. Do not announce the Developer Preview as released until the required gates are satisfied.
