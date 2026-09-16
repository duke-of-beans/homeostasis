# homeostasis

An operational mode state machine for AI systems, with five states: CRISIS, DEEP_WORK, EXPLORATION, CONSOLIDATION, RECOVERY.

## The problem

Most of the engines in this reasoning stack score or gate a single answer. homeostasis operates one level up: it's not about whether any one output is good, it's about which *mode* the whole system should be operating in right now - because the right behavior under time pressure is genuinely different from the right behavior during open-ended exploration, and a system that doesn't know which mode it's in will apply exploration-mode patience to a crisis or crisis-mode urgency to open research.

## What it does

Five operational states, each with different tolerances for risk, novelty, and speed:

- **CRISIS** - narrow, fast, conservative; find the safe answer now
- **DEEP_WORK** - sustained focus on one hard problem, low tolerance for interruption
- **EXPLORATION** - wide search, high tolerance for dead ends
- **CONSOLIDATION** - integrating what's been learned, pruning what didn't hold up
- **RECOVERY** - deliberately lower load after a demanding stretch

Other engines in the stack can read the current state and adjust their own thresholds accordingly - a veto that's strict in CRISIS mode can afford to be more permissive during EXPLORATION.

## Part of a family

One of several reasoning-layer engines built around routing, scoring, and gating AI behavior on epistemic grounds. See [davidkirsch.me/builds](https://davidkirsch.me/builds) for how they fit together.
