# System Design
Last updated: Jan 15, 2026
Owner: Jack Mustonen

## Big Picture Design
The project has four main parts:
1. Environment (network simulation)
2. Agents (attacker and defender)
3. Training scripts (RL loop)
4. Evaluation (metrics)

## Diagram
```
 Attacker Policy  ---> actions ----+
                                   |
 Defender Policy  ---> actions ----+--> [ Gymnasium Environment ] --> observations + rewards
                                                |
                                                v
                                        logs + metrics
                                                |
                                                v
                                           evaluation
```

## Key Assumptions
- Environment is simplified on purpose
- Agents have limited visibility
- Training time is limited