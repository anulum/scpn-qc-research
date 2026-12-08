<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-RESEARCH — repository foundation
-->

<p align="center">
  <img src="docs/assets/scpn_qc_research_header.png" width="1280" alt="SCPN QC Research — a paper-specific model links its assumptions to a falsifiable experiment">
</p>

# SCPN QC Research

[![Repository correctness](https://github.com/anulum/scpn-qc-research/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-qc-research/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24981639.svg)](https://doi.org/10.5281/zenodo.24981639)

SCPN QC Research is being built as the research home of the SCPN quantum computing repositories: paper-specific model parameters, adapters to other SCPN systems, hypotheses and scientific experiments, kept apart from the generic numerical primitives. It is explicitly not a stable interface. It covers:

- paper-specific parameter sets with their immutable reference values;
- adapters that connect the quantum repositories to other SCPN systems, registered through entry points;
- hypotheses stated so that an experiment can refute them;
- experiment records with their protocol and outcome, including refutations.

SCPN QC Research is part of the **SCPN Quantum Computing Systems** group (SCPN-QUANTUM-COMPUTING-SYSTEMS). The [group and project map](https://github.com/anulum/scpn-quantum-control/blob/main/docs/ecosystem.md) shows the group's repositories, their dependencies and where this repository sits.

**What this checkout holds:** repository validation tooling and documentation only. Full foundation qualification is in progress.

There is no register or experiment command, no registered record format, and no stored hypothesis, parameter set or experiment.

**What does not exist yet:**

- a parameter set or adapter or its CI;
- a hypothesis or experiment record;
- a registered record schema;
- any source moved from SCPN Quantum Control.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| Model parameter set | Paper-specific parameters with their immutable reference values and source |
| Hypothesis | A statement an experiment can refute |
| Experiment record | One experiment with its protocol, outcome and refutations |
| Adapter registration | An entry-point registration that connects a generic member to a research adapter |

**Static imports:** the public interfaces of any stable member; nothing imports it. A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

**Records read without importing their code:**

| Source | Records consumed |
|---|---|
| SCPN Quantum Control releases | existing research parameter values and adapter outputs at a pinned release, by digest, for parity checks |

**Downstream:** research users only; generic members reach its adapters through entry points, never by import.

**Explicit non-claims and operating boundaries:**

- This repository is not a stable interface; its contents may change between releases.
- A paper-specific prior never enters a generic member silently: it is registered through an entry point.
- A refuted hypothesis stays on record.
- Source moves here from SCPN Quantum Control only through a reviewed, history-preserving extraction with a written rollback plan.

## Current tooling

Repository controls inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every parameter set will be checked against its immutable reference values and source, and every experiment will fix its protocol and refutation condition before its outcome is recorded.

None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff).

Every release's source archive is deposited on Zenodo under the concept DOI [10.5281/zenodo.24981639](https://doi.org/10.5281/zenodo.24981639), which resolves to the newest version.

**Not claimed:**

- a hosted service or a released package;
- a public CI status;
- a stored hypothesis, a parameter set or an experiment outcome.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-12-02. Requests for permission: contact the
rightsholder through the contact listed in this repository.
