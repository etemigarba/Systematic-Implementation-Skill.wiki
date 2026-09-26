# Systematic Implementation Skill Wiki

Welcome to the Systematic Implementation Skill wiki. This skill provides a gate-controlled SDLC pipeline for Claude Code.

## Quick Links

- [Installation](Installation.md)
- [Quick Start](Quick-Start.md)
- [Pipeline Phases](Pipeline-Phases.md)
- [Profiles](Profiles.md)
- [Gates and Artifacts](Gates-and-Artifacts.md)
- [Templates](Templates.md)
- [E2E Simulation](E2E-Simulation.md)
- [FAQ](FAQ.md)

## Overview

The Systematic Implementation Skill enforces a disciplined, gate-controlled software lifecycle on every development task. It routes requests to one of five profiles (CONSULT, HOTFIX, FEATURE, GREENFIELD, AUDIT) and executes a 13-phase pipeline with mandatory exit gates.

## Key Features

- **Gate-Controlled**: Cannot advance past failed gates without explicit waiver
- **Artifact-Driven**: All phase outputs persist to docs/ directory
- **Profile-Routed**: Right-sized workflows for different work types
- **Traceable**: Phase 10 requires complete requirement-to-test traceability
- **Session-Resilient**: State serialized to docs/handoff.md on session end
- **Skill-Orchestrated**: Invokes 40+ third-party skills as interchangeable actors

## Getting Started

1. Install the skill: ./install.sh (or .\install.ps1 on Windows)
2. Restart Claude Code
3. Run: /systematic-implementation
4. Follow the pipeline phases

## Support

- [GitHub Issues](https://github.com/etemigarba/Systematic-Implementation-Skill/issues)
- [GitHub Discussions](https://github.com/etemigarba/Systematic-Implementation-Skill/discussions)
