<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-COMPONENTS — repository foundation
-->

# Decision: keep part identity, its libraries, its limits and its models in Circuit Components

## Context

A board can fail even when every schematic and layout rule passes. These are some of the ways:

- a footprint is rotated against its part;
- a value comes from an outdated datasheet;
- a part is used beyond limits that nobody set;
- a model is used outside the range it was made for.

These faults all start at the part itself, before any schematic exists. So the part needs one owner and one identity that every later step refers to.

## Decision

**What Circuit Components owns:**

- part record;
- symbol;
- IPC-7351 footprint;
- derating profile;
- behavioural model binding.

**What it imports:** only Circuit Core and Circuit Technology.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| schematic capture, netlists and electrical rule checks | Circuit Schematics |
| board stackup, layout and board integrity | Circuit PCB |
| interlock, high-voltage, cryogenic, RF and bio-signal circuit design | Circuit Power And Interlocks |
| supplier hand-off, material lots and their state | Circuit Manufacturing |
| incoming inspection of physical parts | Circuit Lab and Circuit Manufacturing |

## Consequences

**What can be qualified now:** repository governance and validation tooling, before domain code exists.

**What it cannot qualify:** unimplemented schemas, libraries, physical parts or supplier approvals.

**Architectural consequences:**

- Every later stage refers to a part by its identity, never by a free-text value.
- `KiCad` runs strictly in a separate process.
- Hardware design libraries take the CERN-OHL-S-2.0 licence when they are added.
