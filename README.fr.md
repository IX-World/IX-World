<h1 align="center">Idriss Saadallah</h1>
<p align="center"><strong>AI Scientist &amp; Engineer</strong><br>
Reconnaissance de manuscrits · Génération augmentée par recherche (RAG) · CI/CD multi-agents</p>
<p align="center">
  <a href="https://github.com/IX-World/IX-World/blob/main/README.md">English</a> ·
  <a href="https://scholar.google.com/citations?user=pTz-PlsAAAAJ">Google Scholar</a> ·
  <a href="https://huggingface.co/datasets/IntelligenceResearchLab/Hausa">Hugging Face</a> ·
  <a href="https://linguistics.apex.bzh/">Studio Ajami</a>
</p>

Je développe des outils de reconnaissance de manuscrits pour des langues peu dotées en ressources numériques. J’étudie aussi l’effet du [découpage des documents](https://ceur-ws.org/Vol-3923/Paper_5.pdf) sur la recherche d’information dans les systèmes RAG. En ingénierie, je conçois des workflows CI/CD où les décisions de plusieurs agents peuvent être examinées étape par étape.

## Projets à découvrir

### [Agentic CI/CD Orchestrator](https://github.com/IX-World/Agentic-CICD-Orchestrator)

[![Tests des règles de normalisation](https://github.com/IX-World/Agentic-CICD-Orchestrator/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/IX-World/Agentic-CICD-Orchestrator/actions/workflows/ci.yml)

J’ai conçu un **outil de revue documentaire multi-agents** autour de deux pièces fictives, une lettre de sortie d’hôpital et un contrat de sous-traitance de données de santé. Le lecteur et le relecteur utilisent le même modèle de langue local. Tous deux ont cité une clause de conservation pour justifier une autre obligation. Les règles ont signalé ce passage pour revue par un avocat. La démo montre les preuves, les erreurs, le temps et le coût de chaque appel.

**[▶ Comparer les deux essais de la V2](https://ix-world.github.io/Agentic-CICD-Orchestrator/)** · [Code source](https://github.com/IX-World/Agentic-CICD-Orchestrator/tree/main/harness) · [Inférence CPU](https://github.com/IX-World/Agentic-CICD-Orchestrator/actions/runs/49319091303) · [V1 et correction de règles](https://ix-world.github.io/Agentic-CICD-Orchestrator/v1.html)

### [OCR de manuscrits haoussa en ajami](https://github.com/IX-World/OCR-AJAMI-Hausa)

[![Tests OCR](https://github.com/IX-World/OCR-AJAMI-Hausa/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/IX-World/OCR-AJAMI-Hausa/actions/workflows/tests.yml)
[![DOI Zenodo du code V12](https://zenodo.org/badge/DOI/10.5281/zenodo.25163095.svg)](https://doi.org/10.5281/zenodo.25163095)
[![OpenSSF Best Practices Silver](https://www.bestpractices.dev/projects/18114/badge)](https://www.bestpractices.dev/en/projects/18114/silver)
[![OpenSSF Baseline Level 3](https://www.bestpractices.dev/projects/18114/baseline)](https://www.bestpractices.dev/en/projects/18114/baseline-3)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/IX-World/OCR-AJAMI-Hausa/badge)](https://scorecard.dev/viewer/?uri=github.com/IX-World/OCR-AJAMI-Hausa)

Je développe et évalue des modèles qui transcrivent en alphabet latin des manuscrits haoussa rédigés en ajami, une écriture dérivée de l’arabe. En octobre 2026, nous avons regroupé **5 573 images** selon leur manuscrit d’origine pour tester les modèles sur des sources qu’ils n’avaient jamais vues.

Sur le même lot de 401 images de test, V12 a commis **130 erreurs de caractères de moins** que V10, mais seulement **deux erreurs de mots de moins**. Une relecture humaine reste indispensable.

[Corpus](https://huggingface.co/datasets/IntelligenceResearchLab/Hausa) · [Poids et résultats V12](https://github.com/IX-World/OCR-AJAMI-Hausa/releases/tag/v12-hausa-all-grouped-20261018) · [Journal de recherche](https://linguistics.apex.bzh/recherche)

<details>
<summary>Consulter le protocole et les contributions techniques</summary>

- **Évaluation.** La [répartition par manuscrit](https://github.com/IX-World/OCR-AJAMI-Hausa/blob/main/README_HAUSA_GROUPED_20261016.md) comprend 4 972 images d’entraînement, 200 de validation et 401 de test. La [comparaison V9 à V12](https://github.com/IX-World/OCR-AJAMI-Hausa/blob/main/models/v12_all_grouped_20261018/COMPARISON.md) donne pour V12 un taux d’erreur de **33,54 % par caractère** et de **79,68 % par mot**.
- **Tests.** J’ai [automatisé les tests sur CPU](https://github.com/IX-World/OCR-AJAMI-Hausa/pull/3) avec un [exemple OCR synthétique](https://github.com/IX-World/OCR-AJAMI-Hausa/actions/runs/49137294851). Lors de [l’exécution du 13 décembre 2026 sur main](https://github.com/IX-World/OCR-AJAMI-Hausa/actions/runs/49179473256), **101 tests ont réussi** avec **85,14 % de couverture du code**.
- **Reproductibilité.** Les [versions publiées](https://github.com/IX-World/OCR-AJAMI-Hausa/releases) incluent le [bilan V13](https://github.com/IX-World/OCR-AJAMI-Hausa/releases/tag/v13-hausa-all-grouped-20261018), qui documente la baisse de performance observée face à V10 et V12. [Studio Ajami](https://linguistics.apex.bzh/) facilite la transcription et la relecture collaboratives.

</details>

## Publications sélectionnées

- **[Reading Between Scripts: Direct Cross-Script Recognition and Error Analysis of Hausa Ajami Manuscripts](https://openreview.net/forum?id=v3tQ0MlN0o)**<br>
  **Idriss Saadallah** et Samy Ouzerrout · [Article accepté à AfriLang AI 2026](https://afrilangai.github.io/accepted-papers/)
- **[Réhabiliter l’écriture Ajami : un levier technologique pour l’alphabétisation en Afrique](https://aclanthology.org/2025.jeptalnrecital-recital.14/)**<br>
  Samy Ouzerrout et **Idriss Saadallah** · RECITAL 2025 · Présentation du corpus multilingue AjamiXTranslit
- **[Health Misinformation Detection: A Chunking Strategy Integrated to Retrieval-Augmented Generation](https://ceur-ws.org/Vol-3923/Paper_5.pdf)**<br>
  Walid Taib, **Idriss Saadallah** et coll. · AIxPAC 2024 · Actes CEUR-WS, 2025

## Mes contributions à d’autres projets

Je prépare les jeux de données, crée des prototypes de modèles et analyse leurs erreurs. J’intègre ces modèles dans des applications, coordonne les agents en CI/CD et documente les choix techniques pour que d’autres ingénieurs puissent reproduire les résultats.

`Python` · `PyTorch` · `Hugging Face` · `JavaScript` · `Node.js` · `GitHub Actions`

[Activité](https://github.com/IX-World?tab=overview#js-contribution-activity-description) · [PR publiques fusionnées](https://github.com/search?q=author%3AIX-World%20is%3Apr%20is%3Apublic%20is%3Amerged&type=pullrequests) · [Issues publiques](https://github.com/search?q=author%3AIX-World%20is%3Aissue%20is%3Apublic&type=issues) · [Badges GitHub](https://github.com/IX-World?tab=achievements)
