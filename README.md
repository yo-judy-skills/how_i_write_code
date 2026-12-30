# how_i_write_code

## Overview
`how_i_write_code` is a professional software-engineering skill: a reusable operating protocol for planning, implementing, securing, testing, packaging, and verifying code. It was built from research into mainstream languages, efficient less-common languages, defensive security, resource management, and code quality control, then distilled into mandatory gates rather than advice.

The central principle is simple: professional code is not merely code that works once. It is code built to budget, secured according to risk, measured for resources, tested at boundaries, packaged for installation, documented for reuse, and corrected from evidence on the target device.

## Features
- Estimate-first workflow: time, token/compute budget, quota impact, and approval thresholds before significant work.
- Quality over speed and professionalism as economy: plan first, sample before batch, avoid wasted quota and rework.
- Learn before coding: read existing code, tests, licenses, issues, and current official documentation for the exact versions in use.
- Language selection guidance across Python, JavaScript/TypeScript, Java, C#, C, C++, Go, Rust, PHP, Kotlin, Swift, SQL, plus Zig for systems performance and Elixir/BEAM for concurrency and fault tolerance.
- Defensive cybersecurity: threat modeling, least privilege, input validation, secret handling, dependency and supply-chain controls, privacy by design, and AI/agent governance.
- Resource management: CPU, memory, I/O, network, storage, battery, time, cost, and token budgets, with profiling, caching, batching, backpressure, and concurrency limits.
- External-tool documentation for future efficiency: purpose, version/source, setup, exact commands, inputs/outputs, permissions, failures, fixes, verification, and reusable recipes, without secrets.
- Quality control: risk-based test depth, traceability, known-good versus new artifact comparison, packaged-artifact acceptance, and device verification.

## Workflow and Gates
1. **Scope and estimates.** Define user, problem, deliverable, target system/device, out-of-scope items, time estimate, compute/token estimate, and approval threshold.
2. **Evidence before synthesis.** Inspect the repository and official sources first; record contradictions and gaps instead of inventing facts.
3. **Design and budgets.** Choose architecture, data model, interfaces, security controls, and resource budgets before implementation.
4. **Sample before batch.** Build the smallest representative slice and get approval before wide changes.
5. **Implement defensively.** Validate external input, protect secrets, minimize permissions, handle errors explicitly, and keep changes reviewable.
6. **Test by risk.** Static checks, unit/integration/contract tests, property and fuzz tests for invariants and hostile input, end-to-end tests for critical journeys, performance against budget, negative security tests, accessibility and RTL checks where relevant.
7. **Package and verify the artifact.** Test the final packaged artifact, not only source. Compare known-good and new artifacts field by field: manifest, permissions, resources, signing, alignment, SDK/API levels, and install route.
8. **Acceptance on target.** An artifact not accepted on the target device is "ready for acceptance testing", not "ready". Close defects only after confirmation on the fixed artifact plus a permanent regression gate.

## Installation and Use
This repository is a skill package, not a standalone application. To use it with a compatible agent system, copy the `how_i_write_code` folder into that system's custom-skills directory, then invoke it for coding tasks so the agent loads `SKILL.md` and the references before planning or writing code.

For human use, read `SKILL.md` as the operating checklist and `references/quality-control.md` for the detailed QA/QC gates.

## Repository Structure
- `SKILL.md` - the main skill instructions and gates.
- `skill.yaml` - skill metadata.
- `references/quality-control.md` - English summary of the quality-control framework.
- `references/sources.md` - research sources and references.
- `LICENSE` and `NOTICE.md` - rights and authorship.

## Verification
The skill was verified locally by checking file structure, internal references, absence of secret patterns, and consistency between the skill, the detailed coding instructions, and the QA reference. Its gates were also applied to real projects, including a known-good versus new Android package investigation where local tests passed but the target device rejected a build; that failure became a permanent acceptance gate.

## Limitations
- This is a source-based operational framework, not a certification and not a claim to know everything.
- Language, framework, standard, and platform versions must be re-verified in each project.
- Paid standards were not reproduced; only public concepts and summaries were used.
- No process can guarantee zero defects. The goal is earlier detection, honest evidence, and correction from target-device truth.

## Authorship and Rights
Copyright (c) 2026 Yo and Judy Garland. All rights reserved. See `LICENSE` and `NOTICE.md`. Publication does not grant an open-source license.
