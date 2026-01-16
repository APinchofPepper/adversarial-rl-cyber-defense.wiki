# Requirements & Scope
Last updated: Jan 15, 2026
Owner: Jack Mustonen
## MVP Features
### Simulation
- A simple network simulation
- Partial observability and noise (not perfect info)
### Attacker
- scan, probe, exploit, pivot, exfiltrate
### Defender
- monitor, scan, isolate, patch, restore, etc
### Learning
- Train at least one agent with RL
### Output
- Show learning curves and win rates
- Baseline comparisons

## Out of Scope
- Real packet level networking
- Real pentesting tooling
- Larger networks

## Risks
- RL training can be unstable and slow
- Reward shaping might take significant time
- More realism, harder to train