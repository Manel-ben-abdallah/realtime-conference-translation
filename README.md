# AI Translation — real-time conference translation

![Python](https://img.shields.io/badge/-Python-3b5bdb?style=flat) ![PyTorch](https://img.shields.io/badge/-PyTorch-3b5bdb?style=flat) ![Whisper](https://img.shields.io/badge/-Whisper-3b5bdb?style=flat) ![SaT](https://img.shields.io/badge/-SaT-3b5bdb?style=flat) ![Demucs](https://img.shields.io/badge/-Demucs-3b5bdb?style=flat) ![DeepFilterNet](https://img.shields.io/badge/-DeepFilterNet-3b5bdb?style=flat)

🇬🇧 English · [🇫🇷 Version française](#-version-française)

**Context** — Company project, 2026

Live speech-to-text and translation for conferences: streaming sentence segmentation, Whisper and audio denoising.

> **Confidentiality note** — this project was carried out for a company. The source code, data and internal screenshots belong to the company and are not published. This repository documents the problem, the architecture, my contribution and the results.

### Problem
Live captions are only useful if the transcription is accurate in noisy rooms and sentences are cut at the right place, in real time.

### Architecture
![architecture](docs/architecture.svg?v=06801c7d)

`Microphone` → `Denoising (spectral gating / Demucs / DeepFilterNet, RMS, VAD)` → `ASR: fine-tuned Whisper` → `SaT streaming segmentation` → `Machine translation` → `Live captions`

### My contribution
- Integrated SaT streaming sentence segmentation
- Fine-tuned Whisper; evaluated Hy-MT2-7B and Omni ASR
- Audio denoising study: compared spectral gating, Demucs and DeepFilterNet, with RMS normalisation and VAD (ablation study)
- Remote monitoring prototype that pinpoints live the cause of an incident (microphone, audio, network, AI pipeline)

### Results
- **Word error rate cut from 23 % to 9.9 % with audio denoising**

### Tech stack
`Python` · `PyTorch` · `Whisper` · `SaT` · `Demucs` · `DeepFilterNet` · `VAD` · `Flask`

---

## 🇫🇷 Version française

### AI Translation — traduction de conférences en temps réel

**Contexte** — Projet d'entreprise, 2026

Transcription et traduction en direct de conférences : segmentation des phrases en streaming, Whisper et débruitage audio.

> **Confidentialité** — projet réalisé en entreprise. Le code source, les données et les captures internes appartiennent à l'entreprise et ne sont pas publiés. Ce dépôt présente le problème, l'architecture, ma contribution et les résultats.

### Problème
Des sous-titres en direct ne sont utiles que si la transcription reste juste dans une salle bruyante et si les phrases sont coupées au bon endroit, en temps réel.

### Architecture
![architecture](docs/architecture.svg?v=06801c7d)

`Microphone` → `Denoising (spectral gating / Demucs / DeepFilterNet, RMS, VAD)` → `ASR: fine-tuned Whisper` → `SaT streaming segmentation` → `Machine translation` → `Live captions`

### Ma contribution
- Intégration de la segmentation des phrases en streaming avec SaT
- Fine-tuning de Whisper ; évaluation de Hy-MT2-7B et d'Omni ASR
- Étude du débruitage audio : comparaison spectral gating, Demucs et DeepFilterNet, avec normalisation RMS et VAD (étude d'ablation)
- Prototype de monitoring à distance identifiant en direct l'origine d'un incident (micro, son, réseau, pipeline IA)

### Résultats
- **Taux d'erreur de transcription (WER) réduit de 23 % à 9,9 % grâce au débruitage**

### Technologies
`Python` · `PyTorch` · `Whisper` · `SaT` · `Demucs` · `DeepFilterNet` · `VAD` · `Flask`

---

**Manel BEN ABDALLAH** · [LinkedIn](https://www.linkedin.com/in/manel-ben-abdallah) · manelbenabdallah.pro@gmail.com
