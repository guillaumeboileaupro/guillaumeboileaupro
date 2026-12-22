<img src="https://raw.githubusercontent.com/guillaumeboileaupro/guillaumeboileaupro/main/assets/profile-banner.svg" width="100%" alt="BOILEAU Guillaume - Data Scientist, R&amp;D Engineer, Signal Processing Expert">

[English](README.md) | **Français**

Je développe des outils pour comprendre des données complexes, automatiser le travail d'ingénierie et transformer des méthodes numériques en logiciels utilisables.



## Construire de meilleurs logiciels

De la création à la qualification par les preuves : trois outils complémentaires pour le cycle de vie logiciel.

### Forge-my-Project

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Forge-my-Project/main/assets/logo.svg" alt="Forge-my-Project logo" width="96" align="right">


**Données et flux:** Contraintes projet, templates, configurations générées et sauvegardes de restauration.

[Code source](https://github.com/guillaumeboileaupro/Forge-my-Project) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/Forge-my-Project/releases)


![Python](https://img.shields.io/badge/Python-007D9B?style=flat) ![DevSecOps](https://img.shields.io/badge/DevSecOps-5A2582?style=flat) ![CI/CD](https://img.shields.io/badge/CI%2FCD-347A55?style=flat) ![Git](https://img.shields.io/badge/Git-766F08?style=flat) ![Security](https://img.shields.io/badge/Security-007D9B?style=flat)

Générer des socles de projets sécurisés et reproductibles à partir d'un questionnaire configurable.

Le questionnaire recueille les contraintes avant de générer la structure du dépôt, les configurations, les instructions agents et les contrôles qualité. Les écritures contrôlées, sauvegardes et restaurations protègent les fichiers existants. L'outil fonctionne localement sans modèle IA embarqué.

**Architecture:** Serveur Python / questionnaire / validation / templates / écriture contrôlée


**Données:** Contraintes projet, configurations générées et sauvegardes.

**Release:** [v2.0.0](https://github.com/guillaumeboileaupro/Forge-my-Project/releases/tag/v2.0.0) - VS Code (.vsix)


**Compétences:**

![Architecture logicielle](https://img.shields.io/badge/Architecture%20logicielle-5A2582?style=flat) ![génération sécurisée](https://img.shields.io/badge/g%C3%A9n%C3%A9ration%20s%C3%A9curis%C3%A9e-5A2582?style=flat) ![restauration](https://img.shields.io/badge/restauration-5A2582?style=flat) ![CI](https://img.shields.io/badge/CI-5A2582?style=flat)

**Langages et technologies:** Python 3.11+, POSIX shell, HTML/CSS/JS, GitHub Actions.

**Modèle de données et datasets:** Spécifications JSON, profils, templates, plans de fichiers, conflits et sauvegardes.

**Choix d'architecture:** La validation et le rendu sont séparés des écritures disque. Approbation, diff et restauration transactionnelle protègent les fichiers. Les skills externes sont épinglés par commit et empreinte. Neuf profils sont testés en CI.

**Compétences techniques:**

![Python](https://img.shields.io/badge/Python-5A2582?style=flat) ![JSON validation](https://img.shields.io/badge/JSON%20validation-5A2582?style=flat) ![template engines](https://img.shields.io/badge/template%20engines-5A2582?style=flat) ![secure filesystem](https://img.shields.io/badge/secure%20filesystem-5A2582?style=flat) ![Git hooks](https://img.shields.io/badge/Git%20hooks-5A2582?style=flat) ![CI/CD](https://img.shields.io/badge/CI%2FCD-5A2582?style=flat) ![dependency auditing](https://img.shields.io/badge/dependency%20auditing-5A2582?style=flat) ![agent tooling](https://img.shields.io/badge/agent%20tooling-5A2582?style=flat) ![integration testing](https://img.shields.io/badge/integration%20testing-5A2582?style=flat)

### Qualif-my-Project

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Qualif-my-Project/main/assets/logo.svg" alt="Qualif-my-Project logo" width="96" align="right">


**Données et flux:** Résultats JSON versionnés, évaluations de risques et preuves conservées dans SQLite.

[Code source](https://github.com/guillaumeboileaupro/Qualif-my-Project) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/Qualif-my-Project/releases)


![Rust](https://img.shields.io/badge/Rust-007D9B?style=flat) ![Docker](https://img.shields.io/badge/Docker-5A2582?style=flat) ![SQLite](https://img.shields.io/badge/SQLite-347A55?style=flat) ![Software testing](https://img.shields.io/badge/Software%20testing-766F08?style=flat) ![AI agents](https://img.shields.io/badge/AI%20agents-007D9B?style=flat)

Évaluer la qualité et les risques logiciels par des contrôles reproductibles et des preuves ; en développement.

Un workspace Rust orchestre les contrôles déterministes et l'assistance IA facultative. Docker isole les exécutions, les contrats versionnés structurent les résultats et SQLite conserve les preuves. L'objectif est d'évaluer les risques, pas seulement de compter les alertes de lint.

**Architecture:** Workspace Rust / contrats / passerelle hôte / adaptateurs Docker / SQLite


**Données:** Résultats JSON versionnés et preuves SQLite.

**Release:** Aucune release GitHub publiée.


**Compétences:**

![Qualification par les risques](https://img.shields.io/badge/Qualification%20par%20les%20risques-5A2582?style=flat) ![isolation](https://img.shields.io/badge/isolation-5A2582?style=flat) ![contrats](https://img.shields.io/badge/contrats-5A2582?style=flat) ![DevSecOps](https://img.shields.io/badge/DevSecOps-5A2582?style=flat)

**Langages et technologies:** Rust, Cargo, SQLite, JSON Schema, Docker, Unix sockets, Ollama.

**Modèle de données et datasets:** Campagnes, SHA Git, plans approuvés, preuves, checkpoints, verdicts, patches et manifestes signés.

**Choix d'architecture:** La passerelle hôte isole Git et Docker de l'API. Les conteneurs épinglés exécutent les adaptateurs sur des copies jetables. Verdicts déterministes avant avis IA. Rapports HTML/PDF/JSON/JUnit/SARIF et archives signées SHA-256/Ed25519.

**Compétences techniques:**

![Rust](https://img.shields.io/badge/Rust-5A2582?style=flat) ![typed contracts](https://img.shields.io/badge/typed%20contracts-5A2582?style=flat) ![sandboxing](https://img.shields.io/badge/sandboxing-5A2582?style=flat) ![risk-based testing](https://img.shields.io/badge/risk--based%20testing-5A2582?style=flat) ![static analysis](https://img.shields.io/badge/static%20analysis-5A2582?style=flat) ![dependency auditing](https://img.shields.io/badge/dependency%20auditing-5A2582?style=flat) ![cryptography](https://img.shields.io/badge/cryptography-5A2582?style=flat) ![local LLM](https://img.shields.io/badge/local%20LLM-5A2582?style=flat) ![regression testing](https://img.shields.io/badge/regression%20testing-5A2582?style=flat) ![evidence provenance](https://img.shields.io/badge/evidence%20provenance-5A2582?style=flat)

### my-skills

<a href="https://github.com/guillaumeboileaupro/my-skills">GitHub</a>

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/my-skills/main/assets/branding/my-skills-logo.svg" alt="my-skills logo" width="96" align="right">


**Données et flux:** Instructions SKILL.md, métadonnées et scripts exécutables.

[Code source](https://github.com/guillaumeboileaupro/my-skills) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/my-skills/releases)


![Codex](https://img.shields.io/badge/Codex-007D9B?style=flat) ![Claude](https://img.shields.io/badge/Claude-5A2582?style=flat) ![Automation](https://img.shields.io/badge/Automation-347A55?style=flat)

Mutualiser les instructions et workflows exécutables des agents de développement.

Ce dépôt fournit des définitions de skills et des scripts réutilisables pour Codex et Claude. Il complète la préparation des projets par Forge et les workflows de qualification de Qualif, sans constituer une application autonome.

**Architecture:** Dossiers de skills / scripts exécutables / installation


**Données:** Métadonnées des skills et scripts exécutables.

**Release:** Aucune release GitHub publiée.


**Compétences:**

![Conception de workflows agents](https://img.shields.io/badge/Conception%20de%20workflows%20agents-5A2582?style=flat) ![mutualisation](https://img.shields.io/badge/mutualisation-5A2582?style=flat) ![automatisation](https://img.shields.io/badge/automatisation-5A2582?style=flat)


---

**Langages et technologies:** Markdown, shell, Git.

**Données et modèle:** SKILL.md, metadata, scripts, installation targets.

**Choix techniques:** Répertoires de skills séparant instructions et scripts exécutables ; installation pour Codex et Claude.

![Agent tooling](https://img.shields.io/badge/Agent%20tooling-5A2582?style=flat) ![workflow automation](https://img.shields.io/badge/workflow%20automation-5A2582?style=flat) ![documentation](https://img.shields.io/badge/documentation-5A2582?style=flat) ![reusable interfaces](https://img.shields.io/badge/reusable%20interfaces-5A2582?style=flat) ![shell scripting](https://img.shields.io/badge/shell%20scripting-5A2582?style=flat)

## Explorer les données et l'Univers


### Spectral-separation-and-Omega_0

<a href="https://github.com/guillaumeboileaupro/Spectral-separation-and-Omega_0">GitHub</a>


**Données et flux:** Modèles spectraux et paramètres du fond stochastique.

[Code source](https://github.com/guillaumeboileaupro/Spectral-separation-and-Omega_0) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/Spectral-separation-and-Omega_0/releases)


![Bayesian inference](https://img.shields.io/badge/Bayesian%20inference-007D9B?style=flat) ![MCMC](https://img.shields.io/badge/MCMC-5A2582?style=flat) ![Spectral analysis](https://img.shields.io/badge/Spectral%20analysis-347A55?style=flat) ![LISA](https://img.shields.io/badge/LISA-766F08?style=flat)

Estimer les fonds stochastiques d'ondes gravitationnelles et séparer les contributions spectrales superposées.

**Architecture:** Sources scientifiques ; architecture interne à vérifier


**Données:** Modèles spectraux et paramètres du fond stochastique.

**Release:** Aucune release GitHub publiée.


**Compétences:**

![Séparation spectrale et fonds stochastiques](https://img.shields.io/badge/S%C3%A9paration%20spectrale%20et%20fonds%20stochastiques-5A2582?style=flat)



### Cosmological_model

<a href="https://github.com/guillaumeboileaupro/Cosmological_model">GitHub</a>


**Données et flux:** Paramètres cosmologiques et prédictions numériques.

[Code source](https://github.com/guillaumeboileaupro/Cosmological_model) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/Cosmological_model/releases)


![Cosmology](https://img.shields.io/badge/Cosmology-007D9B?style=flat) ![Numerical modelling](https://img.shields.io/badge/Numerical%20modelling-5A2582?style=flat) ![Gravitational waves](https://img.shields.io/badge/Gravitational%20waves-347A55?style=flat)

Modéliser les sources cosmologiques d'ondes gravitationnelles et étudier la sensibilité aux paramètres.

**Architecture:** Sources scientifiques ; architecture interne à vérifier


**Données:** Paramètres cosmologiques et prédictions numériques.

**Release:** Aucune release GitHub publiée.


**Compétences:**

![Modélisation cosmologique](https://img.shields.io/badge/Mod%C3%A9lisation%20cosmologique-5A2582?style=flat)



## Repousser les limites du calcul

Partitionnement adaptatif, exécution parallèle et évaluation expérimentale des performances.

### RALPS

<a href="https://github.com/guillaumeboileaupro/RALPS">GitHub</a>

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/RALPS/d22e76a47f492e188509e7af68b2062ef68cc872/assets/branding/rapls-logo.svg" alt="RALPS logo" width="96" align="right">



[Code source](https://github.com/guillaumeboileaupro/RALPS) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/RALPS/releases)


![Rust](https://img.shields.io/badge/Rust-007D9B?style=flat) ![Parallel algorithms](https://img.shields.io/badge/Parallel%20algorithms-5A2582?style=flat) ![HPC](https://img.shields.io/badge/HPC-347A55?style=flat) ![Benchmarking](https://img.shields.io/badge/Benchmarking-766F08?style=flat)

Étudier le tri parallèle adaptatif par partitions linéaires et logarithmiques ; gain de performance non démontré.

La méthode profile la distribution des données, combine des bornes linéaires et géométriques, compte les éléments par partition et utilise les sommes préfixes pour les redistribuer. Les partitions surchargées sont subdivisées récursivement. Les performances CPU et GPU doivent être établies par des benchmarks comparatifs.




**Release:** Aucune release GitHub publiée.

**Langages et technologies:** Rust, Cargo, parallélisme CPU, expériences analytiques Python ; CUDA prévu.

**Modèle de données et datasets:** Tableaux numériques synthétiques, distributions uniformes et asymétriques, histogrammes linéaires/géométriques, effectifs, offsets et temps mesurés.

**Architecture et choix techniques:** La réduction des bornes alimente une union de grilles linéaires et géométriques. Les effectifs exacts permettent le scoring, les sommes préfixes et la redistribution disjointe. Le raffinement récursif et le tri indépendant des feuilles évitent une fusion comparative. Les récursions séquentielle et parallèle existent ; le GPU n'est pas implémenté. Les premières mesures indiquent environ 5x avec 12 workers sur 6 coeurs, mais seulement la parité avec le tri Rust standard monothread.

**Compétences mobilisées:**

![Algorithmique](https://img.shields.io/badge/Algorithmique-5A2582?style=flat) ![distributions numériques](https://img.shields.io/badge/distributions%20num%C3%A9riques-5A2582?style=flat) ![histogrammes parallèles](https://img.shields.io/badge/histogrammes%20parall%C3%A8les-5A2582?style=flat) ![sommes préfixes](https://img.shields.io/badge/sommes%20pr%C3%A9fixes-5A2582?style=flat) ![trafic mémoire](https://img.shields.io/badge/trafic%20m%C3%A9moire-5A2582?style=flat) ![équilibrage de charge](https://img.shields.io/badge/%C3%A9quilibrage%20de%20charge-5A2582?style=flat) ![récursion](https://img.shields.io/badge/r%C3%A9cursion-5A2582?style=flat) ![invariants](https://img.shields.io/badge/invariants-5A2582?style=flat) ![benchmarks](https://img.shields.io/badge/benchmarks-5A2582?style=flat)


---

## Rendre l'IA utile

Inférence locale et workflows pratiques respectueux de la confidentialité.

### InterviewScribe

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/InterviewScribe/main/assets/interviewscribe-logo.svg" alt="InterviewScribe logo" width="96" align="right">


**Données et flux:** Audio, transcriptions brutes et corrigées, identifiants des intervenants et fichiers exportés.

[Code source](https://github.com/guillaumeboileaupro/InterviewScribe) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/InterviewScribe/releases)


![Whisper](https://img.shields.io/badge/Whisper-007D9B?style=flat) ![Speech processing](https://img.shields.io/badge/Speech%20processing-5A2582?style=flat) ![Local AI](https://img.shields.io/badge/Local%20AI-347A55?style=flat)

Transcrire des entretiens localement, distinguer les intervenants, corriger et exporter les transcriptions.

L'audio est traité localement avec Whisper. La transcription brute est conservée séparément des corrections, et le workflow desktop prend en charge la séparation des intervenants et plusieurs formats d'export. Des paquets existent pour Linux, Windows et Android, avec une validation matérielle incomplète.

**Architecture:** Audio / inférence Whisper locale / séparation / édition / export


**Données:** Audio, transcriptions brutes et corrigées, intervenants.

**Release:** [v0.3.0](https://github.com/guillaumeboileaupro/InterviewScribe/releases/tag/v0.3.0) - Linux (.deb), Windows (.exe), Android ARM64 (.apk), SHA-256


**Compétences:**

![Traitement vocal](https://img.shields.io/badge/Traitement%20vocal-5A2582?style=flat) ![inférence locale](https://img.shields.io/badge/inf%C3%A9rence%20locale-5A2582?style=flat) ![confidentialité](https://img.shields.io/badge/confidentialit%C3%A9-5A2582?style=flat) ![distribution multiplateforme](https://img.shields.io/badge/distribution%20multiplateforme-5A2582?style=flat)

[Versions distribuées](https://github.com/guillaumeboileaupro/InterviewScribe/releases)


---

**Langages et technologies:** Rust, Tauri 2, Node.js, pnpm, Whisper, WeSpeaker CAM++.

**Modèle de données et datasets:** Audio/vidéo, segments horodatés, embeddings vocaux, transcription brute immuable, corrections réversibles, sous-titres et exports.

**Choix d'architecture:** Inférence hors ligne avec Whisper Tiny à Large v3 Turbo Q5_0 ; diarisation bureau WeSpeaker. Taille et SHA-256 des modèles contrôlés avant compilation. Paquets Linux, Windows et Android ; validation manuelle Windows et sur appareil Android restante.

**Compétences techniques:**

![Speech recognition](https://img.shields.io/badge/Speech%20recognition-5A2582?style=flat) ![signal processing](https://img.shields.io/badge/signal%20processing-5A2582?style=flat) ![diarisation](https://img.shields.io/badge/diarisation-5A2582?style=flat) ![embeddings](https://img.shields.io/badge/embeddings-5A2582?style=flat) ![model packaging](https://img.shields.io/badge/model%20packaging-5A2582?style=flat) ![privacy](https://img.shields.io/badge/privacy-5A2582?style=flat) ![cross-platform builds](https://img.shields.io/badge/cross--platform%20builds-5A2582?style=flat) ![integrity verification](https://img.shields.io/badge/integrity%20verification-5A2582?style=flat) ![document export](https://img.shields.io/badge/document%20export-5A2582?style=flat)

## Ingénierie du quotidien

Trois applications distinctes : mobilité ferroviaire, calcul de recettes et pilotage d'appareils connectés.

### OnTime

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/OnTime/main/assets/branding/ontime-logo.svg" alt="OnTime logo" width="96" align="right">


**Données et flux:** Horaires ferroviaires, heures de départ, durées de marche et marges utilisateur.

[Code source](https://github.com/guillaumeboileaupro/OnTime) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/OnTime/releases)


![Kotlin](https://img.shields.io/badge/Kotlin-007D9B?style=flat) ![Android](https://img.shields.io/badge/Android-5A2582?style=flat) ![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-347A55?style=flat) ![REST API](https://img.shields.io/badge/REST%20API-766F08?style=flat)

Fournir les horaires ferroviaires, rappels et widgets sur Android.

Le domaine Kotlin gère les horaires de départ, le temps de marche et les marges. L'interface Android Compose présente les trains et widgets ; les données en direct nécessitent une clé API.

**Architecture:** Domaine Kotlin / Compose / données ferroviaires / widgets


**Données:** Horaires ferroviaires, durées de marche et marges.

**Release:** Aucune release GitHub publiée.


**Compétences:**

![Architecture mobile](https://img.shields.io/badge/Architecture%20mobile-5A2582?style=flat) ![logique temporelle](https://img.shields.io/badge/logique%20temporelle-5A2582?style=flat) ![intégration API](https://img.shields.io/badge/int%C3%A9gration%20API-5A2582?style=flat)

**Langages et technologies:** Kotlin, Android, Jetpack Compose.

**Données et modèle:** Train schedules, stations, walking duration, departure margins, reminders.

**Choix techniques:** Le coeur Android sépare les calculs de trajet de Compose ; les données SNCF alimentent les départs et le widget affiche les horaires. Une clé API est nécessaire.

![Mobile development](https://img.shields.io/badge/Mobile%20development-5A2582?style=flat) ![API integration](https://img.shields.io/badge/API%20integration-5A2582?style=flat) ![time calculations](https://img.shields.io/badge/time%20calculations-5A2582?style=flat) ![reactive UI](https://img.shields.io/badge/reactive%20UI-5A2582?style=flat) ![notifications](https://img.shields.io/badge/notifications-5A2582?style=flat) ![widgets](https://img.shields.io/badge/widgets-5A2582?style=flat)

### saponerie

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/saponerie/main/assets/logo/logo.svg" alt="saponerie logo" width="96" align="right">


**Données et flux:** Ingrédients, quantités, paramètres de saponification et recettes sauvegardées.

[Code source](https://github.com/guillaumeboileaupro/saponerie) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/saponerie/releases)


![Rust](https://img.shields.io/badge/Rust-007D9B?style=flat) ![Tauri](https://img.shields.io/badge/Tauri-5A2582?style=flat) ![React](https://img.shields.io/badge/React-347A55?style=flat) ![TypeScript](https://img.shields.io/badge/TypeScript-766F08?style=flat) ![SQLite](https://img.shields.io/badge/SQLite-007D9B?style=flat)

Calculer des recettes de savon avec un moteur numérique décimal dédié.

L'interface React délègue les calculs au moteur Rust via Tauri. L'arithmétique décimale limite les arrondis flottants dans les recettes ; SQLite assure leur stockage. Les règles de calcul liées à la sécurité restent à qualifier.

**Architecture:** React / Tauri / moteur décimal Rust / SQLite


**Données:** Ingrédients, quantités et recettes sauvegardées.

**Release:** [v0.1.2](https://github.com/guillaumeboileaupro/saponerie/releases/tag/v0.1.2) - Linux (.deb), Windows (.exe); Android v0.1.1


**Compétences:**

![Modélisation numérique](https://img.shields.io/badge/Mod%C3%A9lisation%20num%C3%A9rique-5A2582?style=flat) ![séparation métier](https://img.shields.io/badge/s%C3%A9paration%20m%C3%A9tier-5A2582?style=flat) ![persistance](https://img.shields.io/badge/persistance-5A2582?style=flat) ![packaging](https://img.shields.io/badge/packaging-5A2582?style=flat)

[Versions distribuées](https://github.com/guillaumeboileaupro/saponerie/releases)

**Langages et technologies:** Rust, rust_decimal, Tauri 2, React, TypeScript, SQLite, Playwright.

**Modèle de données et datasets:** Dataset SAP versionné, masses, pureté, surgras, méthode de calcul de l'eau, recettes et exports JSON.

**Choix d'architecture:** Moteur métier Rust pur indépendant de l'interface et du stockage ; arithmétique décimale. IPC Tauri entre React et les commandes natives SQLite. Provenance SAP et revue de sécurité restent à qualifier.

**Compétences techniques:**

![Domain modelling](https://img.shields.io/badge/Domain%20modelling-5A2582?style=flat) ![decimal arithmetic](https://img.shields.io/badge/decimal%20arithmetic-5A2582?style=flat) ![numerical validation](https://img.shields.io/badge/numerical%20validation-5A2582?style=flat) ![IPC](https://img.shields.io/badge/IPC-5A2582?style=flat) ![SQLite](https://img.shields.io/badge/SQLite-5A2582?style=flat) ![data provenance](https://img.shields.io/badge/data%20provenance-5A2582?style=flat) ![accessibility](https://img.shields.io/badge/accessibility-5A2582?style=flat) ![E2E testing](https://img.shields.io/badge/E2E%20testing-5A2582?style=flat) ![native packaging](https://img.shields.io/badge/native%20packaging-5A2582?style=flat)

### control-TV

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/control-TV/main/assets/logo.svg" alt="control-TV logo" width="96" align="right">


**Données et flux:** Découverte des appareils, commandes de contrôle et messages JSON-lines.

[Code source](https://github.com/guillaumeboileaupro/control-TV) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/control-TV/releases)


![Python](https://img.shields.io/badge/Python-007D9B?style=flat) ![TypeScript](https://img.shields.io/badge/TypeScript-5A2582?style=flat) ![Tauri](https://img.shields.io/badge/Tauri-347A55?style=flat) ![IPC](https://img.shields.io/badge/IPC-766F08?style=flat) ![Cast](https://img.shields.io/badge/Cast-007D9B?style=flat)

Piloter localement les téléviseurs compatibles et appareils Cast ; validation matérielle partielle.

L'interface TypeScript communique via Tauri et un pont JSON-lines avec un processus Python persistant. Les transports Cast et Android TV sont séparés de l'interface ; leur prise en charge matérielle est partiellement validée.

**Architecture:** TypeScript / Tauri / pont JSON / service Python / transport Cast


**Données:** Découverte des appareils et commandes JSON-lines.

**Release:** Aucune release GitHub publiée.


**Compétences:**

![IPC](https://img.shields.io/badge/IPC-5A2582?style=flat) ![intégration de protocoles](https://img.shields.io/badge/int%C3%A9gration%20de%20protocoles-5A2582?style=flat) ![validation matérielle](https://img.shields.io/badge/validation%20mat%C3%A9rielle-5A2582?style=flat) ![diagnostic](https://img.shields.io/badge/diagnostic-5A2582?style=flat)


---

**Langages et technologies:** Python, PyChromecast, Rust, Tauri 2, TypeScript, JSONL.

**Données et modèle:** Device discovery, device capabilities, commands, responses, connection state.

**Choix techniques:** Un bridge Python persistant gère les protocoles ; Rust transmet les requêtes JSONL de l'interface. Cast et Android TV partagent le domaine ; validation matérielle partielle.

![Network discovery](https://img.shields.io/badge/Network%20discovery-5A2582?style=flat) ![protocol integration](https://img.shields.io/badge/protocol%20integration-5A2582?style=flat) ![IPC](https://img.shields.io/badge/IPC-5A2582?style=flat) ![asynchronous I/O](https://img.shields.io/badge/asynchronous%20I%2FO-5A2582?style=flat) ![device abstraction](https://img.shields.io/badge/device%20abstraction-5A2582?style=flat) ![desktop UI](https://img.shields.io/badge/desktop%20UI-5A2582?style=flat)

## Confidentialité et sécurité

Expériences et outils pour la confidentialité personnelle.

### Password-generator

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Password-generator/main/mdp-logo.png" alt="Password-generator logo" width="96" align="right">


**Données et flux:** Échantillons microphone, résultats de hachage et sélection de caractères.

[Code source](https://github.com/guillaumeboileaupro/Password-generator) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/Password-generator/releases)


![C++](https://img.shields.io/badge/C%2B%2B-007D9B?style=flat) ![GTK](https://img.shields.io/badge/GTK-5A2582?style=flat) ![ALSA](https://img.shields.io/badge/ALSA-347A55?style=flat) ![SHA-256](https://img.shields.io/badge/SHA--256-766F08?style=flat)

Explorer la génération de mots de passe à partir d'entropie audio ; sans audit de sécurité indépendant.

Le pipeline expérimental capture le bruit du microphone via ALSA, le traite avec SHA-256 et utilise l'échantillonnage par rejet pour sélectionner les caractères. GTK fournit l'interface ; cela ne démontre pas la qualité cryptographique de l'entropie.

**Architecture:** GTK / acquisition ALSA / SHA-256 / échantillonnage par rejet


**Données:** Échantillons audio et résultats de hachage.

**Release:** Aucune release GitHub publiée.


**Compétences:**

![C++](https://img.shields.io/badge/C%2B%2B-5A2582?style=flat) ![acquisition audio](https://img.shields.io/badge/acquisition%20audio-5A2582?style=flat) ![échantillonnage ; sécurité expérimentale](https://img.shields.io/badge/%C3%A9chantillonnage%20%3B%20s%C3%A9curit%C3%A9%20exp%C3%A9rimentale-5A2582?style=flat)

**Langages et technologies:** C++, GTK3, OpenSSL, ALSA.

**Données et modèle:** Microphone samples, entropy digest, counter, generated character sequences.

**Choix techniques:** Les échantillons audio sont hachés SHA-256 ; expansion par compteur et échantillonnage par rejet évitent le biais modulo. Aucun audit cryptographique indépendant.

![C++](https://img.shields.io/badge/C%2B%2B-5A2582?style=flat) ![entropy processing](https://img.shields.io/badge/entropy%20processing-5A2582?style=flat) ![hashing](https://img.shields.io/badge/hashing-5A2582?style=flat) ![rejection sampling](https://img.shields.io/badge/rejection%20sampling-5A2582?style=flat) ![audio capture](https://img.shields.io/badge/audio%20capture-5A2582?style=flat) ![native GUI](https://img.shields.io/badge/native%20GUI-5A2582?style=flat)

### privacy-broker-ops

<a href="https://github.com/guillaumeboileaupro/privacy-broker-ops">GitHub</a>


**Données et flux:** Demandes, statuts et brouillons de correspondance.

[Code source](https://github.com/guillaumeboileaupro/privacy-broker-ops) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/privacy-broker-ops/releases)


![Python](https://img.shields.io/badge/Python-007D9B?style=flat) ![FastAPI](https://img.shields.io/badge/FastAPI-5A2582?style=flat) ![SQLite](https://img.shields.io/badge/SQLite-347A55?style=flat) ![Pydantic](https://img.shields.io/badge/Pydantic-766F08?style=flat)

Suivre localement les demandes de confidentialité et préparer des brouillons à valider.

Une CLI et un tableau de bord locaux organisent les demandes de confidentialité, leurs statuts et les brouillons. Pydantic valide les données, SQLite les conserve et Jinja2 génère les brouillons sans envoi automatique.

**Architecture:** CLI Typer / FastAPI / Pydantic / SQLite / Jinja2


**Données:** Demandes de confidentialité et brouillons.

**Release:** Aucune release GitHub publiée.


**Compétences:**

![API](https://img.shields.io/badge/API-5A2582?style=flat) ![automatisation](https://img.shields.io/badge/automatisation-5A2582?style=flat) ![modélisation](https://img.shields.io/badge/mod%C3%A9lisation-5A2582?style=flat) ![confidentialité](https://img.shields.io/badge/confidentialit%C3%A9-5A2582?style=flat)


---

**Langages et technologies:** Python 3.12, Typer, SQLite, Pydantic, Jinja2, Rich, FastAPI.

**Données et modèle:** Request records, organisations, deadlines, status, draft correspondence.

**Choix techniques:** CLI et interface web locales exploitent des données validées et des templates pour préparer et suivre les demandes ; envoi manuel.

![Data validation](https://img.shields.io/badge/Data%20validation-5A2582?style=flat) ![workflow modelling](https://img.shields.io/badge/workflow%20modelling-5A2582?style=flat) ![CLI design](https://img.shields.io/badge/CLI%20design-5A2582?style=flat) ![templating](https://img.shields.io/badge/templating-5A2582?style=flat) ![persistence](https://img.shields.io/badge/persistence-5A2582?style=flat) ![privacy engineering](https://img.shields.io/badge/privacy%20engineering-5A2582?style=flat)

## Laboratoire de jeux

Une approche technique commune pour trois mécaniques de jeu différentes.

### Mastermind

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Mastermind/main/static/mastermind.svg" alt="Mastermind logo" width="96" align="right">


**Données et flux:** Combinaisons secrètes, propositions et indices.

[Code source](https://github.com/guillaumeboileaupro/Mastermind) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/Mastermind/releases)


![Python](https://img.shields.io/badge/Python-007D9B?style=flat) ![FastAPI](https://img.shields.io/badge/FastAPI-5A2582?style=flat) ![JavaScript](https://img.shields.io/badge/JavaScript-347A55?style=flat) ![SQLite](https://img.shields.io/badge/SQLite-766F08?style=flat)

Implémenter les règles du jeu de déduction et la persistance des parties.

**Architecture:** HTML/CSS/JS / FastAPI / SQLite / pywebview


**Données:** Combinaisons secrètes et indices.

**Release:** Aucune release GitHub publiée.


**Compétences:**

![Logique de jeu](https://img.shields.io/badge/Logique%20de%20jeu-5A2582?style=flat) ![full-stack](https://img.shields.io/badge/full--stack-5A2582?style=flat) ![persistance](https://img.shields.io/badge/persistance-5A2582?style=flat) ![packaging desktop](https://img.shields.io/badge/packaging%20desktop-5A2582?style=flat)

**Langages et technologies:** Python, FastAPI, SQLite, HTML, CSS, JavaScript, pywebview.

**Données et modèle:** Secret combinations, guesses, feedback, game state.

**Choix techniques:** Les règles sont séparées de la présentation ; le score distingue positions exactes et couleurs mal placées. API locale et webview assurent l'interaction.

![Algorithm design](https://img.shields.io/badge/Algorithm%20design-5A2582?style=flat) ![state management](https://img.shields.io/badge/state%20management-5A2582?style=flat) ![API design](https://img.shields.io/badge/API%20design-5A2582?style=flat) ![game logic](https://img.shields.io/badge/game%20logic-5A2582?style=flat) ![persistence](https://img.shields.io/badge/persistence-5A2582?style=flat) ![UI](https://img.shields.io/badge/UI-5A2582?style=flat)

### Connect-Four

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Connect-Four/main/static/puissance-4.svg" alt="Connect-Four logo" width="96" align="right">


**Données et flux:** État du plateau, coups et alignements gagnants.

[Code source](https://github.com/guillaumeboileaupro/Connect-Four) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/Connect-Four/releases)


![Python](https://img.shields.io/badge/Python-007D9B?style=flat) ![FastAPI](https://img.shields.io/badge/FastAPI-5A2582?style=flat) ![JavaScript](https://img.shields.io/badge/JavaScript-347A55?style=flat) ![SQLite](https://img.shields.io/badge/SQLite-766F08?style=flat)

Implémenter les règles d'alignement à deux joueurs et une interface web/desktop commune.

**Architecture:** HTML/CSS/JS / FastAPI / SQLite / pywebview


**Données:** État du plateau et coups.

**Release:** Aucune release GitHub publiée.


**Compétences:**

![Logique de jeu](https://img.shields.io/badge/Logique%20de%20jeu-5A2582?style=flat) ![full-stack](https://img.shields.io/badge/full--stack-5A2582?style=flat) ![persistance](https://img.shields.io/badge/persistance-5A2582?style=flat) ![packaging desktop](https://img.shields.io/badge/packaging%20desktop-5A2582?style=flat)

**Langages et technologies:** Python, FastAPI, SQLite, HTML, CSS, JavaScript, pywebview.

**Données et modèle:** Board cells, players, moves, winning state.

**Choix techniques:** Transitions du plateau et détection des alignements constituent le domaine, exposé par API locale et interface web de bureau.

![Matrix algorithms](https://img.shields.io/badge/Matrix%20algorithms-5A2582?style=flat) ![state transitions](https://img.shields.io/badge/state%20transitions-5A2582?style=flat) ![rule validation](https://img.shields.io/badge/rule%20validation-5A2582?style=flat) ![API design](https://img.shields.io/badge/API%20design-5A2582?style=flat) ![UI](https://img.shields.io/badge/UI-5A2582?style=flat) ![testing](https://img.shields.io/badge/testing-5A2582?style=flat)

### Minesweeper

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Minesweeper/main/static/demineur.svg" alt="Minesweeper logo" width="96" align="right">


**Données et flux:** Placement des mines, cases révélées, drapeaux et état de partie.

[Code source](https://github.com/guillaumeboileaupro/Minesweeper) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/Minesweeper/releases)


![Python](https://img.shields.io/badge/Python-007D9B?style=flat) ![FastAPI](https://img.shields.io/badge/FastAPI-5A2582?style=flat) ![JavaScript](https://img.shields.io/badge/JavaScript-347A55?style=flat) ![SQLite](https://img.shields.io/badge/SQLite-766F08?style=flat)

Implémenter l'exploration de grille, le placement des mines et les statistiques persistantes.

**Architecture:** HTML/CSS/JS / FastAPI / SQLite / pywebview


**Données:** Emplacement des mines et cases révélées.

**Release:** Aucune release GitHub publiée.


**Compétences:**

![Logique de jeu](https://img.shields.io/badge/Logique%20de%20jeu-5A2582?style=flat) ![full-stack](https://img.shields.io/badge/full--stack-5A2582?style=flat) ![persistance](https://img.shields.io/badge/persistance-5A2582?style=flat) ![packaging desktop](https://img.shields.io/badge/packaging%20desktop-5A2582?style=flat)

**Langages et technologies:** Python, FastAPI, SQLite, HTML, CSS, JavaScript, pywebview.

**Données et modèle:** Grid, mine locations, neighbour counts, revealed cells, flags.

**Choix techniques:** La logique de grille calcule les mines voisines et les transitions de révélation séparément de la présentation interactive.

![Grid algorithms](https://img.shields.io/badge/Grid%20algorithms-5A2582?style=flat) ![neighbour traversal](https://img.shields.io/badge/neighbour%20traversal-5A2582?style=flat) ![state management](https://img.shields.io/badge/state%20management-5A2582?style=flat) ![API design](https://img.shields.io/badge/API%20design-5A2582?style=flat) ![UI](https://img.shields.io/badge/UI-5A2582?style=flat) ![testing](https://img.shields.io/badge/testing-5A2582?style=flat)

## Cloud personnel et architecture distribuée

### GG-Project

![Privé](https://img.shields.io/badge/Statut-Priv%C3%A9-766F08?style=flat) ![Angular](https://img.shields.io/badge/Angular-007D9B?style=flat) ![NestJS](https://img.shields.io/badge/NestJS-007D9B?style=flat) ![Docker](https://img.shields.io/badge/Docker-007D9B?style=flat)

Plateforme cloud personnelle auto-hébergée réunissant gestion de fichiers, photos, albums, partage, calendrier et messagerie. Le projet vise à maîtriser le stockage et le déploiement de ses propres services plutôt que de dépendre d'une plateforme centralisée. La gestion de fichiers intègre une redondance configurable des volumes et une vérification d'intégrité SHA-256. Une analyse IA des photos est prévue via un service optionnel.

| Dépôt | Responsabilité | Compétences |
|---|---|---|
| GG-Project | Orchestration, intégration et tests de la pile | Architecture système, automatisation Make |
| GG-API | API NestJS, MongoDB, JWT, ACL, fichiers et OAuth | Backend, sécurité applicative, modélisation |
| GG-Front | Portail Angular PWA, navigation, partage et administration | TypeScript, UX, intégration API |
| GG-Shared | DTO et contrats TypeScript communs | Typage, contrats interservices |
| GG-Infra | Docker Compose, Traefik, Redis, HTTPS et observabilité | DevOps, réseau, déploiement |

**Données :** fichiers, métadonnées, albums, comptes, groupes et autorisations.

**Publication envisagée :** audit des secrets et de l'historique, suppression des dépendances privées bloquantes, démonstration reproductible. Les cinq dépôts restent privés.

**Langages et technologies:** TypeScript, Angular, NestJS, MongoDB, Redis, Docker Compose, Traefik.

**Données et modèle:** Files, metadata, users, groups, ACL, albums, shares, integrity hashes.

**Choix techniques:** API, frontend, contrats et infrastructure séparés définissent les frontières de déploiement. JWT, ACL et SHA-256 traitent accès et intégrité. Publication après audit des secrets et dépendances.

![Full-stack architecture](https://img.shields.io/badge/Full-stack%20architecture-5A2582?style=flat) ![REST](https://img.shields.io/badge/REST-5A2582?style=flat) ![PWA](https://img.shields.io/badge/PWA-5A2582?style=flat) ![access control](https://img.shields.io/badge/access%20control-5A2582?style=flat) ![data modelling](https://img.shields.io/badge/data%20modelling-5A2582?style=flat) ![reverse proxy](https://img.shields.io/badge/reverse%20proxy-5A2582?style=flat) ![TLS](https://img.shields.io/badge/TLS-5A2582?style=flat) ![container orchestration](https://img.shields.io/badge/container%20orchestration-5A2582?style=flat) ![storage integrity](https://img.shields.io/badge/storage%20integrity-5A2582?style=flat)

## Productivité et gestion de données

### ContactFlow

![Privé](https://img.shields.io/badge/Statut-Priv%C3%A9-766F08?style=flat) ![Angular](https://img.shields.io/badge/Angular-007D9B?style=flat) ![FastAPI](https://img.shields.io/badge/FastAPI-007D9B?style=flat) ![SQLite](https://img.shields.io/badge/SQLite-007D9B?style=flat)

Application locale mono-utilisateur de gestion de contacts et de préparation de communications. L'import XLSX ou CSV sépare la prévisualisation de la confirmation, valide les colonnes attendues et empêche les imports ambigus. Le stockage utilise SQLite en mémoire avec des instantanés chiffrés AES-256-GCM et une clé séparée. L'envoi via Proton webmail reste manuel.

**Architecture :** Angular / FastAPI / validation d'import / SQLite / chiffrement / Docker Compose.

**Données :** contacts, champs administratifs et consentements.

**Compétences :** ![Data validation](https://img.shields.io/badge/Validation%20des%20donn%C3%A9es-5A2582?style=flat) ![Encryption](https://img.shields.io/badge/Chiffrement-5A2582?style=flat) ![CI](https://img.shields.io/badge/CI%2FCD-5A2582?style=flat)

**Publication envisagée :** recette fonctionnelle, validation sur des données synthétiques et qualification de la distribution. Projet privé.

**Langages et technologies:** Angular, TypeScript, FastAPI, Python, SQLite, Docker.

**Données et modèle:** Contact records, consent, XLSX/CSV imports, encrypted snapshots.

**Choix techniques:** Prévisualisation et validation précèdent la confirmation d'import ; persistance locale par instantanés chiffrés. Envoi manuel.

![ETL](https://img.shields.io/badge/ETL-5A2582?style=flat) ![schema validation](https://img.shields.io/badge/schema%20validation-5A2582?style=flat) ![consent management](https://img.shields.io/badge/consent%20management-5A2582?style=flat) ![encryption](https://img.shields.io/badge/encryption-5A2582?style=flat) ![local persistence](https://img.shields.io/badge/local%20persistence-5A2582?style=flat) ![API design](https://img.shields.io/badge/API%20design-5A2582?style=flat) ![frontend](https://img.shields.io/badge/frontend-5A2582?style=flat) ![integration testing](https://img.shields.io/badge/integration%20testing-5A2582?style=flat)

## Projets en préparation

Ces projets sont en cours de qualification ou de réorganisation. Leur code n'est pas encore accessible publiquement.

| Projet | Objectif | Travail avant publication |
|---|---|---|
| Gravitational Waves | Bibliothèques de recherche : inférence SGWB, cosmologie, populations astrophysiques, instrumentation LISA et Einstein Telescope | Audit scientifique, refactorisation, tests et reproductibilité |
| CATpyLISA | Traitement de catalogues astrophysiques pour LISA | Qualification indépendante et documentation |
