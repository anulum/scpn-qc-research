<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-RESEARCH — repository foundation
-->

# Decision: keep paper-specific models and research adapters in SCPN QC Research

## Context

Paper-specific constants and adapters inside generic modules make every user depend on research choices they did not make. Keeping them in one explicitly non-stable repository, reached only through entry points, keeps the generic members clean and the research honest about its status.

## Decision

**What SCPN QC Research owns:**

- model parameter set;
- hypothesis;
- experiment record;
- adapter registration.

**What it imports:** the public interfaces of any stable member; nothing imports it.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| generic Hamiltonian construction | SCPN QC Core |
| dynamics and solvers | SCPN QC Sim |
| benchmarks and reproduction | SCPN QC Bench |

## Consequences

**What can be qualified now:** repository governance and validation tooling, before domain code exists.

**What it cannot qualify:** unimplemented schemas, checks or records.

**Architectural consequences:**

- Generic members reach research code only through entry points.
- Hypotheses and refutations are recorded together.
- A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.
