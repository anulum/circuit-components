<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-COMPONENTS — repository foundation
-->

# Repository architecture

## Current executable tooling

**What it contains:** the repository's metadata, source-provenance, workflow, dependency-alignment, documentation, inventory and preflight controls.

**What each control does:** it inspects its fixed, declared local scope.

**What received metadata cannot do:** select another acceptance policy or grant domain authority.

Foundation qualification is in progress.

## Intended domain boundaries

| Record | Responsibility | Required evidence |
| --- | --- | --- |
| Part record | Manufacturer part number, manufacturer, approved vendors, parametric bounds, lifecycle and RoHS/REACH state | The datasheet digest behind every parametric value, and vendor approval evidence from supplier records |
| Symbol | Typed units and pins, electrical pin classes, power and isolation tags | Pin-map agreement with the part record and with every bound footprint |
| IPC-7351 footprint | Padstack, courtyard, silkscreen, paste aperture, zero-rotation orientation, polarity marker and 3D body | Density-level and courtyard rules, and an orientation that matches the IPC-7351 zero convention |
| Derating profile | Regime limits for cryogenic, high-voltage pulsed, radiation and thermal use | The equipment owner who set each limit; a limit without an owner stays unqualified |
| Behavioural model binding | SPICE, IBIS or IBIS-AMI, Touchstone and thermal-resistance models with pin maps | The model digest, and the frequency and temperature envelope inside which it may be used |

## Licence isolation

- **Separate-process library tools.** `KiCad` (`GPL-3.0`) library export and checks run strictly in a separate process. Permissive identity and geometry checkers run in-process.
- **Third-party material.** Datasheets, vendor models and standards are referenced by digest and are never redistributed here.
- **Hardware design files.** Symbol, footprint and 3D-body libraries will be licensed under CERN-OHL-S-2.0, with REUSE annotations, when the first of them is added.

## Planned record schemas

- `circuit_components.part_record.v1`
- `circuit_components.symbol_ir.v1`
- `circuit_components.footprint_ipc7351.v1`
- `circuit_components.derating_profile.v1`
- `circuit_components.behavioural_model_binding.v1`

These are planned identifiers. None of them is registered or qualified here.

Read [validation tooling](validation-tooling.md) for the executable repository interfaces.
