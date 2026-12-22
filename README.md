<img src="https://raw.githubusercontent.com/guillaumeboileaupro/guillaumeboileaupro/main/assets/profile-banner.svg" width="100%" alt="BOILEAU Guillaume - Data Scientist, R&amp;D Engineer, Signal Processing Expert">

**English** | [Français](PORTFOLIO.fr.md)

I build tools to understand complex data, automate engineering work and turn numerical methods into usable software.



## Build better software

From project creation to evidence-based qualification: three complementary tools for the software lifecycle.

### Forge-my-Project

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Forge-my-Project/main/assets/logo.svg" alt="Forge-my-Project logo" width="96" align="right">


**Data and flows:** Project constraints, templates, generated configuration and rollback snapshots.

[Source code](https://github.com/guillaumeboileaupro/Forge-my-Project) · [Releases and downloads](https://github.com/guillaumeboileaupro/Forge-my-Project/releases)


![Python](https://img.shields.io/badge/Python-007D9B?style=flat) ![DevSecOps](https://img.shields.io/badge/DevSecOps-5A2582?style=flat) ![CI/CD](https://img.shields.io/badge/CI%2FCD-347A55?style=flat) ![Git](https://img.shields.io/badge/Git-766F08?style=flat) ![Security](https://img.shields.io/badge/Security-007D9B?style=flat)

Generate secure, reproducible project foundations from a configurable questionnaire.

The questionnaire captures project constraints before generating the repository structure, configuration, agent instructions and quality checks. Controlled writes, backups and rollback protect existing files. It runs locally without an embedded AI model.

**Architecture:** Python server / questionnaire UI / validation / templates / controlled filesystem writes


**Data:** Project constraints, generated configuration, rollback snapshots.

**Release:** [v2.0.0](https://github.com/guillaumeboileaupro/Forge-my-Project/releases/tag/v2.0.0) - VS Code (.vsix)


**Skills:**

![Software architecture](https://img.shields.io/badge/Software%20architecture-5A2582?style=flat) ![secure scaffolding](https://img.shields.io/badge/secure%20scaffolding-5A2582?style=flat) ![rollback](https://img.shields.io/badge/rollback-5A2582?style=flat) ![CI configuration](https://img.shields.io/badge/CI%20configuration-5A2582?style=flat)

**Languages and technologies:** Python 3.11+, POSIX shell, HTML/CSS/JS, GitHub Actions.

**Data model and datasets:** JSON specifications, profiles, templates, file plans, conflict decisions, rollback snapshots.

**Architecture choices:** Validation and rendering are separated from filesystem writes; explicit approval, diff inspection and transactional rollback protect existing files. External skills are pinned by commit and hash. Nine profiles are exercised in CI.

**Technical skills:**

![Python](https://img.shields.io/badge/Python-5A2582?style=flat) ![JSON validation](https://img.shields.io/badge/JSON%20validation-5A2582?style=flat) ![template engines](https://img.shields.io/badge/template%20engines-5A2582?style=flat) ![secure filesystem](https://img.shields.io/badge/secure%20filesystem-5A2582?style=flat) ![Git hooks](https://img.shields.io/badge/Git%20hooks-5A2582?style=flat) ![CI/CD](https://img.shields.io/badge/CI%2FCD-5A2582?style=flat) ![dependency auditing](https://img.shields.io/badge/dependency%20auditing-5A2582?style=flat) ![agent tooling](https://img.shields.io/badge/agent%20tooling-5A2582?style=flat) ![integration testing](https://img.shields.io/badge/integration%20testing-5A2582?style=flat)

### Qualif-my-Project

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Qualif-my-Project/main/assets/logo.svg" alt="Qualif-my-Project logo" width="96" align="right">


**Data and flows:** Versioned JSON findings, risk assessments and evidence persisted in SQLite.

[Source code](https://github.com/guillaumeboileaupro/Qualif-my-Project) · [Releases and downloads](https://github.com/guillaumeboileaupro/Qualif-my-Project/releases)


![Rust](https://img.shields.io/badge/Rust-007D9B?style=flat) ![Docker](https://img.shields.io/badge/Docker-5A2582?style=flat) ![SQLite](https://img.shields.io/badge/SQLite-347A55?style=flat) ![Software testing](https://img.shields.io/badge/Software%20testing-766F08?style=flat) ![AI agents](https://img.shields.io/badge/AI%20agents-007D9B?style=flat)

Assess software quality and risks using reproducible checks and evidence; under development.

A Rust workspace coordinates deterministic checks and optional AI assistance. Docker isolates execution, versioned contracts structure results and SQLite stores evidence. The objective is to assess risks rather than merely count lint warnings.

**Architecture:** Rust workspace / versioned contracts / host gateway / Docker adapters / SQLite


**Data:** Versioned JSON findings and SQLite evidence.

**Release:** No published GitHub release.


**Skills:**

![Risk-based qualification](https://img.shields.io/badge/Risk--based%20qualification-5A2582?style=flat) ![isolation](https://img.shields.io/badge/isolation-5A2582?style=flat) ![contract design](https://img.shields.io/badge/contract%20design-5A2582?style=flat) ![DevSecOps](https://img.shields.io/badge/DevSecOps-5A2582?style=flat)

**Languages and technologies:** Rust, Cargo, SQLite, JSON Schema, Docker, Unix sockets, Ollama.

**Data model and datasets:** Campaigns, commit SHA, approved plan hashes, evidence, checkpoints, verdicts, candidate patches, signed manifests.

**Architecture choices:** Host gateway isolates Git and Docker from the API; digest-pinned containers run adapters on disposable copies. Deterministic verdicts precede advisory AI. HTML/PDF/JSON/JUnit/SARIF reports and signed ZIP evidence use SHA-256 and Ed25519.

**Technical skills:**

![Rust](https://img.shields.io/badge/Rust-5A2582?style=flat) ![typed contracts](https://img.shields.io/badge/typed%20contracts-5A2582?style=flat) ![sandboxing](https://img.shields.io/badge/sandboxing-5A2582?style=flat) ![risk-based testing](https://img.shields.io/badge/risk--based%20testing-5A2582?style=flat) ![static analysis](https://img.shields.io/badge/static%20analysis-5A2582?style=flat) ![dependency auditing](https://img.shields.io/badge/dependency%20auditing-5A2582?style=flat) ![cryptography](https://img.shields.io/badge/cryptography-5A2582?style=flat) ![local LLM](https://img.shields.io/badge/local%20LLM-5A2582?style=flat) ![regression testing](https://img.shields.io/badge/regression%20testing-5A2582?style=flat) ![evidence provenance](https://img.shields.io/badge/evidence%20provenance-5A2582?style=flat)

### my-skills

<a href="https://github.com/guillaumeboileaupro/my-skills">GitHub</a>

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/my-skills/main/assets/branding/my-skills-logo.svg" alt="my-skills logo" width="96" align="right">


**Data and flows:** SKILL.md instructions, metadata and executable scripts.

[Source code](https://github.com/guillaumeboileaupro/my-skills) · [Releases and downloads](https://github.com/guillaumeboileaupro/my-skills/releases)


![Codex](https://img.shields.io/badge/Codex-007D9B?style=flat) ![Claude](https://img.shields.io/badge/Claude-5A2582?style=flat) ![Automation](https://img.shields.io/badge/Automation-347A55?style=flat)

Share reusable instructions and executable workflows for coding agents.

This repository provides reusable skill definitions and executable helpers for Codex and Claude. It complements Forge's project setup and Qualif's assessment workflows without being a separate application.

**Architecture:** Skill directories / executable helpers / installation scripts


**Data:** Skill metadata and executable scripts.

**Release:** No published GitHub release.


**Skills:**

![Agent workflow design](https://img.shields.io/badge/Agent%20workflow%20design-5A2582?style=flat) ![reusable tooling](https://img.shields.io/badge/reusable%20tooling-5A2582?style=flat) ![automation](https://img.shields.io/badge/automation-5A2582?style=flat)


---

**Languages and technologies:** Markdown, shell, Git.

**Data and model:** SKILL.md, metadata, scripts, installation targets.

**Design choices:** Reusable skill directories separate instructions from executable helpers; installation targets Codex and Claude.

![Agent tooling](https://img.shields.io/badge/Agent%20tooling-5A2582?style=flat) ![workflow automation](https://img.shields.io/badge/workflow%20automation-5A2582?style=flat) ![documentation](https://img.shields.io/badge/documentation-5A2582?style=flat) ![reusable interfaces](https://img.shields.io/badge/reusable%20interfaces-5A2582?style=flat) ![shell scripting](https://img.shields.io/badge/shell%20scripting-5A2582?style=flat)

## Explore data and the Universe

Scientific modelling and inference from complex observations.

### Spectral-separation-and-Omega_0

<a href="https://github.com/guillaumeboileaupro/Spectral-separation-and-Omega_0">GitHub</a>


**Data and flows:** Spectral models and stochastic-background parameters.

[Source code](https://github.com/guillaumeboileaupro/Spectral-separation-and-Omega_0) · [Releases and downloads](https://github.com/guillaumeboileaupro/Spectral-separation-and-Omega_0/releases)


![Bayesian inference](https://img.shields.io/badge/Bayesian%20inference-007D9B?style=flat) ![MCMC](https://img.shields.io/badge/MCMC-5A2582?style=flat) ![Spectral analysis](https://img.shields.io/badge/Spectral%20analysis-347A55?style=flat) ![LISA](https://img.shields.io/badge/LISA-766F08?style=flat)

Estimate stochastic gravitational-wave backgrounds and separate overlapping spectral contributions.

**Architecture:** Scientific source repository; component layout not yet verified


**Data:** Spectral models and stochastic-background parameters.

**Release:** No published GitHub release.


**Skills:**

![Spectral separation and stochastic background research](https://img.shields.io/badge/Spectral%20separation%20and%20stochastic%20background%20research-5A2582?style=flat)



### Cosmological_model

<a href="https://github.com/guillaumeboileaupro/Cosmological_model">GitHub</a>


**Data and flows:** Cosmological model parameters and numerical predictions.

[Source code](https://github.com/guillaumeboileaupro/Cosmological_model) · [Releases and downloads](https://github.com/guillaumeboileaupro/Cosmological_model/releases)


![Cosmology](https://img.shields.io/badge/Cosmology-007D9B?style=flat) ![Numerical modelling](https://img.shields.io/badge/Numerical%20modelling-5A2582?style=flat) ![Gravitational waves](https://img.shields.io/badge/Gravitational%20waves-347A55?style=flat)

Model cosmological gravitational-wave sources and investigate parameter sensitivity.

**Architecture:** Scientific source repository; component layout not yet verified


**Data:** Cosmological parameters and numerical predictions.

**Release:** No published GitHub release.


**Skills:**

![Cosmological modelling](https://img.shields.io/badge/Cosmological%20modelling-5A2582?style=flat)



## Push computational limits

Adaptive partitioning, parallel execution and experimental performance evaluation.

### RALPS

<a href="https://github.com/guillaumeboileaupro/RALPS">GitHub</a>

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/RALPS/d22e76a47f492e188509e7af68b2062ef68cc872/assets/branding/rapls-logo.svg" alt="RALPS logo" width="96" align="right">



[Source code](https://github.com/guillaumeboileaupro/RALPS) · [Releases and downloads](https://github.com/guillaumeboileaupro/RALPS/releases)


![Rust](https://img.shields.io/badge/Rust-007D9B?style=flat) ![Parallel algorithms](https://img.shields.io/badge/Parallel%20algorithms-5A2582?style=flat) ![HPC](https://img.shields.io/badge/HPC-347A55?style=flat) ![Benchmarking](https://img.shields.io/badge/Benchmarking-766F08?style=flat)

Investigate adaptive parallel sorting using linear and logarithmic partitions; performance advantage not established.

The method profiles the input distribution, combines linear and geometric boundaries, counts elements per partition and uses prefix sums to redistribute them. Overloaded partitions are recursively subdivided. CPU and GPU performance must be established through comparative benchmarks.




**Release:** No published GitHub release.

**Languages and technologies:** Rust, Cargo, CPU parallelism, Python analytical experiments; CUDA planned.

**Data model and datasets:** Synthetic numeric arrays, uniform and skewed distributions, linear/geometric histograms, partition counts, worker offsets and timings.

**Architecture and design choices:** Bounds reduction feeds a union of linear and geometric grids. Exact counts support partition scoring, prefix sums and disjoint scatter. Recursive refinement and independent leaf sorting avoid a comparative merge. Sequential and parallel recursion exist; GPU device code is not implemented. Initial measurements report about 5x scaling with 12 workers on 6 cores, but only parity with single-thread Rust standard sorting.

**Applied skills:**

![Algorithm design](https://img.shields.io/badge/Algorithm%20design-5A2582?style=flat) ![numerical distributions](https://img.shields.io/badge/numerical%20distributions-5A2582?style=flat) ![parallel histograms](https://img.shields.io/badge/parallel%20histograms-5A2582?style=flat) ![prefix sums](https://img.shields.io/badge/prefix%20sums-5A2582?style=flat) ![memory traffic](https://img.shields.io/badge/memory%20traffic-5A2582?style=flat) ![load balancing](https://img.shields.io/badge/load%20balancing-5A2582?style=flat) ![recursion](https://img.shields.io/badge/recursion-5A2582?style=flat) ![correctness invariants](https://img.shields.io/badge/correctness%20invariants-5A2582?style=flat) ![experimental benchmarking](https://img.shields.io/badge/experimental%20benchmarking-5A2582?style=flat)


---

## Make AI useful

Local inference with practical, privacy-conscious workflows.

### InterviewScribe

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/InterviewScribe/main/assets/interviewscribe-logo.svg" alt="InterviewScribe logo" width="96" align="right">


**Data and flows:** Audio, raw transcripts, edited transcripts, speaker labels and export files.

[Source code](https://github.com/guillaumeboileaupro/InterviewScribe) · [Releases and downloads](https://github.com/guillaumeboileaupro/InterviewScribe/releases)


![Whisper](https://img.shields.io/badge/Whisper-007D9B?style=flat) ![Speech processing](https://img.shields.io/badge/Speech%20processing-5A2582?style=flat) ![Local AI](https://img.shields.io/badge/Local%20AI-347A55?style=flat)

Transcribe interviews locally, distinguish speakers, edit and export transcripts.

Audio is processed locally with Whisper. The raw transcript is preserved separately from corrections, and the desktop workflow supports speaker separation and multiple export formats. Packages exist for Linux, Windows and Android, with incomplete device validation.

**Architecture:** Audio input / local Whisper inference / speaker separation / editing / export


**Data:** Audio, raw and edited transcripts, speaker labels.

**Release:** [v0.3.0](https://github.com/guillaumeboileaupro/InterviewScribe/releases/tag/v0.3.0) - Linux (.deb), Windows (.exe), Android ARM64 (.apk), SHA-256


**Skills:**

![Speech processing](https://img.shields.io/badge/Speech%20processing-5A2582?style=flat) ![local inference](https://img.shields.io/badge/local%20inference-5A2582?style=flat) ![privacy](https://img.shields.io/badge/privacy-5A2582?style=flat) ![cross-platform distribution](https://img.shields.io/badge/cross--platform%20distribution-5A2582?style=flat)

[Releases](https://github.com/guillaumeboileaupro/InterviewScribe/releases)


---

**Languages and technologies:** Rust, Tauri 2, Node.js, pnpm, Whisper, WeSpeaker CAM++.

**Data model and datasets:** Audio/video, timestamped segments, speaker embeddings, immutable raw transcript, reversible edits, subtitles and document exports.

**Architecture choices:** Offline inference with Whisper Tiny through Large v3 Turbo Q5_0; desktop speaker diarisation uses WeSpeaker. Model size and SHA-256 are checked before builds. Native packages target Linux, Windows and Android; manual Windows and Android device validation remain outstanding.

**Technical skills:**

![Speech recognition](https://img.shields.io/badge/Speech%20recognition-5A2582?style=flat) ![signal processing](https://img.shields.io/badge/signal%20processing-5A2582?style=flat) ![diarisation](https://img.shields.io/badge/diarisation-5A2582?style=flat) ![embeddings](https://img.shields.io/badge/embeddings-5A2582?style=flat) ![model packaging](https://img.shields.io/badge/model%20packaging-5A2582?style=flat) ![privacy](https://img.shields.io/badge/privacy-5A2582?style=flat) ![cross-platform builds](https://img.shields.io/badge/cross--platform%20builds-5A2582?style=flat) ![integrity verification](https://img.shields.io/badge/integrity%20verification-5A2582?style=flat) ![document export](https://img.shields.io/badge/document%20export-5A2582?style=flat)

## Everyday engineering

Three distinct applications: railway mobility, numerical recipe calculation and connected-device control.

### OnTime

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/OnTime/main/assets/branding/ontime-logo.svg" alt="OnTime logo" width="96" align="right">


**Data and flows:** Train schedules, departure times, walking durations and user margins.

[Source code](https://github.com/guillaumeboileaupro/OnTime) · [Releases and downloads](https://github.com/guillaumeboileaupro/OnTime/releases)


![Kotlin](https://img.shields.io/badge/Kotlin-007D9B?style=flat) ![Android](https://img.shields.io/badge/Android-5A2582?style=flat) ![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-347A55?style=flat) ![REST API](https://img.shields.io/badge/REST%20API-766F08?style=flat)

Provide railway departure information, reminders and widgets on Android.

The Kotlin domain handles departure timing, walking time and margins. The Android Compose interface presents train information and widgets; live data requires an API key.

**Architecture:** Kotlin domain / Android Compose app / train data / widgets


**Data:** Train schedules, walking durations and margins.

**Release:** No published GitHub release.


**Skills:**

![Mobile architecture](https://img.shields.io/badge/Mobile%20architecture-5A2582?style=flat) ![temporal logic](https://img.shields.io/badge/temporal%20logic-5A2582?style=flat) ![API integration](https://img.shields.io/badge/API%20integration-5A2582?style=flat)

**Languages and technologies:** Kotlin, Android, Jetpack Compose.

**Data and model:** Train schedules, stations, walking duration, departure margins, reminders.

**Design choices:** Android core separates journey calculations from Compose presentation; SNCF data supplies departures and the widget exposes timing information. API credentials are required.

![Mobile development](https://img.shields.io/badge/Mobile%20development-5A2582?style=flat) ![API integration](https://img.shields.io/badge/API%20integration-5A2582?style=flat) ![time calculations](https://img.shields.io/badge/time%20calculations-5A2582?style=flat) ![reactive UI](https://img.shields.io/badge/reactive%20UI-5A2582?style=flat) ![notifications](https://img.shields.io/badge/notifications-5A2582?style=flat) ![widgets](https://img.shields.io/badge/widgets-5A2582?style=flat)

### saponerie

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/saponerie/main/assets/logo/logo.svg" alt="saponerie logo" width="96" align="right">


**Data and flows:** Recipe ingredients, quantities, saponification parameters and saved recipes.

[Source code](https://github.com/guillaumeboileaupro/saponerie) · [Releases and downloads](https://github.com/guillaumeboileaupro/saponerie/releases)


![Rust](https://img.shields.io/badge/Rust-007D9B?style=flat) ![Tauri](https://img.shields.io/badge/Tauri-5A2582?style=flat) ![React](https://img.shields.io/badge/React-347A55?style=flat) ![TypeScript](https://img.shields.io/badge/TypeScript-766F08?style=flat) ![SQLite](https://img.shields.io/badge/SQLite-007D9B?style=flat)

Calculate soap recipes with a dedicated decimal arithmetic engine.

The React interface delegates numerical calculations to a Rust engine through Tauri. Decimal arithmetic avoids unnecessary floating-point rounding in recipe calculations; SQLite stores recipes. Safety-related calculation rules still require qualification.

**Architecture:** React UI / Tauri boundary / Rust decimal engine / SQLite


**Data:** Ingredients, quantities and saved recipes.

**Release:** [v0.1.2](https://github.com/guillaumeboileaupro/saponerie/releases/tag/v0.1.2) - Linux (.deb), Windows (.exe); Android v0.1.1


**Skills:**

![Numerical modelling](https://img.shields.io/badge/Numerical%20modelling-5A2582?style=flat) ![domain separation](https://img.shields.io/badge/domain%20separation-5A2582?style=flat) ![persistence](https://img.shields.io/badge/persistence-5A2582?style=flat) ![packaging](https://img.shields.io/badge/packaging-5A2582?style=flat)

[Releases](https://github.com/guillaumeboileaupro/saponerie/releases)

**Languages and technologies:** Rust, rust_decimal, Tauri 2, React, TypeScript, SQLite, Playwright.

**Data model and datasets:** Versioned SAP ingredient dataset, masses, purity, superfat, water calculation method, recipes and JSON exports.

**Architecture choices:** Pure Rust domain engine independent of UI and persistence; decimal arithmetic avoids binary floating-point artefacts. Tauri IPC connects React to native commands and SQLite. SAP provenance and safety review remain qualification requirements.

**Technical skills:**

![Domain modelling](https://img.shields.io/badge/Domain%20modelling-5A2582?style=flat) ![decimal arithmetic](https://img.shields.io/badge/decimal%20arithmetic-5A2582?style=flat) ![numerical validation](https://img.shields.io/badge/numerical%20validation-5A2582?style=flat) ![IPC](https://img.shields.io/badge/IPC-5A2582?style=flat) ![SQLite](https://img.shields.io/badge/SQLite-5A2582?style=flat) ![data provenance](https://img.shields.io/badge/data%20provenance-5A2582?style=flat) ![accessibility](https://img.shields.io/badge/accessibility-5A2582?style=flat) ![E2E testing](https://img.shields.io/badge/E2E%20testing-5A2582?style=flat) ![native packaging](https://img.shields.io/badge/native%20packaging-5A2582?style=flat)

### control-TV

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/control-TV/main/assets/logo.svg" alt="control-TV logo" width="96" align="right">


**Data and flows:** Device discovery, control commands and JSON-lines messages.

[Source code](https://github.com/guillaumeboileaupro/control-TV) · [Releases and downloads](https://github.com/guillaumeboileaupro/control-TV/releases)


![Python](https://img.shields.io/badge/Python-007D9B?style=flat) ![TypeScript](https://img.shields.io/badge/TypeScript-5A2582?style=flat) ![Tauri](https://img.shields.io/badge/Tauri-347A55?style=flat) ![IPC](https://img.shields.io/badge/IPC-766F08?style=flat) ![Cast](https://img.shields.io/badge/Cast-007D9B?style=flat)

Control compatible televisions and Cast devices locally; hardware validation remains partial.

The TypeScript interface communicates through Tauri and a JSON-lines bridge with a persistent Python control process. Cast and Android TV transports are separated from the UI; hardware support is only partially validated.

**Architecture:** TypeScript UI / Tauri / JSON bridge / Python control service / Cast transport


**Data:** Device discovery and JSON-lines commands.

**Release:** No published GitHub release.


**Skills:**

![IPC](https://img.shields.io/badge/IPC-5A2582?style=flat) ![protocol integration](https://img.shields.io/badge/protocol%20integration-5A2582?style=flat) ![hardware validation](https://img.shields.io/badge/hardware%20validation-5A2582?style=flat) ![diagnostics](https://img.shields.io/badge/diagnostics-5A2582?style=flat)


---

**Languages and technologies:** Python, PyChromecast, Rust, Tauri 2, TypeScript, JSONL.

**Data and model:** Device discovery, device capabilities, commands, responses, connection state.

**Design choices:** A persistent Python bridge handles device protocols while Rust forwards JSONL requests from the desktop UI. Cast and Android TV control share domain concepts; hardware validation remains partial.

![Network discovery](https://img.shields.io/badge/Network%20discovery-5A2582?style=flat) ![protocol integration](https://img.shields.io/badge/protocol%20integration-5A2582?style=flat) ![IPC](https://img.shields.io/badge/IPC-5A2582?style=flat) ![asynchronous I/O](https://img.shields.io/badge/asynchronous%20I%2FO-5A2582?style=flat) ![device abstraction](https://img.shields.io/badge/device%20abstraction-5A2582?style=flat) ![desktop UI](https://img.shields.io/badge/desktop%20UI-5A2582?style=flat)

## Privacy and security

Experiments and tools for personal privacy.

### Password-generator

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Password-generator/main/mdp-logo.png" alt="Password-generator logo" width="96" align="right">


**Data and flows:** Microphone samples, hash output and character selection.

[Source code](https://github.com/guillaumeboileaupro/Password-generator) · [Releases and downloads](https://github.com/guillaumeboileaupro/Password-generator/releases)


![C++](https://img.shields.io/badge/C%2B%2B-007D9B?style=flat) ![GTK](https://img.shields.io/badge/GTK-5A2582?style=flat) ![ALSA](https://img.shields.io/badge/ALSA-347A55?style=flat) ![SHA-256](https://img.shields.io/badge/SHA--256-766F08?style=flat)

Explore password generation from audio-derived entropy; not independently security audited.

The experimental pipeline captures microphone noise using ALSA, processes it with SHA-256 and uses rejection sampling to select characters. The GTK interface exposes generation; this is not proof of cryptographic entropy quality.

**Architecture:** GTK UI / ALSA capture / SHA-256 / rejection sampling


**Data:** Audio samples and hash output.

**Release:** No published GitHub release.


**Skills:**

![C++](https://img.shields.io/badge/C%2B%2B-5A2582?style=flat) ![audio acquisition](https://img.shields.io/badge/audio%20acquisition-5A2582?style=flat) ![sampling algorithms; experimental security design](https://img.shields.io/badge/sampling%20algorithms%3B%20experimental%20security%20design-5A2582?style=flat)

**Languages and technologies:** C++, GTK3, OpenSSL, ALSA.

**Data and model:** Microphone samples, entropy digest, counter, generated character sequences.

**Design choices:** Audio samples are hashed with SHA-256; counter expansion and rejection sampling generate characters without modulo bias. This is not an independently audited cryptographic product.

![C++](https://img.shields.io/badge/C%2B%2B-5A2582?style=flat) ![entropy processing](https://img.shields.io/badge/entropy%20processing-5A2582?style=flat) ![hashing](https://img.shields.io/badge/hashing-5A2582?style=flat) ![rejection sampling](https://img.shields.io/badge/rejection%20sampling-5A2582?style=flat) ![audio capture](https://img.shields.io/badge/audio%20capture-5A2582?style=flat) ![native GUI](https://img.shields.io/badge/native%20GUI-5A2582?style=flat)

### privacy-broker-ops

<a href="https://github.com/guillaumeboileaupro/privacy-broker-ops">GitHub</a>


**Data and flows:** Request records, statuses and correspondence drafts.

[Source code](https://github.com/guillaumeboileaupro/privacy-broker-ops) · [Releases and downloads](https://github.com/guillaumeboileaupro/privacy-broker-ops/releases)


![Python](https://img.shields.io/badge/Python-007D9B?style=flat) ![FastAPI](https://img.shields.io/badge/FastAPI-5A2582?style=flat) ![SQLite](https://img.shields.io/badge/SQLite-347A55?style=flat) ![Pydantic](https://img.shields.io/badge/Pydantic-766F08?style=flat)

Track privacy requests locally and prepare drafts for human review.

A local CLI and dashboard organise privacy requests, statuses and draft correspondence. Pydantic validates records, SQLite stores them and Jinja2 renders drafts without automatic sending.

**Architecture:** Typer CLI / FastAPI dashboard / Pydantic models / SQLite / Jinja2


**Data:** Privacy requests and correspondence drafts.

**Release:** No published GitHub release.


**Skills:**

![API design](https://img.shields.io/badge/API%20design-5A2582?style=flat) ![workflow automation](https://img.shields.io/badge/workflow%20automation-5A2582?style=flat) ![data modelling](https://img.shields.io/badge/data%20modelling-5A2582?style=flat) ![privacy](https://img.shields.io/badge/privacy-5A2582?style=flat)


---

**Languages and technologies:** Python 3.12, Typer, SQLite, Pydantic, Jinja2, Rich, FastAPI.

**Data and model:** Request records, organisations, deadlines, status, draft correspondence.

**Design choices:** Local CLI and web interfaces use validated records and templates to prepare privacy requests and track their lifecycle; sending remains manual.

![Data validation](https://img.shields.io/badge/Data%20validation-5A2582?style=flat) ![workflow modelling](https://img.shields.io/badge/workflow%20modelling-5A2582?style=flat) ![CLI design](https://img.shields.io/badge/CLI%20design-5A2582?style=flat) ![templating](https://img.shields.io/badge/templating-5A2582?style=flat) ![persistence](https://img.shields.io/badge/persistence-5A2582?style=flat) ![privacy engineering](https://img.shields.io/badge/privacy%20engineering-5A2582?style=flat)

## Game laboratory

A shared technical approach to three different game mechanics.

### Mastermind

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Mastermind/main/static/mastermind.svg" alt="Mastermind logo" width="96" align="right">


**Data and flows:** Secret combinations, guesses and feedback.

[Source code](https://github.com/guillaumeboileaupro/Mastermind) · [Releases and downloads](https://github.com/guillaumeboileaupro/Mastermind/releases)


![Python](https://img.shields.io/badge/Python-007D9B?style=flat) ![FastAPI](https://img.shields.io/badge/FastAPI-5A2582?style=flat) ![JavaScript](https://img.shields.io/badge/JavaScript-347A55?style=flat) ![SQLite](https://img.shields.io/badge/SQLite-766F08?style=flat)

Implement code-breaking game rules and persistent game state.

**Architecture:** HTML/CSS/JS / FastAPI / SQLite / pywebview


**Data:** Secret combinations and feedback.

**Release:** No published GitHub release.


**Skills:**

![Game logic](https://img.shields.io/badge/Game%20logic-5A2582?style=flat) ![full-stack development](https://img.shields.io/badge/full--stack%20development-5A2582?style=flat) ![persistence](https://img.shields.io/badge/persistence-5A2582?style=flat) ![desktop packaging](https://img.shields.io/badge/desktop%20packaging-5A2582?style=flat)

**Languages and technologies:** Python, FastAPI, SQLite, HTML, CSS, JavaScript, pywebview.

**Data and model:** Secret combinations, guesses, feedback, game state.

**Design choices:** Game rules are separated from presentation; feedback distinguishes exact matches from misplaced colours. Local API and desktop webview provide interaction.

![Algorithm design](https://img.shields.io/badge/Algorithm%20design-5A2582?style=flat) ![state management](https://img.shields.io/badge/state%20management-5A2582?style=flat) ![API design](https://img.shields.io/badge/API%20design-5A2582?style=flat) ![game logic](https://img.shields.io/badge/game%20logic-5A2582?style=flat) ![persistence](https://img.shields.io/badge/persistence-5A2582?style=flat) ![UI](https://img.shields.io/badge/UI-5A2582?style=flat)

### Connect-Four

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Connect-Four/main/static/puissance-4.svg" alt="Connect-Four logo" width="96" align="right">


**Data and flows:** Board state, moves and winning alignments.

[Source code](https://github.com/guillaumeboileaupro/Connect-Four) · [Releases and downloads](https://github.com/guillaumeboileaupro/Connect-Four/releases)


![Python](https://img.shields.io/badge/Python-007D9B?style=flat) ![FastAPI](https://img.shields.io/badge/FastAPI-5A2582?style=flat) ![JavaScript](https://img.shields.io/badge/JavaScript-347A55?style=flat) ![SQLite](https://img.shields.io/badge/SQLite-766F08?style=flat)

Implement two-player alignment rules and shared web/desktop gameplay.

**Architecture:** HTML/CSS/JS / FastAPI / SQLite / pywebview


**Data:** Board state and moves.

**Release:** No published GitHub release.


**Skills:**

![Game logic](https://img.shields.io/badge/Game%20logic-5A2582?style=flat) ![full-stack development](https://img.shields.io/badge/full--stack%20development-5A2582?style=flat) ![persistence](https://img.shields.io/badge/persistence-5A2582?style=flat) ![desktop packaging](https://img.shields.io/badge/desktop%20packaging-5A2582?style=flat)

**Languages and technologies:** Python, FastAPI, SQLite, HTML, CSS, JavaScript, pywebview.

**Data and model:** Board cells, players, moves, winning state.

**Design choices:** Board transitions and alignment detection form the game domain, exposed through a local API and browser-style desktop interface.

![Matrix algorithms](https://img.shields.io/badge/Matrix%20algorithms-5A2582?style=flat) ![state transitions](https://img.shields.io/badge/state%20transitions-5A2582?style=flat) ![rule validation](https://img.shields.io/badge/rule%20validation-5A2582?style=flat) ![API design](https://img.shields.io/badge/API%20design-5A2582?style=flat) ![UI](https://img.shields.io/badge/UI-5A2582?style=flat) ![testing](https://img.shields.io/badge/testing-5A2582?style=flat)

### Minesweeper

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Minesweeper/main/static/demineur.svg" alt="Minesweeper logo" width="96" align="right">


**Data and flows:** Mine placement, revealed cells, flags and game state.

[Source code](https://github.com/guillaumeboileaupro/Minesweeper) · [Releases and downloads](https://github.com/guillaumeboileaupro/Minesweeper/releases)


![Python](https://img.shields.io/badge/Python-007D9B?style=flat) ![FastAPI](https://img.shields.io/badge/FastAPI-5A2582?style=flat) ![JavaScript](https://img.shields.io/badge/JavaScript-347A55?style=flat) ![SQLite](https://img.shields.io/badge/SQLite-766F08?style=flat)

Implement grid exploration, mine placement and persistent statistics.

**Architecture:** HTML/CSS/JS / FastAPI / SQLite / pywebview


**Data:** Mine locations and revealed cells.

**Release:** No published GitHub release.


**Skills:**

![Game logic](https://img.shields.io/badge/Game%20logic-5A2582?style=flat) ![full-stack development](https://img.shields.io/badge/full--stack%20development-5A2582?style=flat) ![persistence](https://img.shields.io/badge/persistence-5A2582?style=flat) ![desktop packaging](https://img.shields.io/badge/desktop%20packaging-5A2582?style=flat)

**Languages and technologies:** Python, FastAPI, SQLite, HTML, CSS, JavaScript, pywebview.

**Data and model:** Grid, mine locations, neighbour counts, revealed cells, flags.

**Design choices:** Grid logic computes neighbouring mines and reveal transitions separately from the interactive presentation.

![Grid algorithms](https://img.shields.io/badge/Grid%20algorithms-5A2582?style=flat) ![neighbour traversal](https://img.shields.io/badge/neighbour%20traversal-5A2582?style=flat) ![state management](https://img.shields.io/badge/state%20management-5A2582?style=flat) ![API design](https://img.shields.io/badge/API%20design-5A2582?style=flat) ![UI](https://img.shields.io/badge/UI-5A2582?style=flat) ![testing](https://img.shields.io/badge/testing-5A2582?style=flat)

## Personal cloud and distributed architecture

### GG-Project

![Private](https://img.shields.io/badge/Status-Private-766F08?style=flat) ![Angular](https://img.shields.io/badge/Angular-007D9B?style=flat) ![NestJS](https://img.shields.io/badge/NestJS-007D9B?style=flat) ![Docker](https://img.shields.io/badge/Docker-007D9B?style=flat)

A self-hosted personal cloud integrating file management, photos, albums, sharing, calendar and mail. The aim is to retain control over storage and deployment rather than rely on a centralised platform. File management includes configurable volume redundancy and SHA-256 integrity verification. Optional AI photo analysis is supported through a separate service interface.

| Repository | Responsibility | Skills |
|---|---|---|
| GG-Project | Stack orchestration, integration and tests | System architecture, Make automation |
| GG-API | NestJS API, MongoDB, JWT, ACL, files and OAuth | Backend engineering, application security |
| GG-Front | Angular PWA, navigation, sharing and administration | TypeScript, UX, API integration |
| GG-Shared | Shared TypeScript DTOs and contracts | Type design, service contracts |
| GG-Infra | Docker Compose, Traefik, Redis, HTTPS and observability | DevOps, networking, deployment |

**Data:** files, metadata, albums, accounts, groups and permissions.

**Publication plan:** audit secrets and history, remove blocking private dependencies, prepare a reproducible demo. All five repositories remain private.

**Languages and technologies:** TypeScript, Angular, NestJS, MongoDB, Redis, Docker Compose, Traefik.

**Data and model:** Files, metadata, users, groups, ACL, albums, shares, integrity hashes.

**Design choices:** Separate API, frontend, shared contracts and infrastructure repositories define deployment and ownership boundaries. JWT, ACL and SHA-256 integrity checks address access and storage consistency. Publication requires secret and dependency audits.

![Full-stack architecture](https://img.shields.io/badge/Full-stack%20architecture-5A2582?style=flat) ![REST](https://img.shields.io/badge/REST-5A2582?style=flat) ![PWA](https://img.shields.io/badge/PWA-5A2582?style=flat) ![access control](https://img.shields.io/badge/access%20control-5A2582?style=flat) ![data modelling](https://img.shields.io/badge/data%20modelling-5A2582?style=flat) ![reverse proxy](https://img.shields.io/badge/reverse%20proxy-5A2582?style=flat) ![TLS](https://img.shields.io/badge/TLS-5A2582?style=flat) ![container orchestration](https://img.shields.io/badge/container%20orchestration-5A2582?style=flat) ![storage integrity](https://img.shields.io/badge/storage%20integrity-5A2582?style=flat)

## Productivity and data management

### ContactFlow

![Private](https://img.shields.io/badge/Status-Private-766F08?style=flat) ![Angular](https://img.shields.io/badge/Angular-007D9B?style=flat) ![FastAPI](https://img.shields.io/badge/FastAPI-007D9B?style=flat) ![SQLite](https://img.shields.io/badge/SQLite-007D9B?style=flat)

A local single-user application for contact management and communication preparation. XLSX and CSV import separates preview from confirmation, validates expected columns and rejects ambiguous imports. SQLite runs in memory with AES-256-GCM encrypted snapshots and a separate key. Sending through Proton webmail remains manual.

**Architecture:** Angular / FastAPI / import validation / SQLite / encryption / Docker Compose.

**Data:** contact records, administrative fields and consent information.

**Skills:** ![Data validation](https://img.shields.io/badge/Data%20validation-5A2582?style=flat) ![Encryption](https://img.shields.io/badge/Encryption-5A2582?style=flat) ![CI](https://img.shields.io/badge/CI%2FCD-5A2582?style=flat)

**Publication plan:** functional acceptance, synthetic-data validation and distribution qualification. Private project.

**Languages and technologies:** Angular, TypeScript, FastAPI, Python, SQLite, Docker.

**Data and model:** Contact records, consent, XLSX/CSV imports, encrypted snapshots.

**Design choices:** Preview and validation precede import confirmation; local persistence uses encrypted snapshots. Manual sending avoids uncontrolled communication automation.

![ETL](https://img.shields.io/badge/ETL-5A2582?style=flat) ![schema validation](https://img.shields.io/badge/schema%20validation-5A2582?style=flat) ![consent management](https://img.shields.io/badge/consent%20management-5A2582?style=flat) ![encryption](https://img.shields.io/badge/encryption-5A2582?style=flat) ![local persistence](https://img.shields.io/badge/local%20persistence-5A2582?style=flat) ![API design](https://img.shields.io/badge/API%20design-5A2582?style=flat) ![frontend](https://img.shields.io/badge/frontend-5A2582?style=flat) ![integration testing](https://img.shields.io/badge/integration%20testing-5A2582?style=flat)

## Projects in preparation

These projects are undergoing qualification or reorganisation. Their source code is not yet publicly available.

| Project | Purpose | Work before publication |
|---|---|---|
| Gravitational Waves | Research libraries: SGWB inference, cosmology, astrophysical populations, LISA and Einstein Telescope instrumentation | Scientific audit, refactoring, tests and reproducibility |
| CATpyLISA | Astrophysical catalogue processing for LISA | Independent qualification and documentation |
