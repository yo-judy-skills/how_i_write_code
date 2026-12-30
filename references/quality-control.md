# Quality Control Summary

This English summary replaces a detailed non-English reference for publication.

## Core Rules
- Local testing does not prove the target device. An artifact not accepted on the target device is "ready for acceptance testing", not "ready".
- QA prevents defects; QC detects them. Verification asks whether the product was built right; validation asks whether the right product was built for the user in the real context.
- Test depth follows risk: harm, probability, irreversibility, and exposure. Small reversible work does not need aviation process; irreversible work must not be treated as small.
- Entry and exit gates are defined in advance. A blocker stops work or requires a written waiver with residual risk.
- Traceability links requirement and risk to code, test, result, and evidence. Every "works" claim needs version, hash where relevant, environment/device, expected result, actual result, and what was not tested.
- Technique follows risk: static checks first, unit/integration/contract tests, property tests for invariants, fuzzing for external input, end-to-end tests only for critical journeys, performance against budget and tail latency, negative security tests, and accessibility/RTL checks.
- Coverage is a diagnostic, not a target. Flaky tests are quarantined with an expiry date.
- The packaged artifact is what is tested: identity, hash, secret scan, and signing/provenance appropriate to risk.
- Known-good versus new comparison is mandatory when a previous version works and a new one fails: pin identity, use the same tools, diff packaging/manifest/resources/permissions/signing/alignment/DEX/SDK field by field, classify differences, bisect deltas, fix in a new version, and add a permanent regression gate.
- Installer acceptance covers integrity, parse/install/open smoke tests, clean install, upgrade with data, rollback, permissions, signature continuity, ABI/API guards, offline behavior, first run, crash capture without private content, exact user error text, and uninstall.
- Defects close only after confirmation on the fixed artifact plus regression protection. Severe, repeated, or escaped defects get a blameless root-cause analysis, and every lesson becomes a test, gate, or checklist item, or is explicitly rejected with reasons.
- Metrics need operational definitions and counter-metrics to avoid Goodhart effects.
