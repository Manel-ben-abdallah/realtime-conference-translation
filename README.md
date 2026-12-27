# AI Translation — real-time conference translation

![Python](https://img.shields.io/badge/-Python-3b5bdb?style=flat) ![PyTorch](https://img.shields.io/badge/-PyTorch-3b5bdb?style=flat) ![Whisper](https://img.shields.io/badge/-Whisper-3b5bdb?style=flat) ![SaT](https://img.shields.io/badge/-SaT-3b5bdb?style=flat) ![Demucs](https://img.shields.io/badge/-Demucs-3b5bdb?style=flat) ![DeepFilterNet](https://img.shields.io/badge/-DeepFilterNet-3b5bdb?style=flat)

🇬🇧 English · [🇫🇷 Version française](#-version-française)

**Context** — Company project, 2026

Live transcription and translation of conferences: streaming sentence segmentation, linguistic validation of translations and audio denoising.

> **Confidentiality note** — this project was carried out for a company. The source code, data and internal screenshots belong to the company and are not published. This repository documents the problem, the architecture, my contribution and the results.

### Problem
Live captions are only useful if the transcription is accurate in noisy rooms and sentences are cut at the right place, in real time.

### Architecture
![architecture](docs/architecture.svg?v=43ff6ef7)

`Microphone` → `Denoising (spectral gating / Demucs / DeepFilterNet, RMS, VAD)` → `ASR: Whisper` → `SaT streaming segmentation` → `Machine translation` → `Live captions`

### My contribution
- Audio denoising study: compared spectral gating, Demucs and DeepFilterNet, with RMS normalisation and VAD (ablation study)
- Choice of backup models — model evaluation: comparison of 15 translation models, testing and benchmarking
- Sentence segmentation with SaT (Segment Any Text) in streaming: fewer wrong sentence cuts, better boundary detection and shorter caption delay — balancing response time and linguistic quality
- Validation of AI transcriptions and translations against the speeches actually given: consistency between speech, live captions and displayed translations; translation errors, loss of meaning and context issues (German → English and French)
- Specialised terminology checks for scientific and industrial talks using conference abstracts and reference documents; terminology resources prepared for each session
- QA before a live international event: ASR result analysis, end-to-end tests of parallel conference rooms, automated web test campaign (Playwright)
- Remote monitoring prototype that pinpoints live the cause of an incident (microphone, audio, network, AI pipeline)

### Results
- **Word error rate cut from 23 % to 9.9 % with audio denoising**
- **Room isolation validated end-to-end: no caption leaked between 3 parallel rooms**
- **About 310 automated checks across 11 browser / device configurations**

### Tech stack
`Python` · `PyTorch` · `Whisper` · `SaT` · `Demucs` · `DeepFilterNet` · `VAD` · `Flask` · `Playwright`

---

## 🇫🇷 Version française

### AI Translation — traduction de conférences en temps réel

**Contexte** — Projet d'entreprise, 2026

Transcription et traduction en direct de conférences : segmentation des phrases en streaming, validation linguistique des traductions et débruitage audio.

> **Confidentialité** — projet réalisé en entreprise. Le code source, les données et les captures internes appartiennent à l'entreprise et ne sont pas publiés. Ce dépôt présente le problème, l'architecture, ma contribution et les résultats.

### Problème
Des sous-titres en direct ne sont utiles que si la transcription reste juste dans une salle bruyante et si les phrases sont coupées au bon endroit, en temps réel.

### Architecture
![architecture](docs/architecture.svg?v=43ff6ef7)

`Microphone` → `Denoising (spectral gating / Demucs / DeepFilterNet, RMS, VAD)` → `ASR: Whisper` → `SaT streaming segmentation` → `Machine translation` → `Live captions`

### Ma contribution
- Étude du débruitage audio : comparaison spectral gating, Demucs et DeepFilterNet, avec normalisation RMS et VAD (étude d'ablation)
- Choix des modèles de secours (backup) — évaluation de modèles : comparatif de 15 modèles de traduction, tests et comparaison
- Segmentation des phrases avec SaT (Segment Any Text) en streaming : moins de coupures incorrectes, meilleure détection des limites de phrases et délai d'affichage réduit — équilibre entre rapidité et qualité linguistique
- Validation des transcriptions et traductions IA par rapport aux discours réellement prononcés : cohérence entre discours, sous-titres et traductions affichées ; erreurs de traduction, pertes de sens et problèmes de contexte (allemand → anglais et français)
- Vérification de la terminologie spécialisée des conférences scientifiques et industrielles à l'aide des abstracts et documents de référence ; ressources terminologiques préparées pour chaque session
- QA avant un événement international en direct : analyse des résultats ASR, tests de bout en bout de salles de conférence en parallèle, campagne de tests web automatisés (Playwright)
- Prototype de monitoring à distance identifiant en direct l'origine d'un incident (micro, son, réseau, pipeline IA)

### Résultats
- **Taux d'erreur de transcription (WER) réduit de 23 % à 9,9 % grâce au débruitage**
- **Isolation des salles validée de bout en bout : aucun sous-titre n'a fui entre 3 salles en parallèle**
- **Environ 310 vérifications automatisées sur 11 configurations navigateur / appareil**

### Technologies
`Python` · `PyTorch` · `Whisper` · `SaT` · `Demucs` · `DeepFilterNet` · `VAD` · `Flask` · `Playwright`

---

**Manel BEN ABDALLAH** · [LinkedIn](https://www.linkedin.com/in/manel-ben-abdallah) · manelbenabdallah.pro@gmail.com
