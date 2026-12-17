![Buddy — EKN8XT project cover](assets/preview.svg)

# Buddy

**An assistant built around explicit approval boundaries.**

[Overview](#project-overview) · [Architecture](#system-architecture) · [Screenshot](#authentic-application-screenshots) · [Validation](#testing-and-validation) · [Roadmap](#future-roadmap)

## Project overview

Buddy is a private personal assistant with a dashboard, job handling, tool adapters and Android companion modules. Eric reports using Buddy OS on his Android smartphone. This showcase focuses on the reviewed control paths and a data-free interface preview.

This is a documentation showcase. The original application remains private; no executable application, private source history or production configuration is distributed here.

## Project vision and objectives

Explore useful AI-assisted workflows while preserving a visible distinction between a proposed action, explicit approval and an action that has actually run.

## Key features

| Area | Implemented state and evidence boundary |
| --- | --- |
| Dashboard and assistant interface | Present in source; the current MSI captures show the original client with synthetic API responses. |
| Job handling and tool adapters | Implemented modules in the reviewed source; no live job is shown in this package. |
| Approval-based file changes | Reviewed proposal and guard mechanisms; isolated tests exercise selected controls. |
| Android companion | Source present and use reported by Eric; this package includes no independent real-device acceptance. |
| Protected policy and test paths | Selected evolution-policy guards checked by an isolated synthetic test suite. |

## Technology stack

**Node.js** · **JavaScript** · **Python** · **Android**

These technologies describe the reviewed project, rather than a claim of independent mastery or a list of earned qualifications.

## System architecture

The dashboard and companion feed application job handlers. Tool operations pass through proposal and approval controls before adapters act on local resources. Model-provider integration is configuration-dependent. This is an application control layer, not a complete operating-system sandbox.

![Buddy conceptual component overview](assets/architecture.svg)

```mermaid
flowchart LR
  UI["Dashboard / Android companion"] --> JOB["Job handlers"]
  JOB --> PROPOSE["Proposed operation"]
  PROPOSE --> APPROVAL["Explicit approval checks"]
  APPROVAL --> TOOL["Tool adapters"]
  TOOL --> LOCAL["Local resources"]
  MODEL["Configured model provider"] -.-> JOB
```

[Architecture notes and integration boundaries](docs/architecture.md)

## Authentic application screenshots

![Buddy OS home with chat, voice and planner navigation](assets/screenshots/1.png)

*Buddy OS home with chat, voice and planner navigation.*

![Planner with an empty reminder list](assets/screenshots/2.png)

*Planner with an empty reminder list.*

![New reminder confirmation form before entry or submission](assets/screenshots/3.png)

*New reminder confirmation form before entry or submission.*

Captured on the MSI on 17 December 2026 using original application client assets and synthetic API responses in an isolated offline browser. Connection indicators describe the fixture environment. No live model, tool execution, persistence or delivery was tested. The German application interface remains unchanged.

[Current MSI project update](docs/msi-project-update.md) · [Capture provenance](docs/screenshots.md)

## My role and contributions

I define the personal use case and creative direction, and I have confirmed that I use Buddy OS on Android. I required a separate presentation that protects private application data. This establishes product ownership and reported use, not sole authorship of every tool, guard or Android component.

The application is developed with AI assistance. This presentation does not attribute every line of code to me or infer independent authorship from a commit author name. I discuss implementation contributions through concrete changes, the reasoning behind them and the checks performed.

## AI-assisted development

I use ChatGPT and Codex for planning, implementation support, debugging and test work. The audit runs quoted below and the preparation of this documentation were carried out by Codex. My product decisions, AI-generated implementation work and independently evidenced contributions are described separately.

## Technical challenges and solutions

### Keeping automated edits away from their own guardrails

Protect selected control and test paths; retain regression checks when evaluating proposed edits.

### Handling changed files after approval

Review content hashes again before applying a proposal so an earlier approval is not silently applied to a different file state.

### Separating interface, model and device evidence

Describe the captures as original client views with synthetic API responses. Do not infer agent execution or Android acceptance from a dashboard image.

## Testing and validation

The following are recorded results from earlier local reviews, **not new full-application runs for this showcase**. The private implementation is not shipped with this repository, so these results cannot be reproduced from this documentation alone.

| Check | Recorded result | Scope |
| --- | --- | --- |
| Node suite | 373 passed; 1 skipped | Earlier configured private review |
| Python suite | 16 passed | Earlier configured private review |
| Evolution-policy extraction | 3 passed | Phase 3 isolated synthetic tests |

[Validation scope and limitations](docs/validation.md)

## Current development status

The MSI handoff describes a working tree with substantial uncommitted changes. Its HEAD alone does not identify all captured client code. Earlier private-review test results in this README are historical and are not validation of the current MSI working tree.

The application is functional and continuously developed according to Eric’s confirmed report. Technical acceptance and production readiness are separate assessments.

The MSI screenshots contain no model reply or executed job. Selected approval checks are not a full sandbox or proof of safety for every tool. Real-device Android behavior and configured external services require separate acceptance. Avatar and voice rights remain distinct from software testing.



## Future roadmap

These are proposed next steps, not completed features or release commitments.

- Demonstrate a bounded proposal/approval flow with isolated synthetic files.
- Accept Android workflows on the actual device and document their limits.
- Expand stale-state and provider-failure regression cases.
- Keep private memory, connected accounts and voice material out of public demos.

## About and links

**Eric Klauß — Aspiring Software Engineer | Full-Stack Development & AI Integration**

[Portfolio](https://ekn8xt.com) · [LinkedIn](https://www.linkedin.com/in/eric-klauss) · [GitHub](https://github.com/TGrayFox) · [WBS learning work](https://github.com/lane26independentmovies-gif)

## License and credits

No software or media license has been assigned to this showcase. Public availability alone does not grant reuse rights. Application imagery and any visible third-party marks remain subject to their respective rights. The original application interface is retained; the project cover and architecture graphics were prepared specifically for this presentation.
