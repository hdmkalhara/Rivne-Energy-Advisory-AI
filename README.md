# Rivne Energy Advisory AI Assistant

**GenAI for Good Challenge 2026 | Cities Edition**

Rivne, Ukraine | Powered by GENIE.AI

## Project Overview

A bilingual energy advisory assistant designed to
support residents, building managers and municipal
energy professionals in making informed energy
efficiency and renovation decisions.

The solution extends GENIE.AI with domain-specific
advisory workflows, structured building inputs,
deterministic energy calculations and local
language-model inference.

## Key Features

- English and Ukrainian energy advisory workflows
- Building energy intensity calculations
- Energy-saving scenario analysis
- Building profile and CSV input
- Context-aware follow-up questions
- Curated energy advisory knowledge
- Explicit calculation assumptions
- Local inference and containerized deployment
- Authentication through the GENIE.AI framework

## Innovation

The solution combines generative AI with
deterministic calculation logic. Numerical
results are calculated rather than guessed by
the language model.

This hybrid approach improves transparency,
reliability and resource efficiency while
retaining natural-language interaction.

## High-Level Architecture

    User Interface
          |
    GENIE.AI Gateway and Authentication
          |
    Customized Backend Orchestration
          |
          +-- Energy Calculation Engine
          +-- Curated Advisory Knowledge
          +-- Local Language Model
          |
    Contextual Advisory Response

## Demonstrated Calculation

Example building:

- Annual consumption: 360,000 kWh
- Heated area: 2,400 square metres
- Baseline intensity: 150 kWh/m2/year

For an assumed 25% reduction:

- Annual savings: 90,000 kWh
- Remaining consumption: 270,000 kWh
- New intensity: 112.5 kWh/m2/year

These are illustrative calculations, not
measured savings from a municipal deployment.

## Technical Documentation

| Document | Description |
|---|---|
| [Architecture](docs/ARCHITECTURE.md) | System design |
| [Deployment](docs/DEPLOYMENT.md) | Deployment approach |
| [Evaluation](docs/EVALUATION.md) | Historical test evidence |
| [User Guides](docs/GUIDES.md) | Application workflows |
| [Provenance](docs/PROVENANCE.md) | Source transparency |
| [Risks and Impact](docs/RISKS-AND-IMPACT.md) | Risks and impact measurement |
| [Traceability](docs/TRACEABILITY.md) | Requirements mapping |
| [Defect Register](docs/DEFECTS.md) | Engineering quality tracking |

## Repository Structure

    patches/       GENIE.AI customizations
    docs/          Technical documentation
    evaluation/    Implementation summary
    examples/      Synthetic building inputs

## Reproducibility

This repository contains a customization patch,
not a standalone distribution of GENIE.AI.

The upstream repository and baseline commit are
recorded in upstream.txt and base_commit.txt.

On a clean checkout of the recorded baseline:

    git apply --check /path/to/patches/rivne-latest.patch
    git apply /path/to/patches/rivne-latest.patch

Runtime dependencies and environment configuration
must be prepared separately.

## Development Status

A functional prototype has been demonstrated in
a GitHub Codespaces environment.

The latest implementation includes subsequent UI
corrections and building profile functionality.
Historical evaluation reports relate to earlier
tested revisions unless otherwise stated.

Municipal pilot validation and production security
hardening remain future work.

## Responsible AI

The assistant provides decision support rather
than certified engineering advice. Recommendations
and savings estimates require appropriate
professional validation before implementation.

## Attribution

Built on the GENIE.AI framework. Upstream software
and third-party components retain their respective
licenses and attribution requirements.

Restricted competition assessment materials,
credentials and private deployment data are not
intended for inclusion in this repository.
