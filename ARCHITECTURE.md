<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-COMPONENTS — repository foundation
-->

# Architecture

## Current executable surface

The checkout contains:

- repository validation tooling;
- dedicated tests;
- workflow definitions;
- native documentation.

No domain component of Circuit Components is implemented yet. The metadata keeps domain capabilities, claims and qualified record formats empty.

## Intended data flow

1. **Part identity.** A part enters with its manufacturer part number, manufacturer, approved vendors, parametric limits and lifecycle state. Every value names the digest of the datasheet it was read from.
2. **Library binding.** A typed symbol and an IPC-7351 footprint are bound to that identity. The footprint carries its zero-rotation orientation and polarity marker, which are later used for placement, and its 3D body. Pin maps are checked across symbol, footprint and part.
3. **Limits and models.** Derating profiles state the limits for a regime and the equipment owner who set them. Behavioural model bindings pin each model by digest and state where it is valid in frequency and temperature.

## Ownership

**This project owns** the planned Circuit Components records and their boundary rules.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| schematic capture, netlists and electrical rule checks | Circuit Schematics |
| board stackup, layout and board integrity | Circuit PCB |
| interlock, high-voltage, cryogenic, RF and bio-signal circuit design | Circuit Power And Interlocks |
| supplier hand-off, material lots and their state | Circuit Manufacturing |
| incoming inspection of physical parts | Circuit Lab and Circuit Manufacturing |
| transistor-level compact device models | Circuit Devices |

## Interpretation

- **A library is not a part.** A symbol or footprint that passes its checks says nothing about the physical part on a reel.
- **Derating is not qualification.** A derating profile states limits; only qualification evidence for that regime, from its equipment owner, qualifies a part.
- **A model is valid only inside its envelope.** A behavioural model used outside its stated frequency or temperature range gives no evidence.

Read [the documentation architecture](docs/ARCHITECTURE.md) for the planned records, domain rules and schema identifiers.
