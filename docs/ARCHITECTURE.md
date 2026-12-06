<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-RESEARCH — repository foundation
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
| Model parameter set | Paper-specific parameters with their immutable reference values and source | Source publication and reference values |
| Hypothesis | A statement an experiment can refute | Refutation condition stated in advance |
| Experiment record | One experiment with its protocol, outcome and refutations | Protocol fixed before the outcome |
| Adapter registration | An entry-point registration that connects a generic member to a research adapter | Entry-point identity and version |

## Isolation

- **Entry points only.** Generic members never import this repository.
- **Dependencies.** A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

## Planned record schemas

- `scpn_qc_research.model_parameter_set.v1`
- `scpn_qc_research.hypothesis.v1`
- `scpn_qc_research.experiment_record.v1`
- `scpn_qc_research.adapter_registration.v1`

These are planned identifiers. None of them is registered or qualified here.

Read [validation tooling](validation-tooling.md) for the executable repository interfaces.
