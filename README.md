<img src="https://raw.githubusercontent.com/guillaumeboileaupro/guillaumeboileaupro/main/assets/profile-banner.svg" width="100%" alt="BOILEAU Guillaume - Data Scientist, R&amp;D Engineer, Signal Processing Expert">

**English** | [Français](PORTFOLIO.fr.md)

I build tools to understand complex data, automate engineering work and turn numerical methods into usable software.



## Build better software

From project creation to evidence-based qualification: three complementary tools for the software lifecycle.

### Forge-my-Project

Starting a repository from scratch often means repeatedly making the same decisions about tooling, quality gates and development conventions. Forge turns those decisions into an explicit project specification through a local questionnaire. Its purpose is to produce a maintainable foundation rather than a collection of unrelated boilerplate files.

The generation workflow separates configuration capture, validation, template rendering and filesystem application. This separation makes it possible to inspect proposed changes before writing them, detect conflicts and recover from failed operations. The project also addresses the operational side of AI-assisted development through reusable agent instructions, pinned skills and generated security checks.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Forge-my-Project/main/assets/logo.svg" alt="Forge-my-Project logo" width="96" align="right">


**Data and flows:** Project constraints, templates, generated configuration and rollback snapshots.

[Source code](https://github.com/guillaumeboileaupro/Forge-my-Project) · [Releases and downloads](https://github.com/guillaumeboileaupro/Forge-my-Project/releases)


<img alt="Python" src="https://img.shields.io/badge/Python-3178C6?style=flat" /> <img alt="DevSecOps" src="https://img.shields.io/badge/DevSecOps-536878?style=flat" /> <img alt="CI/CD" src="https://img.shields.io/badge/CI%2FCD-347A55?style=flat" /> <img alt="Git" src="https://img.shields.io/badge/Git-3178C6?style=flat" /> <img alt="Security" src="https://img.shields.io/badge/Security-B74B24?style=flat" />

Generate secure, reproducible project foundations from a configurable questionnaire.

The questionnaire captures project constraints before generating the repository structure, configuration, agent instructions and quality checks. Controlled writes, backups and rollback protect existing files. It runs locally without an embedded AI model.

**Architecture:** Python server / questionnaire UI / validation / templates / controlled filesystem writes


**Data:** Project constraints, generated configuration, rollback snapshots.

**Release:** [v2.0.0](https://github.com/guillaumeboileaupro/Forge-my-Project/releases/tag/v2.0.0) - VS Code (.vsix)


**Skills:**

<img alt="Software architecture" src="https://img.shields.io/badge/Software%20architecture-536878?style=flat" /> <img alt="secure scaffolding" src="https://img.shields.io/badge/secure%20scaffolding-536878?style=flat" /> <img alt="rollback" src="https://img.shields.io/badge/rollback-536878?style=flat" /> <img alt="CI configuration" src="https://img.shields.io/badge/CI%20configuration-536878?style=flat" />

**Languages and technologies:** Python 3.11+, POSIX shell, HTML/CSS/JS, GitHub Actions.

**Data model and datasets:** JSON specifications, profiles, templates, file plans, conflict decisions, rollback snapshots.

**Architecture choices:** Validation and rendering are separated from filesystem writes; explicit approval, diff inspection and transactional rollback protect existing files. External skills are pinned by commit and hash. Nine profiles are exercised in CI.

**Technical skills:**

<img alt="Python" src="https://img.shields.io/badge/Python-3178C6?style=flat" /> <img alt="JSON validation" src="https://img.shields.io/badge/JSON%20validation-347A55?style=flat" /> <img alt="template engines" src="https://img.shields.io/badge/template%20engines-536878?style=flat" /> <img alt="secure filesystem" src="https://img.shields.io/badge/secure%20filesystem-536878?style=flat" /> <img alt="Git hooks" src="https://img.shields.io/badge/Git%20hooks-3178C6?style=flat" /> <img alt="CI/CD" src="https://img.shields.io/badge/CI%2FCD-347A55?style=flat" /> <img alt="dependency auditing" src="https://img.shields.io/badge/dependency%20auditing-347A55?style=flat" /> <img alt="agent tooling" src="https://img.shields.io/badge/agent%20tooling-536878?style=flat" /> <img alt="integration testing" src="https://img.shields.io/badge/integration%20testing-347A55?style=flat" />

### Qualif-my-Project

Qualif addresses a different stage of the software lifecycle: establishing whether an existing repository meets explicit quality and security objectives. Rather than equating a successful build with qualification, it organises assessments around risks, observable findings and reproducible evidence tied to a source revision.

The Rust workspace separates orchestration, execution boundaries and persistence. Language-specific adapters execute checks in isolated environments, while versioned contracts make their results comparable. Campaign records and signed evidence packages support traceability across repeated assessments. Optional AI analysis is advisory, not a substitute for deterministic checks or human acceptance.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Qualif-my-Project/main/assets/logo.svg" alt="Qualif-my-Project logo" width="96" align="right">


**Data and flows:** Versioned JSON findings, risk assessments and evidence persisted in SQLite.

[Source code](https://github.com/guillaumeboileaupro/Qualif-my-Project) · [Releases and downloads](https://github.com/guillaumeboileaupro/Qualif-my-Project/releases)


<img alt="Rust" src="https://img.shields.io/badge/Rust-3178C6?style=flat" /> <img alt="Docker" src="https://img.shields.io/badge/Docker-3178C6?style=flat" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3178C6?style=flat" /> <img alt="Software testing" src="https://img.shields.io/badge/Software%20testing-347A55?style=flat" /> <img alt="AI agents" src="https://img.shields.io/badge/AI%20agents-536878?style=flat" />

Assess software quality and risks using reproducible checks and evidence; under development.

A Rust workspace coordinates deterministic checks and optional AI assistance. Docker isolates execution, versioned contracts structure results and SQLite stores evidence. The objective is to assess risks rather than merely count lint warnings.

**Architecture:** Rust workspace / versioned contracts / host gateway / Docker adapters / SQLite


**Data:** Versioned JSON findings and SQLite evidence.

**Release:** No published GitHub release.


**Skills:**

<img alt="Risk-based qualification" src="https://img.shields.io/badge/Risk--based%20qualification-347A55?style=flat" /> <img alt="isolation" src="https://img.shields.io/badge/isolation-B74B24?style=flat" /> <img alt="contract design" src="https://img.shields.io/badge/contract%20design-536878?style=flat" /> <img alt="DevSecOps" src="https://img.shields.io/badge/DevSecOps-536878?style=flat" />

**Languages and technologies:** Rust, Cargo, SQLite, JSON Schema, Docker, Unix sockets, Ollama.

**Data model and datasets:** Campaigns, commit SHA, approved plan hashes, evidence, checkpoints, verdicts, candidate patches, signed manifests.

**Architecture choices:** Host gateway isolates Git and Docker from the API; digest-pinned containers run adapters on disposable copies. Deterministic verdicts precede advisory AI. HTML/PDF/JSON/JUnit/SARIF reports and signed ZIP evidence use SHA-256 and Ed25519.

**Technical skills:**

<img alt="Rust" src="https://img.shields.io/badge/Rust-3178C6?style=flat" /> <img alt="typed contracts" src="https://img.shields.io/badge/typed%20contracts-536878?style=flat" /> <img alt="sandboxing" src="https://img.shields.io/badge/sandboxing-B74B24?style=flat" /> <img alt="risk-based testing" src="https://img.shields.io/badge/risk--based%20testing-347A55?style=flat" /> <img alt="static analysis" src="https://img.shields.io/badge/static%20analysis-536878?style=flat" /> <img alt="dependency auditing" src="https://img.shields.io/badge/dependency%20auditing-347A55?style=flat" /> <img alt="cryptography" src="https://img.shields.io/badge/cryptography-B74B24?style=flat" /> <img alt="local LLM" src="https://img.shields.io/badge/local%20LLM-536878?style=flat" /> <img alt="regression testing" src="https://img.shields.io/badge/regression%20testing-5A2582?style=flat" /> <img alt="evidence provenance" src="https://img.shields.io/badge/evidence%20provenance-536878?style=flat" />

### my-skills

This repository treats agent instructions as reusable engineering assets. Instead of duplicating lengthy prompts across projects, skills encapsulate a task-specific workflow together with supporting scripts and metadata. The approach is intended to make agent behaviour easier to reproduce and maintain across different repositories.

The distinction between descriptive instructions and executable helpers is important: instructions communicate context and judgment, while scripts can perform repeatable operations. Installation support makes the collection usable with different coding-agent environments.


<a href="https://github.com/guillaumeboileaupro/my-skills">GitHub</a>

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/my-skills/main/assets/branding/my-skills-logo.svg" alt="my-skills logo" width="96" align="right">


**Data and flows:** SKILL.md instructions, metadata and executable scripts.

[Source code](https://github.com/guillaumeboileaupro/my-skills) · [Releases and downloads](https://github.com/guillaumeboileaupro/my-skills/releases)


<img alt="Codex" src="https://img.shields.io/badge/Codex-536878?style=flat" /> <img alt="Claude" src="https://img.shields.io/badge/Claude-536878?style=flat" /> <img alt="Automation" src="https://img.shields.io/badge/Automation-536878?style=flat" />

Share reusable instructions and executable workflows for coding agents.

This repository provides reusable skill definitions and executable helpers for Codex and Claude. It complements Forge's project setup and Qualif's assessment workflows without being a separate application.

**Architecture:** Skill directories / executable helpers / installation scripts


**Data:** Skill metadata and executable scripts.

**Release:** No published GitHub release.


**Skills:**

<img alt="Agent workflow design" src="https://img.shields.io/badge/Agent%20workflow%20design-536878?style=flat" /> <img alt="reusable tooling" src="https://img.shields.io/badge/reusable%20tooling-536878?style=flat" /> <img alt="automation" src="https://img.shields.io/badge/automation-536878?style=flat" />


---

**Languages and technologies:** Markdown, shell, Git.

**Data and model:** SKILL.md, metadata, scripts, installation targets.

**Design choices:** Reusable skill directories separate instructions from executable helpers; installation targets Codex and Claude.

<img alt="Agent tooling" src="https://img.shields.io/badge/Agent%20tooling-536878?style=flat" /> <img alt="workflow automation" src="https://img.shields.io/badge/workflow%20automation-536878?style=flat" /> <img alt="documentation" src="https://img.shields.io/badge/documentation-536878?style=flat" /> <img alt="reusable interfaces" src="https://img.shields.io/badge/reusable%20interfaces-536878?style=flat" /> <img alt="shell scripting" src="https://img.shields.io/badge/shell%20scripting-536878?style=flat" />

## Explore data and the Universe

Scientific modelling and inference from complex observations.

### Spectral-separation-and-Omega_0

<a href="https://github.com/guillaumeboileaupro/Spectral-separation-and-Omega_0">GitHub</a>


**Data and flows:** Spectral models and stochastic-background parameters.

[Source code](https://github.com/guillaumeboileaupro/Spectral-separation-and-Omega_0) · [Releases and downloads](https://github.com/guillaumeboileaupro/Spectral-separation-and-Omega_0/releases)


<img alt="Bayesian inference" src="https://img.shields.io/badge/Bayesian%20inference-5A2582?style=flat" /> <img alt="MCMC" src="https://img.shields.io/badge/MCMC-5A2582?style=flat" /> <img alt="Spectral analysis" src="https://img.shields.io/badge/Spectral%20analysis-007D9B?style=flat" /> <img alt="LISA" src="https://img.shields.io/badge/LISA-008080?style=flat" />

Estimate stochastic gravitational-wave backgrounds and separate overlapping spectral contributions.

**Architecture:** Scientific source repository; component layout not yet verified


**Data:** Spectral models and stochastic-background parameters.

**Release:** No published GitHub release.


**Skills:**

<img alt="Bayesian inference" src="https://img.shields.io/badge/Bayesian%20inference-5A2582?style=flat" /> <img alt="MCMC" src="https://img.shields.io/badge/MCMC-5A2582?style=flat" /> <img alt="Fisher information" src="https://img.shields.io/badge/Fisher%20information-5A2582?style=flat" /> <img alt="Covariance matrices" src="https://img.shields.io/badge/Covariance%20matrices-5A2582?style=flat" /> <img alt="Uncertainty estimation" src="https://img.shields.io/badge/Uncertainty%20estimation-5A2582?style=flat" /> <img alt="Power spectral density" src="https://img.shields.io/badge/Power%20spectral%20density-007D9B?style=flat" /> <img alt="Spectral separation" src="https://img.shields.io/badge/Spectral%20separation-007D9B?style=flat" /> <img alt="Time series" src="https://img.shields.io/badge/Time%20series-007D9B?style=flat" /> <img alt="Stochastic gravitational waves" src="https://img.shields.io/badge/Stochastic%20gravitational%20waves-008080?style=flat" /> <img alt="LISA" src="https://img.shields.io/badge/LISA-008080?style=flat" /> <img alt="TDI AET" src="https://img.shields.io/badge/TDI%20AET-536878?style=flat" /> <img alt="TDI XYZ" src="https://img.shields.io/badge/TDI%20XYZ-536878?style=flat" /> <img alt="Corner plots" src="https://img.shields.io/badge/Corner%20plots-8C477E?style=flat" /> <img alt="Multidimensional distributions" src="https://img.shields.io/badge/Multidimensional%20distributions-536878?style=flat" /> <img alt="LaTeX" src="https://img.shields.io/badge/LaTeX-536878?style=flat" /> <img alt="BibTeX" src="https://img.shields.io/badge/BibTeX-536878?style=flat" />

**Scientific objective:** Separate independent stochastic processes with overlapping power-law spectra and estimate the cosmological amplitude Omega_0 in simulated LISA observations. The research compares local uncertainty forecasts with posterior sampling.

**Mathematical methods:** Whittle frequency-domain likelihood, maximum likelihood, expected Hessian, Fisher information, inverse covariance, Cramér-Rao bound, generalized hypergeometric functions, logarithmic frequency integration and trapezoidal quadrature. Adaptive MCMC and Metropolis-Hastings estimate multidimensional posteriors.

**Data and validation:** Simulated LISA Data Challenge observations, XYZ and AET time series, power spectra, amplitude and spectral-index parameters. The manuscript compares discrete sums with numerical integration across 10^-5 to 1 Hz and reports convergence studies, corner plots and uncertainty estimates.

**Implementation evidence:** The manuscript documents Python 3.6.6; this public repository contains LaTeX and result figures rather than executable Python sources. It is a research archive, not a standalone application.

### Cosmological_model

<a href="https://github.com/guillaumeboileaupro/Cosmological_model">GitHub</a>


**Data and flows:** Cosmological model parameters and numerical predictions.

[Source code](https://github.com/guillaumeboileaupro/Cosmological_model) · [Releases and downloads](https://github.com/guillaumeboileaupro/Cosmological_model/releases)


<img alt="Cosmology" src="https://img.shields.io/badge/Cosmology-008080?style=flat" /> <img alt="Numerical modelling" src="https://img.shields.io/badge/Numerical%20modelling-A15C00?style=flat" /> <img alt="Gravitational waves" src="https://img.shields.io/badge/Gravitational%20waves-008080?style=flat" />

Model cosmological gravitational-wave sources and investigate parameter sensitivity.

**Architecture:** Scientific source repository; component layout not yet verified


**Data:** Cosmological parameters and numerical predictions.

**Release:** No published GitHub release.


**Skills:**

<img alt="Cosmological modelling" src="https://img.shields.io/badge/Cosmological%20modelling-008080?style=flat" />

**Scientific objective:** Study distinguishability of cosmological and astrophysical stochastic backgrounds under alternative spectral shapes.

**Data and experiments:** Archived figures cover broken and double-broken power laws, double-peaked signals, cosmic strings and white-dwarf contributions. Fisher studies vary reference frequency from 0.0001 to 0.1 Hz and compare cases with astrophysical contributions. MCMC outputs include chains, distributions, fitted spectra and corner plots.

**Evidence and limits:** The public tree contains result figures, not a verified executable implementation. Programming language, dependencies and numerical convergence cannot be established from the archive alone.

## Push computational limits

Adaptive partitioning, parallel execution and experimental performance evaluation.

### RALPS

<a href="https://github.com/guillaumeboileaupro/RALPS">GitHub</a>

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/RALPS/d22e76a47f492e188509e7af68b2062ef68cc872/assets/branding/rapls-logo.svg" alt="RALPS logo" width="96" align="right">



[Source code](https://github.com/guillaumeboileaupro/RALPS) · [Releases and downloads](https://github.com/guillaumeboileaupro/RALPS/releases)


<img alt="Rust" src="https://img.shields.io/badge/Rust-3178C6?style=flat" /> <img alt="Parallel algorithms" src="https://img.shields.io/badge/Parallel%20algorithms-A15C00?style=flat" /> <img alt="HPC" src="https://img.shields.io/badge/HPC-536878?style=flat" /> <img alt="Benchmarking" src="https://img.shields.io/badge/Benchmarking-536878?style=flat" />

Investigate adaptive parallel sorting using linear and logarithmic partitions; performance advantage not established.

The method profiles the input distribution, combines linear and geometric boundaries, counts elements per partition and uses prefix sums to redistribute them. Overloaded partitions are recursively subdivided. CPU and GPU performance must be established through comparative benchmarks.




**Release:** No published GitHub release.

**Languages and technologies:** Rust, Cargo, CPU parallelism, Python analytical experiments; CUDA planned.

**Data model and datasets:** Synthetic numeric arrays, uniform and skewed distributions, linear/geometric histograms, partition counts, worker offsets and timings.

**Architecture and design choices:** Bounds reduction feeds a union of linear and geometric grids. Exact counts support partition scoring, prefix sums and disjoint scatter. Recursive refinement and independent leaf sorting avoid a comparative merge. Sequential and parallel recursion exist; GPU device code is not implemented. Initial measurements report about 5x scaling with 12 workers on 6 cores, but only parity with single-thread Rust standard sorting.

**Applied skills:**

<img alt="Algorithm design" src="https://img.shields.io/badge/Algorithm%20design-A15C00?style=flat" /> <img alt="numerical distributions" src="https://img.shields.io/badge/numerical%20distributions-A15C00?style=flat" /> <img alt="parallel histograms" src="https://img.shields.io/badge/parallel%20histograms-A15C00?style=flat" /> <img alt="prefix sums" src="https://img.shields.io/badge/prefix%20sums-536878?style=flat" /> <img alt="memory traffic" src="https://img.shields.io/badge/memory%20traffic-536878?style=flat" /> <img alt="load balancing" src="https://img.shields.io/badge/load%20balancing-536878?style=flat" /> <img alt="recursion" src="https://img.shields.io/badge/recursion-A15C00?style=flat" /> <img alt="correctness invariants" src="https://img.shields.io/badge/correctness%20invariants-536878?style=flat" /> <img alt="experimental benchmarking" src="https://img.shields.io/badge/experimental%20benchmarking-536878?style=flat" />


---

**Algorithm and architecture:** The Rust workspace separates scalar core, CPU execution and benchmark generation. Core modules handle linear/geometric union grids, histograms, cost scoring, partition selection, prefix offsets, scatter, recursion, buffer ownership and fallback. CPU modules implement worker pools, scheduling, count/reduce and scatter.

**Data and correctness:** Synthetic inputs include uniform, normal, skewed, mixture and ordered distributions. Tests cover NaN and signed zero, permutation preservation, key ordering, disjoint scatter, memory bounds, progress guards and recursion. Benchmark manifests include SHA-256 integrity.

**Performance engineering:** The design targets adaptive load balancing and reduced comparison work, with explicit worker offsets and memory accounting. CPU scaling measurements are separated from correctness tests; GPU implementation is not established.

## Make AI useful

Local inference with practical, privacy-conscious workflows.

### InterviewScribe

InterviewScribe addresses the transformation of recorded speech into material suitable for analysis and editing. It combines local automatic speech recognition with speaker identification through diarisation, timestamps and structured transcript segments. Keeping inference local reduces dependence on external transcription services and avoids sending recordings to a remote API.

The application preserves the original transcription separately from user edits, allowing corrections without losing the initial machine-generated result. Export formats support both document-based research workflows and subtitle workflows. Model packaging, integrity checks and platform-specific builds are central engineering concerns because speech models are substantially larger than conventional application assets.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/InterviewScribe/main/assets/interviewscribe-logo.svg" alt="InterviewScribe logo" width="96" align="right">


**Data and flows:** Audio, raw transcripts, edited transcripts, speaker labels and export files.

[Source code](https://github.com/guillaumeboileaupro/InterviewScribe) · [Releases and downloads](https://github.com/guillaumeboileaupro/InterviewScribe/releases)


<img alt="Whisper" src="https://img.shields.io/badge/Whisper-007D9B?style=flat" /> <img alt="Speech processing" src="https://img.shields.io/badge/Speech%20processing-007D9B?style=flat" /> <img alt="Local AI" src="https://img.shields.io/badge/Local%20AI-536878?style=flat" />

Transcribe interviews locally, distinguish speakers, edit and export transcripts.

Audio is processed locally with Whisper. The raw transcript is preserved separately from corrections, and the desktop workflow supports speaker separation and multiple export formats. Packages exist for Linux, Windows and Android, with incomplete device validation.

**Architecture:** Audio input / local Whisper inference / speaker separation / editing / export


**Data:** Audio, raw and edited transcripts, speaker labels.

**Release:** [v0.3.0](https://github.com/guillaumeboileaupro/InterviewScribe/releases/tag/v0.3.0) - Linux (.deb), Windows (.exe), Android ARM64 (.apk), SHA-256


**Skills:**

<img alt="Speech processing" src="https://img.shields.io/badge/Speech%20processing-007D9B?style=flat" /> <img alt="local inference" src="https://img.shields.io/badge/local%20inference-536878?style=flat" /> <img alt="privacy" src="https://img.shields.io/badge/privacy-B74B24?style=flat" /> <img alt="cross-platform distribution" src="https://img.shields.io/badge/cross--platform%20distribution-536878?style=flat" />

[Releases](https://github.com/guillaumeboileaupro/InterviewScribe/releases)


---

**Languages and technologies:** Rust, Tauri 2, Node.js, pnpm, Whisper, WeSpeaker CAM++.

**Data model and datasets:** Audio/video, timestamped segments, speaker embeddings, immutable raw transcript, reversible edits, subtitles and document exports.

**Architecture choices:** Offline inference with Whisper Tiny through Large v3 Turbo Q5_0; desktop speaker diarisation uses WeSpeaker. Model size and SHA-256 are checked before builds. Native packages target Linux, Windows and Android; manual Windows and Android device validation remain outstanding.

**Technical skills:**

<img alt="Speech recognition" src="https://img.shields.io/badge/Speech%20recognition-007D9B?style=flat" /> <img alt="signal processing" src="https://img.shields.io/badge/signal%20processing-007D9B?style=flat" /> <img alt="diarisation" src="https://img.shields.io/badge/diarisation-007D9B?style=flat" /> <img alt="embeddings" src="https://img.shields.io/badge/embeddings-007D9B?style=flat" /> <img alt="model packaging" src="https://img.shields.io/badge/model%20packaging-536878?style=flat" /> <img alt="privacy" src="https://img.shields.io/badge/privacy-B74B24?style=flat" /> <img alt="cross-platform builds" src="https://img.shields.io/badge/cross--platform%20builds-8C477E?style=flat" /> <img alt="integrity verification" src="https://img.shields.io/badge/integrity%20verification-B74B24?style=flat" /> <img alt="document export" src="https://img.shields.io/badge/document%20export-536878?style=flat" />

## Everyday engineering

Three distinct applications: railway mobility, numerical recipe calculation and connected-device control.

### OnTime

OnTime focuses on the practical gap between a train timetable and the moment a traveller must leave. The application combines departure information with walking time and configurable margins, turning timetable data into an actionable departure estimate.

The Android implementation combines native Kotlin logic with Compose presentation and a widget. Separating journey calculations from display concerns allows the timing logic to remain distinct from notification and interface behaviour. Access to the timetable provider requires credentials, and the usefulness of the application depends on the freshness of the underlying service data.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/OnTime/main/assets/branding/ontime-logo.svg" alt="OnTime logo" width="96" align="right">


**Data and flows:** Train schedules, departure times, walking durations and user margins.

[Source code](https://github.com/guillaumeboileaupro/OnTime) · [Releases and downloads](https://github.com/guillaumeboileaupro/OnTime/releases)


<img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-3178C6?style=flat" /> <img alt="Android" src="https://img.shields.io/badge/Android-536878?style=flat" /> <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-536878?style=flat" /> <img alt="REST API" src="https://img.shields.io/badge/REST%20API-536878?style=flat" />

Provide railway departure information, reminders and widgets on Android.

The Kotlin domain handles departure timing, walking time and margins. The Android Compose interface presents train information and widgets; live data requires an API key.

**Architecture:** Kotlin domain / Android Compose app / train data / widgets


**Data:** Train schedules, walking durations and margins.

**Release:** No published GitHub release.


**Skills:**

<img alt="Mobile architecture" src="https://img.shields.io/badge/Mobile%20architecture-536878?style=flat" /> <img alt="temporal logic" src="https://img.shields.io/badge/temporal%20logic-536878?style=flat" /> <img alt="API integration" src="https://img.shields.io/badge/API%20integration-536878?style=flat" />

**Languages and technologies:** Kotlin, Android, Jetpack Compose.

**Data and model:** Train schedules, stations, walking duration, departure margins, reminders.

**Design choices:** Android core separates journey calculations from Compose presentation; SNCF data supplies departures and the widget exposes timing information. API credentials are required.

<img alt="Mobile development" src="https://img.shields.io/badge/Mobile%20development-536878?style=flat" /> <img alt="API integration" src="https://img.shields.io/badge/API%20integration-536878?style=flat" /> <img alt="time calculations" src="https://img.shields.io/badge/time%20calculations-536878?style=flat" /> <img alt="reactive UI" src="https://img.shields.io/badge/reactive%20UI-3178C6?style=flat" /> <img alt="notifications" src="https://img.shields.io/badge/notifications-536878?style=flat" /> <img alt="widgets" src="https://img.shields.io/badge/widgets-8C477E?style=flat" />

### saponerie

The application translates soap formulation into a structured numerical problem. Ingredient masses, saponification values, alkali purity, superfat and water calculation methods determine the recipe outputs. The challenge is to keep the numerical rules explicit and separate from interface behaviour.

A dedicated Rust domain engine performs the calculations, while the React interface handles interaction and SQLite stores recipes. Decimal arithmetic is a deliberate choice for quantities that must remain interpretable in decimal units. Versioned ingredient data and provenance matter because a numerical result is only as trustworthy as its input values. Custom ingredient values require particular care and are not independently validated.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/saponerie/main/assets/logo/logo.svg" alt="saponerie logo" width="96" align="right">


**Data and flows:** Recipe ingredients, quantities, saponification parameters and saved recipes.

[Source code](https://github.com/guillaumeboileaupro/saponerie) · [Releases and downloads](https://github.com/guillaumeboileaupro/saponerie/releases)


<img alt="Rust" src="https://img.shields.io/badge/Rust-3178C6?style=flat" /> <img alt="Tauri" src="https://img.shields.io/badge/Tauri-3178C6?style=flat" /> <img alt="React" src="https://img.shields.io/badge/React-3178C6?style=flat" /> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3178C6?style=flat" />

Calculate soap recipes with a dedicated decimal arithmetic engine.

The React interface delegates numerical calculations to a Rust engine through Tauri. Decimal arithmetic avoids unnecessary floating-point rounding in recipe calculations; SQLite stores recipes. Safety-related calculation rules still require qualification.

**Architecture:** React UI / Tauri boundary / Rust decimal engine / SQLite


**Data:** Ingredients, quantities and saved recipes.

**Release:** [v0.1.2](https://github.com/guillaumeboileaupro/saponerie/releases/tag/v0.1.2) - Linux (.deb), Windows (.exe); Android v0.1.1


**Skills:**

<img alt="Numerical modelling" src="https://img.shields.io/badge/Numerical%20modelling-A15C00?style=flat" /> <img alt="domain separation" src="https://img.shields.io/badge/domain%20separation-536878?style=flat" /> <img alt="persistence" src="https://img.shields.io/badge/persistence-536878?style=flat" /> <img alt="packaging" src="https://img.shields.io/badge/packaging-536878?style=flat" />

[Releases](https://github.com/guillaumeboileaupro/saponerie/releases)

**Languages and technologies:** Rust, rust_decimal, Tauri 2, React, TypeScript, SQLite, Playwright.

**Data model and datasets:** Versioned SAP ingredient dataset, masses, purity, superfat, water calculation method, recipes and JSON exports.

**Architecture choices:** Pure Rust domain engine independent of UI and persistence; decimal arithmetic avoids binary floating-point artefacts. Tauri IPC connects React to native commands and SQLite. SAP provenance and safety review remain qualification requirements.

**Technical skills:**

<img alt="Domain modelling" src="https://img.shields.io/badge/Domain%20modelling-536878?style=flat" /> <img alt="decimal arithmetic" src="https://img.shields.io/badge/decimal%20arithmetic-A15C00?style=flat" /> <img alt="numerical validation" src="https://img.shields.io/badge/numerical%20validation-347A55?style=flat" /> <img alt="IPC" src="https://img.shields.io/badge/IPC-536878?style=flat" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3178C6?style=flat" /> <img alt="data provenance" src="https://img.shields.io/badge/data%20provenance-536878?style=flat" /> <img alt="accessibility" src="https://img.shields.io/badge/accessibility-8C477E?style=flat" /> <img alt="E2E testing" src="https://img.shields.io/badge/E2E%20testing-347A55?style=flat" /> <img alt="native packaging" src="https://img.shields.io/badge/native%20packaging-536878?style=flat" />

### control-TV

This project explores a unified local interface for television devices that expose different network protocols. Discovery, connection state and device capabilities must be handled independently of the visible remote-control interface because not every device supports the same operations.

The desktop architecture combines a Tauri interface with a persistent Python protocol bridge. JSONL messages provide an explicit boundary between native application commands and network operations. This design reuses existing protocol libraries without embedding their implementation in the frontend. Actual hardware compatibility remains only partially validated.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/control-TV/main/assets/logo.svg" alt="control-TV logo" width="96" align="right">


**Data and flows:** Device discovery, control commands and JSON-lines messages.

[Source code](https://github.com/guillaumeboileaupro/control-TV) · [Releases and downloads](https://github.com/guillaumeboileaupro/control-TV/releases)


<img alt="Python" src="https://img.shields.io/badge/Python-3178C6?style=flat" /> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat" /> <img alt="Tauri" src="https://img.shields.io/badge/Tauri-3178C6?style=flat" /> <img alt="IPC" src="https://img.shields.io/badge/IPC-536878?style=flat" /> <img alt="Cast" src="https://img.shields.io/badge/Cast-536878?style=flat" />

Control compatible televisions and Cast devices locally; hardware validation remains partial.

The TypeScript interface communicates through Tauri and a JSON-lines bridge with a persistent Python control process. Cast and Android TV transports are separated from the UI; hardware support is only partially validated.

**Architecture:** TypeScript UI / Tauri / JSON bridge / Python control service / Cast transport


**Data:** Device discovery and JSON-lines commands.

**Release:** No published GitHub release.


**Skills:**

<img alt="IPC" src="https://img.shields.io/badge/IPC-536878?style=flat" /> <img alt="protocol integration" src="https://img.shields.io/badge/protocol%20integration-536878?style=flat" /> <img alt="hardware validation" src="https://img.shields.io/badge/hardware%20validation-347A55?style=flat" /> <img alt="diagnostics" src="https://img.shields.io/badge/diagnostics-536878?style=flat" />


---

**Languages and technologies:** Python, PyChromecast, Rust, Tauri 2, TypeScript, JSONL.

**Data and model:** Device discovery, device capabilities, commands, responses, connection state.

**Design choices:** A persistent Python bridge handles device protocols while Rust forwards JSONL requests from the desktop UI. Cast and Android TV control share domain concepts; hardware validation remains partial.

<img alt="Network discovery" src="https://img.shields.io/badge/Network%20discovery-536878?style=flat" /> <img alt="protocol integration" src="https://img.shields.io/badge/protocol%20integration-536878?style=flat" /> <img alt="IPC" src="https://img.shields.io/badge/IPC-536878?style=flat" /> <img alt="asynchronous I/O" src="https://img.shields.io/badge/asynchronous%20I%2FO-536878?style=flat" /> <img alt="device abstraction" src="https://img.shields.io/badge/device%20abstraction-536878?style=flat" /> <img alt="desktop UI" src="https://img.shields.io/badge/desktop%20UI-8C477E?style=flat" />

## Privacy and security

Experiments and tools for personal privacy.

### Password-generator

The project explores password generation from an audio-derived entropy source. Microphone samples are collected and processed through SHA-256, with counter-based expansion used to produce candidate values. Rejection sampling addresses the bias introduced by naive modulo conversion when mapping values to a character alphabet.

The native C++ application combines audio capture through ALSA, cryptographic primitives through OpenSSL and a GTK interface. It demonstrates the distinction between entropy acquisition, deterministic processing and character selection. These mechanisms do not by themselves establish cryptographic security; independent entropy and implementation audits would be needed.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Password-generator/main/mdp-logo.png" alt="Password-generator logo" width="96" align="right">


**Data and flows:** Microphone samples, hash output and character selection.

[Source code](https://github.com/guillaumeboileaupro/Password-generator) · [Releases and downloads](https://github.com/guillaumeboileaupro/Password-generator/releases)


<img alt="C++" src="https://img.shields.io/badge/C%2B%2B-3178C6?style=flat" /> <img alt="GTK" src="https://img.shields.io/badge/GTK-536878?style=flat" /> <img alt="ALSA" src="https://img.shields.io/badge/ALSA-536878?style=flat" /> <img alt="SHA-256" src="https://img.shields.io/badge/SHA--256-536878?style=flat" />

Explore password generation from audio-derived entropy; not independently security audited.

The experimental pipeline captures microphone noise using ALSA, processes it with SHA-256 and uses rejection sampling to select characters. The GTK interface exposes generation; this is not proof of cryptographic entropy quality.

**Architecture:** GTK UI / ALSA capture / SHA-256 / rejection sampling


**Data:** Audio samples and hash output.

**Release:** No published GitHub release.


**Skills:**

<img alt="C++" src="https://img.shields.io/badge/C%2B%2B-3178C6?style=flat" /> <img alt="audio acquisition" src="https://img.shields.io/badge/audio%20acquisition-007D9B?style=flat" /> <img alt="sampling algorithms; experimental security design" src="https://img.shields.io/badge/sampling%20algorithms%3B%20experimental%20security%20design-5A2582?style=flat" />

**Languages and technologies:** C++, GTK3, OpenSSL, ALSA.

**Data and model:** Microphone samples, entropy digest, counter, generated character sequences.

**Design choices:** Audio samples are hashed with SHA-256; counter expansion and rejection sampling generate characters without modulo bias. This is not an independently audited cryptographic product.

<img alt="C++" src="https://img.shields.io/badge/C%2B%2B-3178C6?style=flat" /> <img alt="entropy processing" src="https://img.shields.io/badge/entropy%20processing-B74B24?style=flat" /> <img alt="hashing" src="https://img.shields.io/badge/hashing-B74B24?style=flat" /> <img alt="rejection sampling" src="https://img.shields.io/badge/rejection%20sampling-5A2582?style=flat" /> <img alt="audio capture" src="https://img.shields.io/badge/audio%20capture-007D9B?style=flat" /> <img alt="native GUI" src="https://img.shields.io/badge/native%20GUI-8C477E?style=flat" />

### privacy-broker-ops

The project models privacy requests as a trackable administrative workflow rather than isolated correspondence. Organisations, request records, deadlines and status information form the basis of a local register. Templates help prepare consistent correspondence without automatically sending it.

The Python implementation combines typed validation, SQLite persistence, command-line interaction and a web interface. Separating record management from message generation allows the user to review correspondence before taking action. The application is designed around local control of potentially sensitive information.


<a href="https://github.com/guillaumeboileaupro/privacy-broker-ops">GitHub</a>


**Data and flows:** Request records, statuses and correspondence drafts.

[Source code](https://github.com/guillaumeboileaupro/privacy-broker-ops) · [Releases and downloads](https://github.com/guillaumeboileaupro/privacy-broker-ops/releases)


<img alt="Python" src="https://img.shields.io/badge/Python-3178C6?style=flat" /> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-3178C6?style=flat" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3178C6?style=flat" /> <img alt="Pydantic" src="https://img.shields.io/badge/Pydantic-536878?style=flat" />

Track privacy requests locally and prepare drafts for human review.

A local CLI and dashboard organise privacy requests, statuses and draft correspondence. Pydantic validates records, SQLite stores them and Jinja2 renders drafts without automatic sending.

**Architecture:** Typer CLI / FastAPI dashboard / Pydantic models / SQLite / Jinja2


**Data:** Privacy requests and correspondence drafts.

**Release:** No published GitHub release.


**Skills:**

<img alt="API design" src="https://img.shields.io/badge/API%20design-536878?style=flat" /> <img alt="workflow automation" src="https://img.shields.io/badge/workflow%20automation-536878?style=flat" /> <img alt="data modelling" src="https://img.shields.io/badge/data%20modelling-536878?style=flat" /> <img alt="privacy" src="https://img.shields.io/badge/privacy-B74B24?style=flat" />


---

**Languages and technologies:** Python 3.12, Typer, SQLite, Pydantic, Jinja2, Rich, FastAPI.

**Data and model:** Request records, organisations, deadlines, status, draft correspondence.

**Design choices:** Local CLI and web interfaces use validated records and templates to prepare privacy requests and track their lifecycle; sending remains manual.

<img alt="Data validation" src="https://img.shields.io/badge/Data%20validation-347A55?style=flat" /> <img alt="workflow modelling" src="https://img.shields.io/badge/workflow%20modelling-536878?style=flat" /> <img alt="CLI design" src="https://img.shields.io/badge/CLI%20design-536878?style=flat" /> <img alt="templating" src="https://img.shields.io/badge/templating-536878?style=flat" /> <img alt="persistence" src="https://img.shields.io/badge/persistence-536878?style=flat" /> <img alt="privacy engineering" src="https://img.shields.io/badge/privacy%20engineering-B74B24?style=flat" />

## Game laboratory

A shared technical approach to three different game mechanics.

### Mastermind

Mastermind is a compact exercise in modelling a constraint-based game. Each guess must be compared with a hidden combination while accounting for both exact positions and matching colours in different positions, including repeated values. This makes feedback computation a distinct domain problem rather than a display concern.

The local web application separates game state, rule evaluation and interaction. Its Python API, SQLite persistence and browser-based interface illustrate the construction of a small application around a well-defined algorithmic domain.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Mastermind/main/static/mastermind.svg" alt="Mastermind logo" width="96" align="right">


**Data and flows:** Secret combinations, guesses and feedback.

[Source code](https://github.com/guillaumeboileaupro/Mastermind) · [Releases and downloads](https://github.com/guillaumeboileaupro/Mastermind/releases)


<img alt="Python" src="https://img.shields.io/badge/Python-3178C6?style=flat" /> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-3178C6?style=flat" /> <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-3178C6?style=flat" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3178C6?style=flat" />

Implement code-breaking game rules and persistent game state.

**Architecture:** HTML/CSS/JS / FastAPI / SQLite / pywebview


**Data:** Secret combinations and feedback.

**Release:** No published GitHub release.


**Skills:**

<img alt="Game logic" src="https://img.shields.io/badge/Game%20logic-536878?style=flat" /> <img alt="full-stack development" src="https://img.shields.io/badge/full--stack%20development-536878?style=flat" /> <img alt="persistence" src="https://img.shields.io/badge/persistence-536878?style=flat" /> <img alt="desktop packaging" src="https://img.shields.io/badge/desktop%20packaging-536878?style=flat" />

**Languages and technologies:** Python, FastAPI, SQLite, HTML, CSS, JavaScript, pywebview.

**Data and model:** Secret combinations, guesses, feedback, game state.

**Design choices:** Game rules are separated from presentation; feedback distinguishes exact matches from misplaced colours. Local API and desktop webview provide interaction.

<img alt="Algorithm design" src="https://img.shields.io/badge/Algorithm%20design-A15C00?style=flat" /> <img alt="state management" src="https://img.shields.io/badge/state%20management-536878?style=flat" /> <img alt="API design" src="https://img.shields.io/badge/API%20design-536878?style=flat" /> <img alt="game logic" src="https://img.shields.io/badge/game%20logic-536878?style=flat" /> <img alt="persistence" src="https://img.shields.io/badge/persistence-536878?style=flat" /> <img alt="UI" src="https://img.shields.io/badge/UI-8C477E?style=flat" />

### Connect-Four

Connect-Four models a two-player game as successive transitions on a discrete board. A move must respect column capacity and gravity, and the resulting position must be checked for horizontal, vertical and diagonal alignments. These rules define the core computational problem.

The local Python application exposes game interaction through an API and a browser-style interface. Board representation and move validation provide a practical example of matrix-based algorithms and state management.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Connect-Four/main/static/puissance-4.svg" alt="Connect-Four logo" width="96" align="right">


**Data and flows:** Board state, moves and winning alignments.

[Source code](https://github.com/guillaumeboileaupro/Connect-Four) · [Releases and downloads](https://github.com/guillaumeboileaupro/Connect-Four/releases)


<img alt="Python" src="https://img.shields.io/badge/Python-3178C6?style=flat" /> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-3178C6?style=flat" /> <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-3178C6?style=flat" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3178C6?style=flat" />

Implement two-player alignment rules and shared web/desktop gameplay.

**Architecture:** HTML/CSS/JS / FastAPI / SQLite / pywebview


**Data:** Board state and moves.

**Release:** No published GitHub release.


**Skills:**

<img alt="Game logic" src="https://img.shields.io/badge/Game%20logic-536878?style=flat" /> <img alt="full-stack development" src="https://img.shields.io/badge/full--stack%20development-536878?style=flat" /> <img alt="persistence" src="https://img.shields.io/badge/persistence-536878?style=flat" /> <img alt="desktop packaging" src="https://img.shields.io/badge/desktop%20packaging-536878?style=flat" />

**Languages and technologies:** Python, FastAPI, SQLite, HTML, CSS, JavaScript, pywebview.

**Data and model:** Board cells, players, moves, winning state.

**Design choices:** Board transitions and alignment detection form the game domain, exposed through a local API and browser-style desktop interface.

<img alt="Matrix algorithms" src="https://img.shields.io/badge/Matrix%20algorithms-A15C00?style=flat" /> <img alt="state transitions" src="https://img.shields.io/badge/state%20transitions-536878?style=flat" /> <img alt="rule validation" src="https://img.shields.io/badge/rule%20validation-347A55?style=flat" /> <img alt="API design" src="https://img.shields.io/badge/API%20design-536878?style=flat" /> <img alt="UI" src="https://img.shields.io/badge/UI-8C477E?style=flat" /> <img alt="testing" src="https://img.shields.io/badge/testing-347A55?style=flat" />

### Minesweeper

Minesweeper is a grid-based application in which local neighbourhood information determines the visible state of the board. The domain involves representing hidden mines, counting adjacent hazards and managing the transitions associated with revealing or flagging cells.

The Python application separates these rules from browser interaction and local persistence. It provides a small but concrete example of discrete spatial modelling, neighbourhood traversal and stateful application design.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Minesweeper/main/static/demineur.svg" alt="Minesweeper logo" width="96" align="right">


**Data and flows:** Mine placement, revealed cells, flags and game state.

[Source code](https://github.com/guillaumeboileaupro/Minesweeper) · [Releases and downloads](https://github.com/guillaumeboileaupro/Minesweeper/releases)


<img alt="Python" src="https://img.shields.io/badge/Python-3178C6?style=flat" /> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-3178C6?style=flat" /> <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-3178C6?style=flat" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3178C6?style=flat" />

Implement grid exploration, mine placement and persistent statistics.

**Architecture:** HTML/CSS/JS / FastAPI / SQLite / pywebview


**Data:** Mine locations and revealed cells.

**Release:** No published GitHub release.


**Skills:**

<img alt="Game logic" src="https://img.shields.io/badge/Game%20logic-536878?style=flat" /> <img alt="full-stack development" src="https://img.shields.io/badge/full--stack%20development-536878?style=flat" /> <img alt="persistence" src="https://img.shields.io/badge/persistence-536878?style=flat" /> <img alt="desktop packaging" src="https://img.shields.io/badge/desktop%20packaging-536878?style=flat" />

**Languages and technologies:** Python, FastAPI, SQLite, HTML, CSS, JavaScript, pywebview.

**Data and model:** Grid, mine locations, neighbour counts, revealed cells, flags.

**Design choices:** Grid logic computes neighbouring mines and reveal transitions separately from the interactive presentation.

<img alt="Grid algorithms" src="https://img.shields.io/badge/Grid%20algorithms-A15C00?style=flat" /> <img alt="neighbour traversal" src="https://img.shields.io/badge/neighbour%20traversal-536878?style=flat" /> <img alt="state management" src="https://img.shields.io/badge/state%20management-536878?style=flat" /> <img alt="API design" src="https://img.shields.io/badge/API%20design-536878?style=flat" /> <img alt="UI" src="https://img.shields.io/badge/UI-8C477E?style=flat" /> <img alt="testing" src="https://img.shields.io/badge/testing-347A55?style=flat" />

## Personal cloud and distributed architecture

### GG-Project

GG-Project explores the architecture of a self-hosted personal cloud through separate repositories for frontend, backend, shared contracts and deployment infrastructure. The application combines file management, user access, albums and other personal services behind a common interface. Its architectural challenge is coordinating these capabilities without tightly coupling their implementation.

The NestJS API owns server-side access rules and persistence, while Angular provides the user-facing application. Shared TypeScript contracts reduce interface drift. MongoDB, Redis, Docker Compose and Traefik support the service architecture, with authentication, permissions and storage integrity as cross-cutting concerns. The project remains private and requires qualification before public distribution.


<img src="assets/GG-Project-logo.svg" width="96" align="right" alt="GG-Project logo" />

<img alt="Private" src="https://img.shields.io/badge/Private-536878?style=flat" /> <img alt="Angular" src="https://img.shields.io/badge/Angular-3178C6?style=flat" /> <img alt="NestJS" src="https://img.shields.io/badge/NestJS-536878?style=flat" /> <img alt="Docker" src="https://img.shields.io/badge/Docker-3178C6?style=flat" />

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

<img alt="Full-stack architecture" src="https://img.shields.io/badge/Full--stack%20architecture-536878?style=flat" /> <img alt="REST" src="https://img.shields.io/badge/REST-536878?style=flat" /> <img alt="PWA" src="https://img.shields.io/badge/PWA-536878?style=flat" /> <img alt="access control" src="https://img.shields.io/badge/access%20control-536878?style=flat" /> <img alt="data modelling" src="https://img.shields.io/badge/data%20modelling-536878?style=flat" /> <img alt="reverse proxy" src="https://img.shields.io/badge/reverse%20proxy-536878?style=flat" /> <img alt="TLS" src="https://img.shields.io/badge/TLS-B74B24?style=flat" /> <img alt="container orchestration" src="https://img.shields.io/badge/container%20orchestration-536878?style=flat" /> <img alt="storage integrity" src="https://img.shields.io/badge/storage%20integrity-B74B24?style=flat" />

## Productivity and data management

### ContactFlow

ContactFlow is designed to replace repeated manual manipulation of contact spreadsheets with a controlled local workflow. Importing XLSX or CSV files involves inspecting columns, validating records and explicitly confirming the operation. Consent information is treated as part of the contact model rather than an informal note.

The Angular interface communicates with a FastAPI backend, while SQLite and encrypted snapshots support local data management. Separating import preview from persistence reduces the risk of accidental or ambiguous imports. The application keeps correspondence preparation distinct from actual sending, preserving user control over communication.


<img src="assets/ContactFlow-logo.svg" width="96" align="right" alt="ContactFlow logo" />

<img alt="Private" src="https://img.shields.io/badge/Private-536878?style=flat" /> <img alt="Angular" src="https://img.shields.io/badge/Angular-3178C6?style=flat" /> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-3178C6?style=flat" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3178C6?style=flat" />

A local single-user application for contact management and communication preparation. XLSX and CSV import separates preview from confirmation, validates expected columns and rejects ambiguous imports. SQLite runs in memory with AES-256-GCM encrypted snapshots and a separate key. Sending through Proton webmail remains manual.

**Architecture:** Angular / FastAPI / import validation / SQLite / encryption / Docker Compose.

**Data:** contact records, administrative fields and consent information.

**Skills:** <img alt="Data validation" src="https://img.shields.io/badge/Data%20validation-347A55?style=flat" /> <img alt="Encryption" src="https://img.shields.io/badge/Encryption-B74B24?style=flat" /> <img alt="CI" src="https://img.shields.io/badge/CI-536878?style=flat" />

**Publication plan:** functional acceptance, synthetic-data validation and distribution qualification. Private project.

**Languages and technologies:** Angular, TypeScript, FastAPI, Python, SQLite, Docker.

**Data and model:** Contact records, consent, XLSX/CSV imports, encrypted snapshots.

**Design choices:** Preview and validation precede import confirmation; local persistence uses encrypted snapshots. Manual sending avoids uncontrolled communication automation.

<img alt="ETL" src="https://img.shields.io/badge/ETL-536878?style=flat" /> <img alt="schema validation" src="https://img.shields.io/badge/schema%20validation-347A55?style=flat" /> <img alt="consent management" src="https://img.shields.io/badge/consent%20management-536878?style=flat" /> <img alt="encryption" src="https://img.shields.io/badge/encryption-B74B24?style=flat" /> <img alt="local persistence" src="https://img.shields.io/badge/local%20persistence-536878?style=flat" /> <img alt="API design" src="https://img.shields.io/badge/API%20design-536878?style=flat" /> <img alt="frontend" src="https://img.shields.io/badge/frontend-8C477E?style=flat" /> <img alt="integration testing" src="https://img.shields.io/badge/integration%20testing-347A55?style=flat" />

## Projects in preparation

These projects are undergoing qualification or reorganisation. Their source code is not yet publicly available.

| Project | Purpose | Work before publication |
|---|---|---|
| Gravitational Waves | Research libraries: SGWB inference, cosmology, astrophysical populations, LISA and Einstein Telescope instrumentation | Scientific audit, refactoring, tests and reproducibility |
| CATpyLISA | Astrophysical catalogue processing for LISA | Independent qualification and documentation |
