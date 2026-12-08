<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-RESEARCH — repository foundation
-->

# Architecture

## Current executable surface

The checkout contains:

- repository validation tooling;
- dedicated tests;
- workflow definitions;
- native documentation.

No domain component of SCPN QC Research is implemented yet. The metadata keeps domain capabilities, claims and qualified record formats empty.

## Intended data flow

1. **State.** A hypothesis is stated with its refutation condition.
2. **Parameterise.** A paper-specific parameter set is recorded with its source and reference values.
3. **Register.** Adapters register through entry points owned here.
4. **Experiment.** An experiment runs under a fixed protocol and its outcome, including a refutation, is recorded.

## Ownership

**This project owns** the planned SCPN QC Research records and their boundary rules.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| generic Hamiltonian construction | SCPN QC Core |
| dynamics and solvers | SCPN QC Sim |
| benchmarks and reproduction | SCPN QC Bench |

## Interpretation

- **Research, not product.** Nothing here is a stable interface.
- **Refutations count.** A refuted hypothesis is a result.

Read [the documentation architecture](docs/ARCHITECTURE.md) for the planned records, domain rules and schema identifiers.
