# 🔥 Tera Harness — Swarm Management for Hermes Agent

> Autonomous agent swarm management. Run Registry, Lane System, Completion Routing, Recovery Sweeper, Human Gate. Built on Hermes Agent.

**Tera Harness** is the Swarm Management layer of [Industry OS](https://github.com/bytheby72/industry-os) — an open-source operating system for autonomous business intelligence.

## Architecture

```
┌─────────────────────────────────────────────┐
│              Tera Harness                    │
│  ┌─────────┐  ┌──────────┐  ┌────────────┐  │
│  │ Registry│  │  Lanes   │  │  Sweeper   │  │
│  │ (SQLite)│  │ (4 lanes)│  │ (recovery) │  │
│  └────┬────┘  └────┬─────┘  └─────┬──────┘  │
│       │            │              │          │
│  ┌────┴────────────┴──────────────┴──────┐   │
│  │         Completion Routing             │   │
│  │    (event bus + cron dispatcher)       │   │
│  └────────────────┬──────────────────────┘   │
│                   │                           │
│  ┌────────────────┴──────────────────────┐   │
│  │           Human Gate                   │   │
│  │     (approve / shelve / modify)        │   │
│  └───────────────────────────────────────┘   │
│                                               │
│  Built on: Hermes Agent                       │
│  (cron, delegate_task, skills, memory)        │
└─────────────────────────────────────────────┘
```

## Core Principles

1. **Completion is a routing problem, not a return value** — agents push events to a bus, never return results to parents
2. **State outlives the run** — every run has a durable UUID, survives restarts
3. **Queues matter more than prompts** — coordination is queue infrastructure, not prompt engineering
4. **Roles enforced in control plane, not prompts** — orchestrator can spawn, leaf cannot (enforced at tool level)
5. **The sweeper makes the system real** — without orphaned run recovery, swarms degrade

## Components

| Component | Description | File |
|-----------|-------------|------|
| **Run Registry** | SQLite database tracking every agent run | `references/registry.md` |
| **Lane System** | 4 isolated queues: scout, research, fulfill, delivery | `references/lanes.md` |
| **Completion Routing** | Event bus dispatching results to next stages | Built into registry |
| **Control Plane** | Telegram commands: status, kill, steer, gate | `references/control-plane.md` |
| **Recovery Sweeper** | Cron job recovering stuck/orphaned runs | `references/sweeper.md` |
| **Human Gate** | Single human decision point: approve/shelve/modify | Built into SKILL.md |
| **OMP Bridge** | Bridge to oh-my-pi as worker in fulfill lane | `references/omp-bridge.md` |
| **Hashline** | SHA256 hash chain for event integrity | `SKILL.md §8` |
| **Stream Rules** | Trigger-based context rules | `SKILL.md §9` |

## Quick Start

```bash
# 1. Install the skill into Hermes
cp -r tera-harness ~/.hermes/skills/tera-harness

# 2. Verify it loads
hermes skill list | grep tera-harness

# 3. Initialize registry
python3 tera_registry.py init

# 4. Spawn your first scout run
python3 tera_registry.py spawn "scrape AVS.by for BR-M12-44-K47" --lane scout

# 5. Start the dispatcher (routes events between lanes)
hermes cron create "tera-dispatcher" "*/2 * * * *" \
  --prompt "Run tera-dispatcher: check registry for new events and route them" \
  --skill tera-harness

# 6. Start the sweeper (recovers orphaned runs)
hermes cron create "tera-sweeper" "*/5 * * * *" \
  --prompt "Run tera-sweeper: find and recover orphaned/stuck runs" \
  --skill tera-harness
```

## Recovery

If the swarm goes silent:

```bash
# Check registry health
python3 tera_registry.py status

# Find orphaned runs
python3 tera_registry.py orphans

# Verify event chain integrity
python3 tera_registry.py verify <run_id>

# Manual sweep
python3 tera_sweeper.py --force
```

## Industry OS Context

Tera Harness is **Layer 2** of Industry OS:

```
Layer 4: Intelligence Pipelines
Layer 3: Business OS
Layer 2: Swarm Management  ← YOU ARE HERE
Layer 1: DevOps Core
Layer 0: Hermes Agent
```

## License

MIT
