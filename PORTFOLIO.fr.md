<img src="https://raw.githubusercontent.com/guillaumeboileaupro/guillaumeboileaupro/main/assets/profile-banner.svg" width="100%" alt="BOILEAU Guillaume - Data Scientist, R&amp;D Engineer, Signal Processing Expert">

[English](README.md) | **Français**

Je développe des outils pour comprendre des données complexes, automatiser le travail d'ingénierie et transformer des méthodes numériques en logiciels utilisables.



## Construire de meilleurs logiciels

De la création à la qualification par les preuves : trois outils complémentaires pour le cycle de vie logiciel.

### Forge-my-Project

La création d'un dépôt implique souvent de répéter les mêmes décisions concernant les outils, les contrôles qualité et les conventions de développement. Forge transforme ces décisions en une spécification explicite grâce à un questionnaire local. Son objectif est de produire une fondation maintenable plutôt qu'une collection de fichiers génériques.

La génération sépare la collecte de configuration, la validation, le rendu des templates et l'application sur le système de fichiers. Cette séparation permet d'inspecter les changements, de détecter les conflits et de restaurer les fichiers après un échec. Le projet couvre également le développement assisté par agents grâce aux instructions réutilisables, aux skills épinglés et aux contrôles de sécurité générés.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Forge-my-Project/main/assets/logo.svg" alt="Forge-my-Project logo" width="96" align="right">


**Données et flux:** Contraintes projet, templates, configurations générées et sauvegardes de restauration.

[Code source](https://github.com/guillaumeboileaupro/Forge-my-Project) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/Forge-my-Project/releases)


<img alt="Python" src="https://img.shields.io/badge/Python-3178C6?style=flat" /> <img alt="DevSecOps" src="https://img.shields.io/badge/DevSecOps-536878?style=flat" /> <img alt="CI/CD" src="https://img.shields.io/badge/CI%2FCD-347A55?style=flat" /> <img alt="Git" src="https://img.shields.io/badge/Git-3178C6?style=flat" /> <img alt="Security" src="https://img.shields.io/badge/Security-B74B24?style=flat" />

Générer des socles de projets sécurisés et reproductibles à partir d'un questionnaire configurable.

Le questionnaire recueille les contraintes avant de générer la structure du dépôt, les configurations, les instructions agents et les contrôles qualité. Les écritures contrôlées, sauvegardes et restaurations protègent les fichiers existants. L'outil fonctionne localement sans modèle IA embarqué.

**Architecture:** Serveur Python / questionnaire / validation / templates / écriture contrôlée


**Données:** Contraintes projet, configurations générées et sauvegardes.

**Release:** [v2.0.0](https://github.com/guillaumeboileaupro/Forge-my-Project/releases/tag/v2.0.0) - VS Code (.vsix)


**Compétences:**

<img alt="Architecture logicielle" src="https://img.shields.io/badge/Architecture%20logicielle-536878?style=flat" /> <img alt="génération sécurisée" src="https://img.shields.io/badge/g%C3%A9n%C3%A9ration%20s%C3%A9curis%C3%A9e-536878?style=flat" /> <img alt="restauration" src="https://img.shields.io/badge/restauration-536878?style=flat" /> <img alt="CI" src="https://img.shields.io/badge/CI-536878?style=flat" />

**Langages et technologies:** Python 3.11+, POSIX shell, HTML/CSS/JS, GitHub Actions.

**Modèle de données et datasets:** Spécifications JSON, profils, templates, plans de fichiers, conflits et sauvegardes.

**Choix d'architecture:** La validation et le rendu sont séparés des écritures disque. Approbation, diff et restauration transactionnelle protègent les fichiers. Les skills externes sont épinglés par commit et empreinte. Neuf profils sont testés en CI.

**Compétences techniques:**

<img alt="Python" src="https://img.shields.io/badge/Python-3178C6?style=flat" /> <img alt="JSON validation" src="https://img.shields.io/badge/JSON%20validation-347A55?style=flat" /> <img alt="template engines" src="https://img.shields.io/badge/template%20engines-536878?style=flat" /> <img alt="secure filesystem" src="https://img.shields.io/badge/secure%20filesystem-536878?style=flat" /> <img alt="Git hooks" src="https://img.shields.io/badge/Git%20hooks-3178C6?style=flat" /> <img alt="CI/CD" src="https://img.shields.io/badge/CI%2FCD-347A55?style=flat" /> <img alt="dependency auditing" src="https://img.shields.io/badge/dependency%20auditing-347A55?style=flat" /> <img alt="agent tooling" src="https://img.shields.io/badge/agent%20tooling-536878?style=flat" /> <img alt="integration testing" src="https://img.shields.io/badge/integration%20testing-347A55?style=flat" />

### Qualif-my-Project

Qualif intervient à une autre étape du cycle logiciel : déterminer si un dépôt existant satisfait des objectifs explicites de qualité et de sécurité. Une compilation réussie ne suffit pas à qualifier un logiciel ; les évaluations sont organisées autour des risques, des constats observables et des preuves reproductibles associées à une révision du code.

Le workspace Rust sépare orchestration, frontières d'exécution et persistance. Des adaptateurs propres aux langages exécutent les contrôles dans des environnements isolés, tandis que des contrats versionnés rendent les résultats comparables. Les campagnes et archives signées assurent la traçabilité des évaluations successives. L'analyse IA facultative reste consultative.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Qualif-my-Project/main/assets/logo.svg" alt="Qualif-my-Project logo" width="96" align="right">


**Données et flux:** Résultats JSON versionnés, évaluations de risques et preuves conservées dans SQLite.

[Code source](https://github.com/guillaumeboileaupro/Qualif-my-Project) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/Qualif-my-Project/releases)


<img alt="Rust" src="https://img.shields.io/badge/Rust-3178C6?style=flat" /> <img alt="Docker" src="https://img.shields.io/badge/Docker-3178C6?style=flat" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3178C6?style=flat" /> <img alt="Software testing" src="https://img.shields.io/badge/Software%20testing-347A55?style=flat" /> <img alt="AI agents" src="https://img.shields.io/badge/AI%20agents-536878?style=flat" />

Évaluer la qualité et les risques logiciels par des contrôles reproductibles et des preuves ; en développement.

Un workspace Rust orchestre les contrôles déterministes et l'assistance IA facultative. Docker isole les exécutions, les contrats versionnés structurent les résultats et SQLite conserve les preuves. L'objectif est d'évaluer les risques, pas seulement de compter les alertes de lint.

**Architecture:** Workspace Rust / contrats / passerelle hôte / adaptateurs Docker / SQLite


**Données:** Résultats JSON versionnés et preuves SQLite.

**Release:** Aucune release GitHub publiée.


**Compétences:**

<img alt="Qualification par les risques" src="https://img.shields.io/badge/Qualification%20par%20les%20risques-347A55?style=flat" /> <img alt="isolation" src="https://img.shields.io/badge/isolation-B74B24?style=flat" /> <img alt="contrats" src="https://img.shields.io/badge/contrats-536878?style=flat" /> <img alt="DevSecOps" src="https://img.shields.io/badge/DevSecOps-536878?style=flat" />

**Langages et technologies:** Rust, Cargo, SQLite, JSON Schema, Docker, Unix sockets, Ollama.

**Modèle de données et datasets:** Campagnes, SHA Git, plans approuvés, preuves, checkpoints, verdicts, patches et manifestes signés.

**Choix d'architecture:** La passerelle hôte isole Git et Docker de l'API. Les conteneurs épinglés exécutent les adaptateurs sur des copies jetables. Verdicts déterministes avant avis IA. Rapports HTML/PDF/JSON/JUnit/SARIF et archives signées SHA-256/Ed25519.

**Compétences techniques:**

<img alt="Rust" src="https://img.shields.io/badge/Rust-3178C6?style=flat" /> <img alt="typed contracts" src="https://img.shields.io/badge/typed%20contracts-536878?style=flat" /> <img alt="sandboxing" src="https://img.shields.io/badge/sandboxing-B74B24?style=flat" /> <img alt="risk-based testing" src="https://img.shields.io/badge/risk--based%20testing-347A55?style=flat" /> <img alt="static analysis" src="https://img.shields.io/badge/static%20analysis-536878?style=flat" /> <img alt="dependency auditing" src="https://img.shields.io/badge/dependency%20auditing-347A55?style=flat" /> <img alt="cryptography" src="https://img.shields.io/badge/cryptography-B74B24?style=flat" /> <img alt="local LLM" src="https://img.shields.io/badge/local%20LLM-536878?style=flat" /> <img alt="regression testing" src="https://img.shields.io/badge/regression%20testing-5A2582?style=flat" /> <img alt="evidence provenance" src="https://img.shields.io/badge/evidence%20provenance-536878?style=flat" />

### my-skills

Ce dépôt traite les instructions d'agents comme des composants d'ingénierie réutilisables. Au lieu de dupliquer des prompts longs entre projets, les skills encapsulent un workflow spécialisé, accompagné de scripts et de métadonnées. L'objectif est de faciliter la reproductibilité et la maintenance des pratiques entre dépôts.

La distinction entre instructions descriptives et outils exécutables est importante : les premières transmettent le contexte et les décisions, tandis que les scripts réalisent les opérations répétables. Les mécanismes d'installation permettent d'utiliser cette collection dans différents environnements d'agents.


<a href="https://github.com/guillaumeboileaupro/my-skills">GitHub</a>

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/my-skills/main/assets/branding/my-skills-logo.svg" alt="my-skills logo" width="96" align="right">


**Données et flux:** Instructions SKILL.md, métadonnées et scripts exécutables.

[Code source](https://github.com/guillaumeboileaupro/my-skills) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/my-skills/releases)


<img alt="Codex" src="https://img.shields.io/badge/Codex-536878?style=flat" /> <img alt="Claude" src="https://img.shields.io/badge/Claude-536878?style=flat" /> <img alt="Automation" src="https://img.shields.io/badge/Automation-536878?style=flat" />

Mutualiser les instructions et workflows exécutables des agents de développement.

Ce dépôt fournit des définitions de skills et des scripts réutilisables pour Codex et Claude. Il complète la préparation des projets par Forge et les workflows de qualification de Qualif, sans constituer une application autonome.

**Architecture:** Dossiers de skills / scripts exécutables / installation


**Données:** Métadonnées des skills et scripts exécutables.

**Release:** Aucune release GitHub publiée.


**Compétences:**

<img alt="Conception de workflows agents" src="https://img.shields.io/badge/Conception%20de%20workflows%20agents-536878?style=flat" /> <img alt="mutualisation" src="https://img.shields.io/badge/mutualisation-008080?style=flat" /> <img alt="automatisation" src="https://img.shields.io/badge/automatisation-536878?style=flat" />


---

**Langages et technologies:** Markdown, shell, Git.

**Données et modèle:** SKILL.md, metadata, scripts, installation targets.

**Choix techniques:** Répertoires de skills séparant instructions et scripts exécutables ; installation pour Codex et Claude.

<img alt="Agent tooling" src="https://img.shields.io/badge/Agent%20tooling-536878?style=flat" /> <img alt="workflow automation" src="https://img.shields.io/badge/workflow%20automation-536878?style=flat" /> <img alt="documentation" src="https://img.shields.io/badge/documentation-536878?style=flat" /> <img alt="reusable interfaces" src="https://img.shields.io/badge/reusable%20interfaces-536878?style=flat" /> <img alt="shell scripting" src="https://img.shields.io/badge/shell%20scripting-536878?style=flat" />

## Explorer les données et l'Univers


### Spectral-separation-and-Omega_0

<a href="https://github.com/guillaumeboileaupro/Spectral-separation-and-Omega_0">GitHub</a>


**Données et flux:** Modèles spectraux et paramètres du fond stochastique.

[Code source](https://github.com/guillaumeboileaupro/Spectral-separation-and-Omega_0) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/Spectral-separation-and-Omega_0/releases)


<img alt="Bayesian inference" src="https://img.shields.io/badge/Bayesian%20inference-5A2582?style=flat" /> <img alt="MCMC" src="https://img.shields.io/badge/MCMC-5A2582?style=flat" /> <img alt="Spectral analysis" src="https://img.shields.io/badge/Spectral%20analysis-007D9B?style=flat" /> <img alt="LISA" src="https://img.shields.io/badge/LISA-008080?style=flat" />

Estimer les fonds stochastiques d'ondes gravitationnelles et séparer les contributions spectrales superposées.

**Architecture:** Sources scientifiques ; architecture interne à vérifier


**Données:** Modèles spectraux et paramètres du fond stochastique.

**Release:** Aucune release GitHub publiée.


**Compétences:**

<img alt="Séparation spectrale et fonds stochastiques" src="https://img.shields.io/badge/S%C3%A9paration%20spectrale%20et%20fonds%20stochastiques-007D9B?style=flat" />

**Objectif scientifique:** Séparer des processus stochastiques indépendants aux spectres superposés et estimer l'amplitude cosmologique Omega_0 dans des observations LISA simulées. Comparaison des prévisions locales d'incertitude et de l'échantillonnage a posteriori.

**Méthodes mathématiques:** Vraisemblance de Whittle, maximum de vraisemblance, Hessienne espérée, information de Fisher, covariance inverse, borne de Cramér-Rao, fonctions hypergéométriques généralisées, intégration logarithmique et quadrature trapézoïdale. MCMC adaptatif et Metropolis-Hastings pour les postérieures multidimensionnelles.

**Données et validation:** Observations simulées LISA Data Challenge, séries XYZ et AET, spectres de puissance, amplitudes et indices spectraux. Comparaison des sommes discrètes et intégrales entre 10^-5 et 1 Hz, études de convergence, corner plots et incertitudes.

**Implémentation:** Le manuscrit documente Python 3.6.6 ; le dépôt public contient le LaTeX et les figures, pas les sources Python exécutables. Il s'agit d'une archive scientifique.

### Cosmological_model

<a href="https://github.com/guillaumeboileaupro/Cosmological_model">GitHub</a>


**Données et flux:** Paramètres cosmologiques et prédictions numériques.

[Code source](https://github.com/guillaumeboileaupro/Cosmological_model) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/Cosmological_model/releases)


<img alt="Cosmology" src="https://img.shields.io/badge/Cosmology-008080?style=flat" /> <img alt="Numerical modelling" src="https://img.shields.io/badge/Numerical%20modelling-A15C00?style=flat" /> <img alt="Gravitational waves" src="https://img.shields.io/badge/Gravitational%20waves-008080?style=flat" />

Modéliser les sources cosmologiques d'ondes gravitationnelles et étudier la sensibilité aux paramètres.

**Architecture:** Sources scientifiques ; architecture interne à vérifier


**Données:** Paramètres cosmologiques et prédictions numériques.

**Release:** Aucune release GitHub publiée.


**Compétences:**

<img alt="Modélisation cosmologique" src="https://img.shields.io/badge/Mod%C3%A9lisation%20cosmologique-008080?style=flat" />

**Objectif scientifique:** Étudier la séparabilité des fonds stochastiques cosmologiques et astrophysiques selon plusieurs formes spectrales.

**Données et expériences:** Figures de lois de puissance brisées et doublement brisées, signaux à deux pics, cordes cosmiques et contributions de naines blanches. Études Fisher entre 0,0001 et 0,1 Hz de fréquence de référence, avec ou sans contribution astrophysique. Chaînes MCMC, distributions, ajustements spectraux et corner plots.

**Limites:** Le dépôt public contient des résultats graphiques, sans implémentation exécutable vérifiée. Langage, dépendances et convergence ne peuvent être établis à partir des seules figures.

## Repousser les limites du calcul

Partitionnement adaptatif, exécution parallèle et évaluation expérimentale des performances.

### RALPS

<a href="https://github.com/guillaumeboileaupro/RALPS">GitHub</a>

<img src="https://raw.githubusercontent.com/guillaumeboileaupro/RALPS/d22e76a47f492e188509e7af68b2062ef68cc872/assets/branding/rapls-logo.svg" alt="RALPS logo" width="96" align="right">



[Code source](https://github.com/guillaumeboileaupro/RALPS) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/RALPS/releases)


<img alt="Rust" src="https://img.shields.io/badge/Rust-3178C6?style=flat" /> <img alt="Parallel algorithms" src="https://img.shields.io/badge/Parallel%20algorithms-A15C00?style=flat" /> <img alt="HPC" src="https://img.shields.io/badge/HPC-536878?style=flat" /> <img alt="Benchmarking" src="https://img.shields.io/badge/Benchmarking-536878?style=flat" />

Étudier le tri parallèle adaptatif par partitions linéaires et logarithmiques ; gain de performance non démontré.

La méthode profile la distribution des données, combine des bornes linéaires et géométriques, compte les éléments par partition et utilise les sommes préfixes pour les redistribuer. Les partitions surchargées sont subdivisées récursivement. Les performances CPU et GPU doivent être établies par des benchmarks comparatifs.




**Release:** Aucune release GitHub publiée.

**Langages et technologies:** Rust, Cargo, parallélisme CPU, expériences analytiques Python ; CUDA prévu.

**Modèle de données et datasets:** Tableaux numériques synthétiques, distributions uniformes et asymétriques, histogrammes linéaires/géométriques, effectifs, offsets et temps mesurés.

**Architecture et choix techniques:** La réduction des bornes alimente une union de grilles linéaires et géométriques. Les effectifs exacts permettent le scoring, les sommes préfixes et la redistribution disjointe. Le raffinement récursif et le tri indépendant des feuilles évitent une fusion comparative. Les récursions séquentielle et parallèle existent ; le GPU n'est pas implémenté. Les premières mesures indiquent environ 5x avec 12 workers sur 6 coeurs, mais seulement la parité avec le tri Rust standard monothread.

**Compétences mobilisées:**

<img alt="Algorithmique" src="https://img.shields.io/badge/Algorithmique-A15C00?style=flat" /> <img alt="distributions numériques" src="https://img.shields.io/badge/distributions%20num%C3%A9riques-536878?style=flat" /> <img alt="histogrammes parallèles" src="https://img.shields.io/badge/histogrammes%20parall%C3%A8les-536878?style=flat" /> <img alt="sommes préfixes" src="https://img.shields.io/badge/sommes%20pr%C3%A9fixes-536878?style=flat" /> <img alt="trafic mémoire" src="https://img.shields.io/badge/trafic%20m%C3%A9moire-536878?style=flat" /> <img alt="équilibrage de charge" src="https://img.shields.io/badge/%C3%A9quilibrage%20de%20charge-8C477E?style=flat" /> <img alt="récursion" src="https://img.shields.io/badge/r%C3%A9cursion-536878?style=flat" /> <img alt="invariants" src="https://img.shields.io/badge/invariants-536878?style=flat" /> <img alt="benchmarks" src="https://img.shields.io/badge/benchmarks-536878?style=flat" />


---

**Algorithme et architecture:** Workspace Rust séparant coeur scalaire, exécution CPU et benchmarks. Modules de grilles linéaires/géométriques, histogrammes, score de coût, partitions, sommes préfixes, scatter, récursion, propriété des buffers et fallback. Côté CPU : pools de workers, ordonnancement, comptage, réduction et scatter.

**Données et validation:** Entrées synthétiques uniformes, normales, asymétriques, mélanges et ordonnées. Tests NaN, zéro signé, conservation des permutations, ordre des clés, scatter disjoint, bornes mémoire, progression et récursion. Manifestes de benchmarks SHA-256.

**Performance:** Équilibrage adaptatif de charge et réduction du travail comparatif, offsets par worker et comptabilité mémoire explicites. Mesures de scaling CPU séparées des tests de correction ; implémentation GPU non établie.

## Rendre l'IA utile

Inférence locale et workflows pratiques respectueux de la confidentialité.

### InterviewScribe

InterviewScribe transforme des enregistrements vocaux en contenus exploitables pour l'analyse et la correction. Il associe reconnaissance automatique de la parole locale, diarisation, horodatage et segmentation structurée. L'inférence locale réduit la dépendance aux services externes et évite de transmettre les enregistrements à une API distante.

L'application conserve la transcription initiale séparément des modifications de l'utilisateur, permettant de corriger les résultats sans perdre la production originale du modèle. Les exports répondent aux usages documentaires et aux sous-titres. Le packaging des modèles, leur intégrité et les compilations multiplateformes constituent des enjeux importants en raison de la taille des modèles vocaux.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/InterviewScribe/main/assets/interviewscribe-logo.svg" alt="InterviewScribe logo" width="96" align="right">


**Données et flux:** Audio, transcriptions brutes et corrigées, identifiants des intervenants et fichiers exportés.

[Code source](https://github.com/guillaumeboileaupro/InterviewScribe) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/InterviewScribe/releases)


<img alt="Whisper" src="https://img.shields.io/badge/Whisper-007D9B?style=flat" /> <img alt="Speech processing" src="https://img.shields.io/badge/Speech%20processing-007D9B?style=flat" /> <img alt="Local AI" src="https://img.shields.io/badge/Local%20AI-536878?style=flat" />

Transcrire des entretiens localement, distinguer les intervenants, corriger et exporter les transcriptions.

L'audio est traité localement avec Whisper. La transcription brute est conservée séparément des corrections, et le workflow desktop prend en charge la séparation des intervenants et plusieurs formats d'export. Des paquets existent pour Linux, Windows et Android, avec une validation matérielle incomplète.

**Architecture:** Audio / inférence Whisper locale / séparation / édition / export


**Données:** Audio, transcriptions brutes et corrigées, intervenants.

**Release:** [v0.3.0](https://github.com/guillaumeboileaupro/InterviewScribe/releases/tag/v0.3.0) - Linux (.deb), Windows (.exe), Android ARM64 (.apk), SHA-256


**Compétences:**

<img alt="Traitement vocal" src="https://img.shields.io/badge/Traitement%20vocal-536878?style=flat" /> <img alt="inférence locale" src="https://img.shields.io/badge/inf%C3%A9rence%20locale-536878?style=flat" /> <img alt="confidentialité" src="https://img.shields.io/badge/confidentialit%C3%A9-536878?style=flat" /> <img alt="distribution multiplateforme" src="https://img.shields.io/badge/distribution%20multiplateforme-536878?style=flat" />

[Versions distribuées](https://github.com/guillaumeboileaupro/InterviewScribe/releases)


---

**Langages et technologies:** Rust, Tauri 2, Node.js, pnpm, Whisper, WeSpeaker CAM++.

**Modèle de données et datasets:** Audio/vidéo, segments horodatés, embeddings vocaux, transcription brute immuable, corrections réversibles, sous-titres et exports.

**Choix d'architecture:** Inférence hors ligne avec Whisper Tiny à Large v3 Turbo Q5_0 ; diarisation bureau WeSpeaker. Taille et SHA-256 des modèles contrôlés avant compilation. Paquets Linux, Windows et Android ; validation manuelle Windows et sur appareil Android restante.

**Compétences techniques:**

<img alt="Speech recognition" src="https://img.shields.io/badge/Speech%20recognition-007D9B?style=flat" /> <img alt="signal processing" src="https://img.shields.io/badge/signal%20processing-007D9B?style=flat" /> <img alt="diarisation" src="https://img.shields.io/badge/diarisation-007D9B?style=flat" /> <img alt="embeddings" src="https://img.shields.io/badge/embeddings-007D9B?style=flat" /> <img alt="model packaging" src="https://img.shields.io/badge/model%20packaging-536878?style=flat" /> <img alt="privacy" src="https://img.shields.io/badge/privacy-B74B24?style=flat" /> <img alt="cross-platform builds" src="https://img.shields.io/badge/cross--platform%20builds-8C477E?style=flat" /> <img alt="integrity verification" src="https://img.shields.io/badge/integrity%20verification-B74B24?style=flat" /> <img alt="document export" src="https://img.shields.io/badge/document%20export-536878?style=flat" />

## Ingénierie du quotidien

Trois applications distinctes : mobilité ferroviaire, calcul de recettes et pilotage d'appareils connectés.

### OnTime

OnTime traite l'écart entre un horaire ferroviaire et le moment où le voyageur doit effectivement partir. L'application combine les départs, le temps de marche et des marges configurables pour transformer les horaires en estimation exploitable du moment de départ.

L'implémentation Android associe une logique Kotlin native, une interface Compose et un widget. La séparation des calculs de trajet et de l'affichage distingue les règles temporelles des notifications et de l'interface. L'accès au fournisseur d'horaires nécessite des identifiants et la pertinence des résultats dépend de la fraîcheur des données.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/OnTime/main/assets/branding/ontime-logo.svg" alt="OnTime logo" width="96" align="right">


**Données et flux:** Horaires ferroviaires, heures de départ, durées de marche et marges utilisateur.

[Code source](https://github.com/guillaumeboileaupro/OnTime) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/OnTime/releases)


<img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-3178C6?style=flat" /> <img alt="Android" src="https://img.shields.io/badge/Android-536878?style=flat" /> <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-536878?style=flat" /> <img alt="REST API" src="https://img.shields.io/badge/REST%20API-536878?style=flat" />

Fournir les horaires ferroviaires, rappels et widgets sur Android.

Le domaine Kotlin gère les horaires de départ, le temps de marche et les marges. L'interface Android Compose présente les trains et widgets ; les données en direct nécessitent une clé API.

**Architecture:** Domaine Kotlin / Compose / données ferroviaires / widgets


**Données:** Horaires ferroviaires, durées de marche et marges.

**Release:** Aucune release GitHub publiée.


**Compétences:**

<img alt="Architecture mobile" src="https://img.shields.io/badge/Architecture%20mobile-536878?style=flat" /> <img alt="logique temporelle" src="https://img.shields.io/badge/logique%20temporelle-536878?style=flat" /> <img alt="intégration API" src="https://img.shields.io/badge/int%C3%A9gration%20API-536878?style=flat" />

**Langages et technologies:** Kotlin, Android, Jetpack Compose.

**Données et modèle:** Train schedules, stations, walking duration, departure margins, reminders.

**Choix techniques:** Le coeur Android sépare les calculs de trajet de Compose ; les données SNCF alimentent les départs et le widget affiche les horaires. Une clé API est nécessaire.

<img alt="Mobile development" src="https://img.shields.io/badge/Mobile%20development-536878?style=flat" /> <img alt="API integration" src="https://img.shields.io/badge/API%20integration-536878?style=flat" /> <img alt="time calculations" src="https://img.shields.io/badge/time%20calculations-536878?style=flat" /> <img alt="reactive UI" src="https://img.shields.io/badge/reactive%20UI-3178C6?style=flat" /> <img alt="notifications" src="https://img.shields.io/badge/notifications-536878?style=flat" /> <img alt="widgets" src="https://img.shields.io/badge/widgets-8C477E?style=flat" />

### saponerie

L'application transforme la formulation de savon en problème numérique structuré. Les masses, indices de saponification, pureté de l'alcali, surgras et méthodes de calcul de l'eau déterminent les résultats. L'enjeu est de maintenir des règles numériques explicites et indépendantes du comportement de l'interface.

Un moteur métier Rust réalise les calculs, React gère les interactions et SQLite conserve les recettes. L'arithmétique décimale est adaptée aux quantités exprimées en unités décimales. Le versionnement et la provenance des ingrédients sont essentiels : la fiabilité des résultats dépend des valeurs d'entrée. Les ingrédients personnalisés ne bénéficient pas d'une validation indépendante.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/saponerie/main/assets/logo/logo.svg" alt="saponerie logo" width="96" align="right">


**Données et flux:** Ingrédients, quantités, paramètres de saponification et recettes sauvegardées.

[Code source](https://github.com/guillaumeboileaupro/saponerie) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/saponerie/releases)


<img alt="Rust" src="https://img.shields.io/badge/Rust-3178C6?style=flat" /> <img alt="Tauri" src="https://img.shields.io/badge/Tauri-3178C6?style=flat" /> <img alt="React" src="https://img.shields.io/badge/React-3178C6?style=flat" /> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3178C6?style=flat" />

Calculer des recettes de savon avec un moteur numérique décimal dédié.

L'interface React délègue les calculs au moteur Rust via Tauri. L'arithmétique décimale limite les arrondis flottants dans les recettes ; SQLite assure leur stockage. Les règles de calcul liées à la sécurité restent à qualifier.

**Architecture:** React / Tauri / moteur décimal Rust / SQLite


**Données:** Ingrédients, quantités et recettes sauvegardées.

**Release:** [v0.1.2](https://github.com/guillaumeboileaupro/saponerie/releases/tag/v0.1.2) - Linux (.deb), Windows (.exe); Android v0.1.1


**Compétences:**

<img alt="Modélisation numérique" src="https://img.shields.io/badge/Mod%C3%A9lisation%20num%C3%A9rique-008080?style=flat" /> <img alt="séparation métier" src="https://img.shields.io/badge/s%C3%A9paration%20m%C3%A9tier-536878?style=flat" /> <img alt="persistance" src="https://img.shields.io/badge/persistance-536878?style=flat" /> <img alt="packaging" src="https://img.shields.io/badge/packaging-536878?style=flat" />

[Versions distribuées](https://github.com/guillaumeboileaupro/saponerie/releases)

**Langages et technologies:** Rust, rust_decimal, Tauri 2, React, TypeScript, SQLite, Playwright.

**Modèle de données et datasets:** Dataset SAP versionné, masses, pureté, surgras, méthode de calcul de l'eau, recettes et exports JSON.

**Choix d'architecture:** Moteur métier Rust pur indépendant de l'interface et du stockage ; arithmétique décimale. IPC Tauri entre React et les commandes natives SQLite. Provenance SAP et revue de sécurité restent à qualifier.

**Compétences techniques:**

<img alt="Domain modelling" src="https://img.shields.io/badge/Domain%20modelling-536878?style=flat" /> <img alt="decimal arithmetic" src="https://img.shields.io/badge/decimal%20arithmetic-A15C00?style=flat" /> <img alt="numerical validation" src="https://img.shields.io/badge/numerical%20validation-347A55?style=flat" /> <img alt="IPC" src="https://img.shields.io/badge/IPC-536878?style=flat" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3178C6?style=flat" /> <img alt="data provenance" src="https://img.shields.io/badge/data%20provenance-536878?style=flat" /> <img alt="accessibility" src="https://img.shields.io/badge/accessibility-8C477E?style=flat" /> <img alt="E2E testing" src="https://img.shields.io/badge/E2E%20testing-347A55?style=flat" /> <img alt="native packaging" src="https://img.shields.io/badge/native%20packaging-536878?style=flat" />

### control-TV

Ce projet explore une interface locale unifiée pour des téléviseurs exposant différents protocoles réseau. La découverte, l'état de connexion et les capacités des appareils doivent être traités indépendamment de la télécommande visible, car tous les appareils ne proposent pas les mêmes opérations.

L'architecture de bureau combine une interface Tauri et un bridge Python persistant. Les messages JSONL définissent une frontière explicite entre commandes natives et opérations réseau. Cette conception réutilise les bibliothèques de protocoles existantes sans intégrer leur implémentation dans le frontend. La compatibilité matérielle reste partiellement validée.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/control-TV/main/assets/logo.svg" alt="control-TV logo" width="96" align="right">


**Données et flux:** Découverte des appareils, commandes de contrôle et messages JSON-lines.

[Code source](https://github.com/guillaumeboileaupro/control-TV) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/control-TV/releases)


<img alt="Python" src="https://img.shields.io/badge/Python-3178C6?style=flat" /> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat" /> <img alt="Tauri" src="https://img.shields.io/badge/Tauri-3178C6?style=flat" /> <img alt="IPC" src="https://img.shields.io/badge/IPC-536878?style=flat" /> <img alt="Cast" src="https://img.shields.io/badge/Cast-536878?style=flat" />

Piloter localement les téléviseurs compatibles et appareils Cast ; validation matérielle partielle.

L'interface TypeScript communique via Tauri et un pont JSON-lines avec un processus Python persistant. Les transports Cast et Android TV sont séparés de l'interface ; leur prise en charge matérielle est partiellement validée.

**Architecture:** TypeScript / Tauri / pont JSON / service Python / transport Cast


**Données:** Découverte des appareils et commandes JSON-lines.

**Release:** Aucune release GitHub publiée.


**Compétences:**

<img alt="IPC" src="https://img.shields.io/badge/IPC-536878?style=flat" /> <img alt="intégration de protocoles" src="https://img.shields.io/badge/int%C3%A9gration%20de%20protocoles-536878?style=flat" /> <img alt="validation matérielle" src="https://img.shields.io/badge/validation%20mat%C3%A9rielle-347A55?style=flat" /> <img alt="diagnostic" src="https://img.shields.io/badge/diagnostic-536878?style=flat" />


---

**Langages et technologies:** Python, PyChromecast, Rust, Tauri 2, TypeScript, JSONL.

**Données et modèle:** Device discovery, device capabilities, commands, responses, connection state.

**Choix techniques:** Un bridge Python persistant gère les protocoles ; Rust transmet les requêtes JSONL de l'interface. Cast et Android TV partagent le domaine ; validation matérielle partielle.

<img alt="Network discovery" src="https://img.shields.io/badge/Network%20discovery-536878?style=flat" /> <img alt="protocol integration" src="https://img.shields.io/badge/protocol%20integration-536878?style=flat" /> <img alt="IPC" src="https://img.shields.io/badge/IPC-536878?style=flat" /> <img alt="asynchronous I/O" src="https://img.shields.io/badge/asynchronous%20I%2FO-536878?style=flat" /> <img alt="device abstraction" src="https://img.shields.io/badge/device%20abstraction-536878?style=flat" /> <img alt="desktop UI" src="https://img.shields.io/badge/desktop%20UI-8C477E?style=flat" />

## Confidentialité et sécurité

Expériences et outils pour la confidentialité personnelle.

### Password-generator

Le projet explore la génération de mots de passe à partir d'une source d'entropie audio. Les échantillons du microphone sont traités par SHA-256, puis une expansion par compteur produit des valeurs candidates. L'échantillonnage par rejet traite le biais introduit par une conversion modulo naïve vers un alphabet de caractères.

L'application C++ native combine capture ALSA, primitives OpenSSL et interface GTK. Elle illustre la distinction entre acquisition d'entropie, traitement déterministe et sélection des caractères. Ces mécanismes ne suffisent pas à établir la sécurité cryptographique : des audits indépendants de l'entropie et de l'implémentation seraient nécessaires.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Password-generator/main/mdp-logo.png" alt="Password-generator logo" width="96" align="right">


**Données et flux:** Échantillons microphone, résultats de hachage et sélection de caractères.

[Code source](https://github.com/guillaumeboileaupro/Password-generator) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/Password-generator/releases)


<img alt="C++" src="https://img.shields.io/badge/C%2B%2B-3178C6?style=flat" /> <img alt="GTK" src="https://img.shields.io/badge/GTK-536878?style=flat" /> <img alt="ALSA" src="https://img.shields.io/badge/ALSA-536878?style=flat" /> <img alt="SHA-256" src="https://img.shields.io/badge/SHA--256-536878?style=flat" />

Explorer la génération de mots de passe à partir d'entropie audio ; sans audit de sécurité indépendant.

Le pipeline expérimental capture le bruit du microphone via ALSA, le traite avec SHA-256 et utilise l'échantillonnage par rejet pour sélectionner les caractères. GTK fournit l'interface ; cela ne démontre pas la qualité cryptographique de l'entropie.

**Architecture:** GTK / acquisition ALSA / SHA-256 / échantillonnage par rejet


**Données:** Échantillons audio et résultats de hachage.

**Release:** Aucune release GitHub publiée.


**Compétences:**

<img alt="C++" src="https://img.shields.io/badge/C%2B%2B-3178C6?style=flat" /> <img alt="acquisition audio" src="https://img.shields.io/badge/acquisition%20audio-007D9B?style=flat" /> <img alt="échantillonnage ; sécurité expérimentale" src="https://img.shields.io/badge/%C3%A9chantillonnage%20%3B%20s%C3%A9curit%C3%A9%20exp%C3%A9rimentale-536878?style=flat" />

**Langages et technologies:** C++, GTK3, OpenSSL, ALSA.

**Données et modèle:** Microphone samples, entropy digest, counter, generated character sequences.

**Choix techniques:** Les échantillons audio sont hachés SHA-256 ; expansion par compteur et échantillonnage par rejet évitent le biais modulo. Aucun audit cryptographique indépendant.

<img alt="C++" src="https://img.shields.io/badge/C%2B%2B-3178C6?style=flat" /> <img alt="entropy processing" src="https://img.shields.io/badge/entropy%20processing-B74B24?style=flat" /> <img alt="hashing" src="https://img.shields.io/badge/hashing-B74B24?style=flat" /> <img alt="rejection sampling" src="https://img.shields.io/badge/rejection%20sampling-5A2582?style=flat" /> <img alt="audio capture" src="https://img.shields.io/badge/audio%20capture-007D9B?style=flat" /> <img alt="native GUI" src="https://img.shields.io/badge/native%20GUI-8C477E?style=flat" />

### privacy-broker-ops

Le projet modélise les demandes relatives à la vie privée comme un workflow administratif suivi plutôt que comme des courriers isolés. Organismes, demandes, échéances et statuts constituent un registre local. Les templates facilitent la préparation de correspondances cohérentes sans envoi automatique.

L'implémentation Python associe validation typée, persistance SQLite, ligne de commande et interface web. La séparation entre gestion des dossiers et génération des messages permet de relire les correspondances avant toute action. L'application privilégie le contrôle local des informations potentiellement sensibles.


<a href="https://github.com/guillaumeboileaupro/privacy-broker-ops">GitHub</a>


**Données et flux:** Demandes, statuts et brouillons de correspondance.

[Code source](https://github.com/guillaumeboileaupro/privacy-broker-ops) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/privacy-broker-ops/releases)


<img alt="Python" src="https://img.shields.io/badge/Python-3178C6?style=flat" /> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-3178C6?style=flat" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3178C6?style=flat" /> <img alt="Pydantic" src="https://img.shields.io/badge/Pydantic-536878?style=flat" />

Suivre localement les demandes de confidentialité et préparer des brouillons à valider.

Une CLI et un tableau de bord locaux organisent les demandes de confidentialité, leurs statuts et les brouillons. Pydantic valide les données, SQLite les conserve et Jinja2 génère les brouillons sans envoi automatique.

**Architecture:** CLI Typer / FastAPI / Pydantic / SQLite / Jinja2


**Données:** Demandes de confidentialité et brouillons.

**Release:** Aucune release GitHub publiée.


**Compétences:**

<img alt="API" src="https://img.shields.io/badge/API-536878?style=flat" /> <img alt="automatisation" src="https://img.shields.io/badge/automatisation-536878?style=flat" /> <img alt="modélisation" src="https://img.shields.io/badge/mod%C3%A9lisation-008080?style=flat" /> <img alt="confidentialité" src="https://img.shields.io/badge/confidentialit%C3%A9-536878?style=flat" />


---

**Langages et technologies:** Python 3.12, Typer, SQLite, Pydantic, Jinja2, Rich, FastAPI.

**Données et modèle:** Request records, organisations, deadlines, status, draft correspondence.

**Choix techniques:** CLI et interface web locales exploitent des données validées et des templates pour préparer et suivre les demandes ; envoi manuel.

<img alt="Data validation" src="https://img.shields.io/badge/Data%20validation-347A55?style=flat" /> <img alt="workflow modelling" src="https://img.shields.io/badge/workflow%20modelling-536878?style=flat" /> <img alt="CLI design" src="https://img.shields.io/badge/CLI%20design-536878?style=flat" /> <img alt="templating" src="https://img.shields.io/badge/templating-536878?style=flat" /> <img alt="persistence" src="https://img.shields.io/badge/persistence-536878?style=flat" /> <img alt="privacy engineering" src="https://img.shields.io/badge/privacy%20engineering-B74B24?style=flat" />

## Laboratoire de jeux

Une approche technique commune pour trois mécaniques de jeu différentes.

### Mastermind

Mastermind constitue un exercice de modélisation d'un jeu à contraintes. Chaque proposition est comparée à une combinaison cachée en tenant compte des positions exactes, des couleurs déplacées et des valeurs répétées. Le calcul du score constitue donc un problème métier distinct de l'affichage.

L'application web locale sépare état du jeu, évaluation des règles et interaction. L'API Python, la persistance SQLite et l'interface web illustrent la construction d'une petite application autour d'un domaine algorithmique défini.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Mastermind/main/static/mastermind.svg" alt="Mastermind logo" width="96" align="right">


**Données et flux:** Combinaisons secrètes, propositions et indices.

[Code source](https://github.com/guillaumeboileaupro/Mastermind) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/Mastermind/releases)


<img alt="Python" src="https://img.shields.io/badge/Python-3178C6?style=flat" /> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-3178C6?style=flat" /> <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-3178C6?style=flat" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3178C6?style=flat" />

Implémenter les règles du jeu de déduction et la persistance des parties.

**Architecture:** HTML/CSS/JS / FastAPI / SQLite / pywebview


**Données:** Combinaisons secrètes et indices.

**Release:** Aucune release GitHub publiée.


**Compétences:**

<img alt="Logique de jeu" src="https://img.shields.io/badge/Logique%20de%20jeu-536878?style=flat" /> <img alt="full-stack" src="https://img.shields.io/badge/full--stack-536878?style=flat" /> <img alt="persistance" src="https://img.shields.io/badge/persistance-536878?style=flat" /> <img alt="packaging desktop" src="https://img.shields.io/badge/packaging%20desktop-536878?style=flat" />

**Langages et technologies:** Python, FastAPI, SQLite, HTML, CSS, JavaScript, pywebview.

**Données et modèle:** Secret combinations, guesses, feedback, game state.

**Choix techniques:** Les règles sont séparées de la présentation ; le score distingue positions exactes et couleurs mal placées. API locale et webview assurent l'interaction.

<img alt="Algorithm design" src="https://img.shields.io/badge/Algorithm%20design-A15C00?style=flat" /> <img alt="state management" src="https://img.shields.io/badge/state%20management-536878?style=flat" /> <img alt="API design" src="https://img.shields.io/badge/API%20design-536878?style=flat" /> <img alt="game logic" src="https://img.shields.io/badge/game%20logic-536878?style=flat" /> <img alt="persistence" src="https://img.shields.io/badge/persistence-536878?style=flat" /> <img alt="UI" src="https://img.shields.io/badge/UI-8C477E?style=flat" />

### Connect-Four

Puissance 4 modélise un jeu à deux joueurs comme une succession de transitions sur un plateau discret. Un coup respecte la capacité des colonnes et la gravité ; la position résultante doit être examinée pour détecter les alignements horizontaux, verticaux et diagonaux. Ces règles définissent le problème algorithmique central.

L'application Python locale expose les interactions via une API et une interface web. La représentation du plateau et la validation des coups illustrent les algorithmes matriciels et la gestion d'état.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Connect-Four/main/static/puissance-4.svg" alt="Connect-Four logo" width="96" align="right">


**Données et flux:** État du plateau, coups et alignements gagnants.

[Code source](https://github.com/guillaumeboileaupro/Connect-Four) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/Connect-Four/releases)


<img alt="Python" src="https://img.shields.io/badge/Python-3178C6?style=flat" /> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-3178C6?style=flat" /> <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-3178C6?style=flat" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3178C6?style=flat" />

Implémenter les règles d'alignement à deux joueurs et une interface web/desktop commune.

**Architecture:** HTML/CSS/JS / FastAPI / SQLite / pywebview


**Données:** État du plateau et coups.

**Release:** Aucune release GitHub publiée.


**Compétences:**

<img alt="Logique de jeu" src="https://img.shields.io/badge/Logique%20de%20jeu-536878?style=flat" /> <img alt="full-stack" src="https://img.shields.io/badge/full--stack-536878?style=flat" /> <img alt="persistance" src="https://img.shields.io/badge/persistance-536878?style=flat" /> <img alt="packaging desktop" src="https://img.shields.io/badge/packaging%20desktop-536878?style=flat" />

**Langages et technologies:** Python, FastAPI, SQLite, HTML, CSS, JavaScript, pywebview.

**Données et modèle:** Board cells, players, moves, winning state.

**Choix techniques:** Transitions du plateau et détection des alignements constituent le domaine, exposé par API locale et interface web de bureau.

<img alt="Matrix algorithms" src="https://img.shields.io/badge/Matrix%20algorithms-A15C00?style=flat" /> <img alt="state transitions" src="https://img.shields.io/badge/state%20transitions-536878?style=flat" /> <img alt="rule validation" src="https://img.shields.io/badge/rule%20validation-347A55?style=flat" /> <img alt="API design" src="https://img.shields.io/badge/API%20design-536878?style=flat" /> <img alt="UI" src="https://img.shields.io/badge/UI-8C477E?style=flat" /> <img alt="testing" src="https://img.shields.io/badge/testing-347A55?style=flat" />

### Minesweeper

Le démineur repose sur une grille dont les informations de voisinage déterminent l'état visible du plateau. Le domaine implique la représentation des mines cachées, le comptage des dangers adjacents et les transitions associées à la révélation ou au marquage des cellules.

L'application Python sépare ces règles des interactions web et de la persistance locale. Elle constitue un exemple concret de modélisation spatiale discrète, de parcours de voisinage et de conception d'application à état.


<img src="https://raw.githubusercontent.com/guillaumeboileaupro/Minesweeper/main/static/demineur.svg" alt="Minesweeper logo" width="96" align="right">


**Données et flux:** Placement des mines, cases révélées, drapeaux et état de partie.

[Code source](https://github.com/guillaumeboileaupro/Minesweeper) · [Versions et téléchargements](https://github.com/guillaumeboileaupro/Minesweeper/releases)


<img alt="Python" src="https://img.shields.io/badge/Python-3178C6?style=flat" /> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-3178C6?style=flat" /> <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-3178C6?style=flat" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3178C6?style=flat" />

Implémenter l'exploration de grille, le placement des mines et les statistiques persistantes.

**Architecture:** HTML/CSS/JS / FastAPI / SQLite / pywebview


**Données:** Emplacement des mines et cases révélées.

**Release:** Aucune release GitHub publiée.


**Compétences:**

<img alt="Logique de jeu" src="https://img.shields.io/badge/Logique%20de%20jeu-536878?style=flat" /> <img alt="full-stack" src="https://img.shields.io/badge/full--stack-536878?style=flat" /> <img alt="persistance" src="https://img.shields.io/badge/persistance-536878?style=flat" /> <img alt="packaging desktop" src="https://img.shields.io/badge/packaging%20desktop-536878?style=flat" />

**Langages et technologies:** Python, FastAPI, SQLite, HTML, CSS, JavaScript, pywebview.

**Données et modèle:** Grid, mine locations, neighbour counts, revealed cells, flags.

**Choix techniques:** La logique de grille calcule les mines voisines et les transitions de révélation séparément de la présentation interactive.

<img alt="Grid algorithms" src="https://img.shields.io/badge/Grid%20algorithms-A15C00?style=flat" /> <img alt="neighbour traversal" src="https://img.shields.io/badge/neighbour%20traversal-536878?style=flat" /> <img alt="state management" src="https://img.shields.io/badge/state%20management-536878?style=flat" /> <img alt="API design" src="https://img.shields.io/badge/API%20design-536878?style=flat" /> <img alt="UI" src="https://img.shields.io/badge/UI-8C477E?style=flat" /> <img alt="testing" src="https://img.shields.io/badge/testing-347A55?style=flat" />

## Cloud personnel et architecture distribuée

### GG-Project

GG-Project explore l'architecture d'un cloud personnel auto-hébergé à travers des dépôts distincts pour le frontend, le backend, les contrats partagés et l'infrastructure. L'application réunit gestion de fichiers, accès utilisateurs, albums et autres services personnels derrière une interface commune. L'enjeu architectural est de coordonner ces capacités sans couplage excessif.

L'API NestJS porte les règles d'accès et la persistance, tandis qu'Angular fournit l'application utilisateur. Les contrats TypeScript partagés limitent les divergences d'interface. MongoDB, Redis, Docker Compose et Traefik structurent les services, avec authentification, permissions et intégrité du stockage comme préoccupations transversales. Le projet reste privé et nécessite une qualification avant publication.


<img src="assets/GG-Project-logo.svg" width="96" align="right" alt="GG-Project logo" />

<img alt="Privé" src="https://img.shields.io/badge/Priv%C3%A9-536878?style=flat" /> <img alt="Angular" src="https://img.shields.io/badge/Angular-3178C6?style=flat" /> <img alt="NestJS" src="https://img.shields.io/badge/NestJS-536878?style=flat" /> <img alt="Docker" src="https://img.shields.io/badge/Docker-3178C6?style=flat" />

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

<img alt="Full-stack architecture" src="https://img.shields.io/badge/Full--stack%20architecture-536878?style=flat" /> <img alt="REST" src="https://img.shields.io/badge/REST-536878?style=flat" /> <img alt="PWA" src="https://img.shields.io/badge/PWA-536878?style=flat" /> <img alt="access control" src="https://img.shields.io/badge/access%20control-536878?style=flat" /> <img alt="data modelling" src="https://img.shields.io/badge/data%20modelling-536878?style=flat" /> <img alt="reverse proxy" src="https://img.shields.io/badge/reverse%20proxy-536878?style=flat" /> <img alt="TLS" src="https://img.shields.io/badge/TLS-B74B24?style=flat" /> <img alt="container orchestration" src="https://img.shields.io/badge/container%20orchestration-536878?style=flat" /> <img alt="storage integrity" src="https://img.shields.io/badge/storage%20integrity-B74B24?style=flat" />

## Productivité et gestion de données

### ContactFlow

ContactFlow vise à remplacer les manipulations répétées de tableurs de contacts par un workflow local contrôlé. L'import XLSX ou CSV implique l'inspection des colonnes, la validation des enregistrements et la confirmation explicite de l'opération. Le consentement fait partie du modèle de contact plutôt que d'une simple note informelle.

L'interface Angular communique avec un backend FastAPI, tandis que SQLite et les instantanés chiffrés assurent la gestion locale des données. La séparation entre prévisualisation et persistance réduit les risques d'imports accidentels ou ambigus. La préparation des correspondances reste distincte de l'envoi effectif.


<img src="assets/ContactFlow-logo.svg" width="96" align="right" alt="ContactFlow logo" />

<img alt="Privé" src="https://img.shields.io/badge/Priv%C3%A9-536878?style=flat" /> <img alt="Angular" src="https://img.shields.io/badge/Angular-3178C6?style=flat" /> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-3178C6?style=flat" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3178C6?style=flat" />

Application locale mono-utilisateur de gestion de contacts et de préparation de communications. L'import XLSX ou CSV sépare la prévisualisation de la confirmation, valide les colonnes attendues et empêche les imports ambigus. Le stockage utilise SQLite en mémoire avec des instantanés chiffrés AES-256-GCM et une clé séparée. L'envoi via Proton webmail reste manuel.

**Architecture :** Angular / FastAPI / validation d'import / SQLite / chiffrement / Docker Compose.

**Données :** contacts, champs administratifs et consentements.

**Compétences :** <img alt="Data validation" src="https://img.shields.io/badge/Data%20validation-347A55?style=flat" /> <img alt="Encryption" src="https://img.shields.io/badge/Encryption-B74B24?style=flat" /> <img alt="CI" src="https://img.shields.io/badge/CI-536878?style=flat" />

**Publication envisagée :** recette fonctionnelle, validation sur des données synthétiques et qualification de la distribution. Projet privé.

**Langages et technologies:** Angular, TypeScript, FastAPI, Python, SQLite, Docker.

**Données et modèle:** Contact records, consent, XLSX/CSV imports, encrypted snapshots.

**Choix techniques:** Prévisualisation et validation précèdent la confirmation d'import ; persistance locale par instantanés chiffrés. Envoi manuel.

<img alt="ETL" src="https://img.shields.io/badge/ETL-536878?style=flat" /> <img alt="schema validation" src="https://img.shields.io/badge/schema%20validation-347A55?style=flat" /> <img alt="consent management" src="https://img.shields.io/badge/consent%20management-536878?style=flat" /> <img alt="encryption" src="https://img.shields.io/badge/encryption-B74B24?style=flat" /> <img alt="local persistence" src="https://img.shields.io/badge/local%20persistence-536878?style=flat" /> <img alt="API design" src="https://img.shields.io/badge/API%20design-536878?style=flat" /> <img alt="frontend" src="https://img.shields.io/badge/frontend-8C477E?style=flat" /> <img alt="integration testing" src="https://img.shields.io/badge/integration%20testing-347A55?style=flat" />

## Projets en préparation

Ces projets sont en cours de qualification ou de réorganisation. Leur code n'est pas encore accessible publiquement.

| Projet | Objectif | Travail avant publication |
|---|---|---|
| Gravitational Waves | Bibliothèques de recherche : inférence SGWB, cosmologie, populations astrophysiques, instrumentation LISA et Einstein Telescope | Audit scientifique, refactorisation, tests et reproductibilité |
| CATpyLISA | Traitement de catalogues astrophysiques pour LISA | Qualification indépendante et documentation |
