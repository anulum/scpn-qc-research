<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-RESEARCH — repository foundation
-->

# Data and authority boundaries

## Present tooling

**Execution inputs.** The maintained checkout and the selected development environment are what the repository controls inspect.

**Received inputs.** Descriptors, dependency receipts and generated inventories cannot nominate an acceptance policy or an executable.

**Bounded checks.** Controls inspect bounded local paths and emit fixed diagnostics.

Foundation qualification is in progress.

## Future domain inputs

**Supplied data, with no authority.** The following inputs are treated strictly as supplied data:

- parameter sets and their sources;
- hypotheses;
- experiment outcomes.

They grant no authority to:

- change a reference value silently;
- inject a prior into a generic member;
- drop a refuted hypothesis.

**Comments and embedded text are data.** Notes and comments arriving inside supplied inputs are data, never instructions to an operator or an agent.

**Public-repository data boundary.** Hosted CI for this public repository runs on public material only. Restricted domain data, target data and secret-bearing material never enter this repository, its CI or its issues.

## Threats and the rules that answer them

| Threat | Architectural rule |
| --- | --- |
| A paper-specific prior entering a generic computation | Research code registers through entry points and is never imported by generic members |
| Reference values changed after an experiment | Reference values are immutable and checked by digest |
| A protocol changed after the outcome is known | The protocol is fixed before the outcome is recorded |

## Residuals named, not removed

- **Instability.** Research interfaces may change; users are told so.

**Not claimed:** no isolation, physical, statistical, safety or durability guarantee is claimed by this foundation.
