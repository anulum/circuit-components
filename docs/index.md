<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-COMPONENTS — repository foundation
-->

# Circuit Components

Circuit Components is being built to give every electronic part one checkable identity. On that identity it binds typed symbols, IPC-7351 footprints, derating profiles and behavioural models, all deterministically. Its current executable surface is repository validation tooling. It has no installed part registry, footprint generator, derating checker or qualified record schema.

A library entry is not a physical part, a derating limit is not a qualification, and a model gives evidence only inside its stated envelope.

Read [Architecture](ARCHITECTURE.md), [validation tooling](validation-tooling.md), [data boundaries](THREAT_MODEL.md) and the [repository boundary decision](adr/0001-repository-boundary.md).
