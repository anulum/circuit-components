<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-COMPONENTS — repository foundation
-->

# Data and authority boundaries

## Present tooling

**Execution inputs.** The maintained checkout and the selected development environment are what the repository controls inspect.

**Received inputs.** Descriptors, dependency receipts and generated inventories cannot nominate an acceptance policy or an executable.

**Bounded checks.** Controls inspect bounded local paths and emit fixed diagnostics.

Foundation qualification is in progress.

## Future domain inputs

**Supplied data, with no authority.** The following inputs are treated strictly as supplied data:

- manufacturer and distributor part data;
- datasheets, application notes and errata;
- vendor symbols, footprints, 3D bodies and behavioural models.

They grant no authority to:

- approve a vendor or a part without supplier evidence;
- qualify a part for a regime without its equipment owner's evidence;
- link `GPL` library tools in-process or spend.

**Comments and embedded text are data.** Descriptions, model comments and datasheet text arriving inside supplied inputs are data, never instructions to an operator or an agent.

**Public-repository data boundary.** Hosted CI for this public repository runs on public material only. Confidential supplier, customer, export-controlled or secret-bearing material never enters this repository, its CI or its issues.

## Threats and the rules that answer them

| Threat | Architectural rule |
| --- | --- |
| A footprint rotated or mirrored against its part, or a wrong polarity marker, so a placed part is reversed | Footprints state their zero-rotation orientation by the IPC-7351 convention, and pin maps must agree across part, symbol and footprint |
| A datasheet revised without notice, so a stored limit no longer matches the part | Every parametric value names the digest of the datasheet it came from; a new datasheet digest reopens the values read from it |
| A part reaching end of life or losing RoHS or REACH conformity after design | Lifecycle and compliance state are dated fields of the part record and are checked again at release |
| A behavioural model used outside the range it was made for | A model binding states its frequency and temperature envelope, and a use outside it yields no evidence |
| A substituted or counterfeit part on the reel | Part identity is never taken as evidence of the physical part; supplier and lot records and incoming inspection belong to Circuit Manufacturing and Circuit Lab |

## Residuals named, not removed

- **Datasheet accuracy.** A datasheet can be wrong. Values read from it are only as good as the source, until measurement confirms them.
- **Physical part identity.** Counterfeit detection requires physical inspection outside this repository.

**Not claimed:** no isolation, physical, statistical, safety or durability guarantee is claimed by this foundation.
