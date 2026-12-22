<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-COMPONENTS — repository foundation
-->

# Roadmap

## Current foundation

**Being qualified:**

- repository identity and legal texts;
- architecture and governance;
- native documentation;
- dedicated validation tools.

**Domain capabilities and claims:** empty.

## Capability milestones

1. **The five planned v1 record schemas with golden fixtures** (`part_record`, `symbol_ir`, `footprint_ipc7351`, `derating_profile`, `behavioural_model_binding`).
2. **Part-identity and library checks.** These cover:
   - datasheet digests for every parametric value;
   - pin-map agreement across symbol, footprint and part;
   - IPC-7351 courtyard, density-level and zero-orientation rules;
   - `KiCad` library export in a separate process.
3. **Derating and model-validity checks.** Each limit is bound to its equipment owner, and each model is used only inside its stated envelope.

**Enrolled with every implementation change:**

- strict native typing and linting;
- native documentation;
- meaningful statement and branch coverage;
- affected boundary tests and benchmarks.

**Requires its own evidence and explicit approval:**

- supplier approval, through Circuit Manufacturing;
- the first hardware design library, which brings the CERN-OHL-S-2.0 licence text and its REUSE annotations;
- public activation and release.

No availability date is promised. No performance, yield or productivity gain is promised either.
