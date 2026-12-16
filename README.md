<h1 align="center">Idriss Saadallah</h1>
<p align="center"><strong>AI Scientist &amp; Engineer</strong><br>
Handwriting recognition · Retrieval-augmented generation (RAG) · Multi-agent CI/CD</p>
<p align="center">
  <a href="https://github.com/IX-World/IX-World/blob/main/README.fr.md">Français</a> ·
  <a href="https://scholar.google.com/citations?user=pTz-PlsAAAAJ">Google Scholar</a> ·
  <a href="https://huggingface.co/datasets/IntelligenceResearchLab/Hausa">Hugging Face</a> ·
  <a href="https://linguistics.apex.bzh/">Studio Ajami</a>
</p>

I build tools to read handwritten manuscripts in low-resource languages. I also study how [splitting documents into passages](https://ceur-ws.org/Vol-3923/Paper_5.pdf) affects retrieval in RAG systems. My engineering work focuses on coordinating agents in CI/CD and making their decisions easy to review.

## Featured projects

### [Agentic CI/CD Orchestrator](https://github.com/IX-World/Agentic-CICD-Orchestrator)

[![Policy CI](https://github.com/IX-World/Agentic-CICD-Orchestrator/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/IX-World/Agentic-CICD-Orchestrator/actions/workflows/ci.yml)

I built a **document review harness** for two synthetic cases, a French hospital discharge letter and a health data processing agreement. A reader and a critic use the same local language model. In one run, both cited a retention clause for the wrong obligation. The rules flagged the citation for a lawyer to check. The demo shows the evidence, errors, latency and cost of each call.

**[▶ Compare the two V2 runs](https://ix-world.github.io/Agentic-CICD-Orchestrator/)** · [Source code](https://github.com/IX-World/Agentic-CICD-Orchestrator/tree/main/harness) · [CPU inference](https://github.com/IX-World/Agentic-CICD-Orchestrator/actions/runs/49319091303) · [V1 policy repair](https://ix-world.github.io/Agentic-CICD-Orchestrator/v1.html)

### [Hausa Ajami OCR](https://github.com/IX-World/OCR-AJAMI-Hausa)

[![OCR tests](https://github.com/IX-World/OCR-AJAMI-Hausa/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/IX-World/OCR-AJAMI-Hausa/actions/workflows/tests.yml)
[![Zenodo DOI for the V12 code](https://zenodo.org/badge/DOI/10.5281/zenodo.25163095.svg)](https://doi.org/10.5281/zenodo.25163095)
[![OpenSSF Best Practices Silver](https://www.bestpractices.dev/projects/18114/badge)](https://www.bestpractices.dev/en/projects/18114/silver)
[![OpenSSF Baseline Level 2](https://www.bestpractices.dev/projects/18114/baseline)](https://www.bestpractices.dev/en/projects/18114/baseline-2)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/IX-World/OCR-AJAMI-Hausa/badge)](https://scorecard.dev/viewer/?uri=github.com/IX-World/OCR-AJAMI-Hausa)

I develop and evaluate models that read handwritten Hausa in Ajami, an Arabic-based script, and transcribe it into Latin letters. Our October 2026 experiment grouped **5,573 images by manuscript** to test how well the models read previously unseen sources.

On the same 401 test images, V12 made **130 fewer character errors** than V10, yet only **two fewer word errors**. Transcriptions still require human review.

[Dataset](https://huggingface.co/datasets/IntelligenceResearchLab/Hausa) · [V12 weights and results](https://github.com/IX-World/OCR-AJAMI-Hausa/releases/tag/v12-hausa-all-grouped-20261018) · [Research journal](https://linguistics.apex.bzh/recherche)

<details>
<summary>Explore the experiment and the engineering work</summary>

- **Evaluation.** The [manuscript split](https://github.com/IX-World/OCR-AJAMI-Hausa/blob/main/README_HAUSA_GROUPED_20261016.md) used 4,972 images for training, 200 for validation and 401 for testing. The [V9–V12 comparison](https://github.com/IX-World/OCR-AJAMI-Hausa/blob/main/models/v12_all_grouped_20261018/COMPARISON.md) reports a **33.54% character error rate** and a **79.68% word error rate** for V12.
- **Tests.** I [introduced automated CPU tests](https://github.com/IX-World/OCR-AJAMI-Hausa/pull/3) with a [synthetic OCR example](https://github.com/IX-World/OCR-AJAMI-Hausa/actions/runs/49137294851). The [13 December 2026 run on main](https://github.com/IX-World/OCR-AJAMI-Hausa/actions/runs/49179473256) passed **101 tests** with **85.14% code coverage**.
- **Reproducibility.** The [release archive](https://github.com/IX-World/OCR-AJAMI-Hausa/releases) includes [V13](https://github.com/IX-World/OCR-AJAMI-Hausa/releases/tag/v13-hausa-all-grouped-20261018), which documents a drop in performance relative to V10 and V12. [Studio Ajami](https://linguistics.apex.bzh/) supports collaborative transcription and review.

</details>

## Selected publications

- **[Reading Between Scripts: Direct Cross-Script Recognition and Error Analysis of Hausa Ajami Manuscripts](https://openreview.net/forum?id=v3tQ0MlN0o)**<br>
  **Idriss Saadallah** and Samy Ouzerrout · [Accepted at AfriLang AI 2026](https://afrilangai.github.io/accepted-papers/)
- **[Réhabiliter l’écriture Ajami : un levier technologique pour l’alphabétisation en Afrique](https://aclanthology.org/2025.jeptalnrecital-recital.14/)**<br>
  Samy Ouzerrout and **Idriss Saadallah** · RECITAL 2025 · Introducing the multilingual AjamiXTranslit corpus
- **[Health Misinformation Detection: A Chunking Strategy Integrated to Retrieval-Augmented Generation](https://ceur-ws.org/Vol-3923/Paper_5.pdf)**<br>
  Walid Taib, **Idriss Saadallah** et al. · AIxPAC 2024 · CEUR Workshop Proceedings, 2025

## How I contribute across projects

I prepare datasets, prototype models and analyze errors. I integrate those models into applications, coordinate agents in CI/CD and document design decisions so other engineers can reproduce the results.

`Python` · `PyTorch` · `Hugging Face` · `JavaScript` · `Node.js` · `GitHub Actions`

[Activity](https://github.com/IX-World?tab=overview#js-contribution-activity-description) · [Merged public PRs](https://github.com/search?q=author%3AIX-World%20is%3Apr%20is%3Apublic%20is%3Amerged&type=pullrequests) · [Public issues](https://github.com/search?q=author%3AIX-World%20is%3Aissue%20is%3Apublic&type=issues) · [GitHub achievements](https://github.com/IX-World?tab=achievements)
