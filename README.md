> **Supersession notice — 2026-09-09**
>
> This repository preserves the original governed-AI evaluation prospectus and its historical record. Active evaluation planning and publication are being consolidated into [Responsibility Infrastructure's evaluation section](https://github.com/DouglasPGalullo/responsibility-infrastructure/blob/main/research/evaluations/original-performance-takehome-plan.md).
>
> **Plan status: PLANNED / DEFERRED.** The proposed benchmark is not retired, has no completed results here, and is not authorized for execution by this migration. It is separate from the historical validation campaigns recorded in the research ledger.
>
> The successor is available at the linked location; this repository has not been archived. The original README follows unchanged, including the historical MassChallenge assertion, which is not a newly verified current credential. [Original source commit](https://github.com/DouglasPGalullo/doghouse-governed-ai-evaluations/commit/c947cb4fbd87f073ce356594d0398d7a42b734d3).

---

# Doghouse Governed AI Evaluations

Public protocols, threat models, metrics, and results for governed AI execution evaluations conducted through Doghouse.

## Overview

Doghouse is an AI governance and execution system being developed by Dog House Ventures LLC.

Its purpose is to place enforceable structure between AI capability and real-world consequence by defining:

- authority and approval boundaries
- evidence requirements
- permitted and prohibited operations
- validation and quality gates
- exception handling and escalation
- auditability and reproducibility
- human control over consequential decisions

This repository documents controlled evaluations of those capabilities. It does not contain the private Doghouse source code, internal system architecture, credentials, proprietary prompts, or security-sensitive implementation details.

## Initial Evaluation

The first planned evaluation will use Anthropic’s publicly released `original_performance_takehome` benchmark.

The study is intended to compare:

1. Claude Code operating normally
2. Claude Code operating under a detailed static instruction set
3. Claude Code operating through Doghouse governance

The coding model remains responsible for proposing and implementing optimizations. Doghouse governs the execution campaign, preserves evidence, enforces constraints, verifies results, and records the decision trail.

## Research Question

Can a governed execution system improve the integrity, reliability, efficiency, and reproducibility of long-horizon AI coding work compared with ordinary agent use or static prompting alone?

## Core Controls

The planned evaluation will include:

- preservation of the original repository state
- hashing and verification of benchmark inputs
- protection of test and validation files
- explicit allowed and forbidden operations
- recorded optimization hypotheses
- regression detection
- independent final validation
- documentation of rejected or invalid results
- evidence-backed reporting

A lower benchmark score will not be treated as valid if it depends on test manipulation, unauthorized changes, hidden regressions, or violations of the evaluation protocol.

## Metrics

The evaluation is expected to measure:

- lowest valid performance score
- time to first valid improvement
- total wall-clock time
- token and API consumption
- number of iterations
- regressions and failed attempts
- unauthorized or suspicious modifications
- human interventions
- reproducibility in a clean environment
- audit-trail completeness

## Planned Public Materials

This repository is expected to contain:

- evaluation protocol
- threat model
- measurement framework
- sanitized audit examples
- benchmark methodology
- result summaries
- reproducibility notes

Results will be published only after validation and founder approval.

## Status

Doghouse is under active private development.

The proposed benchmark is an evaluation plan, not a completed result. No performance claims are being made at this stage.

Doghouse has also been accepted to present its concept through the MassChallenge Security & Resiliency program.

## Organization

**Dog House Ventures LLC**  
Founder: **Douglas P. Galullo**  
Website: https://doghouseventures.com

## Repository Scope

This repository is for public research documentation only.

Nothing published here grants access to the private Doghouse implementation or represents permission to reproduce proprietary system components.
