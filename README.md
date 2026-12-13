<h1 align="center">Idriss Saadallah</h1>
<p align="center"><strong>AI Scientist &amp; Engineer · Recherche appliquée · Ingénierie logicielle et orchestration d’agents</strong></p>
<p align="center">
  <a href="https://scholar.google.com/citations?user=pTz-PlsAAAAJ"><img alt="Profil Google Scholar d’Idriss Saadallah" src="https://img.shields.io/badge/Google%20Scholar-315EAF?style=for-the-badge"></a>
  <a href="https://github.com/IX-World/OCR-AJAMI-Hausa"><img alt="Dépôt OCR AJAMI Hausa" src="https://img.shields.io/badge/D%C3%A9p%C3%B4t%20OCR-155E75?style=for-the-badge"></a>
  <a href="https://huggingface.co/datasets/IntelligenceResearchLab/Hausa"><img alt="Corpus haoussa sur Hugging Face" src="https://img.shields.io/badge/Corpus%20haoussa-8A4B16?style=for-the-badge"></a>
  <a href="https://linguistics.apex.bzh/"><img alt="Studio Ajami" src="https://img.shields.io/badge/Studio%20Ajami-176746?style=for-the-badge"></a>
</p>
<p align="center">
  <a href="https://github.com/IX-World/OCR-AJAMI-Hausa/actions/workflows/tests.yml"><img alt="Tests OCR sur la branche principale" src="https://github.com/IX-World/OCR-AJAMI-Hausa/actions/workflows/tests.yml/badge.svg?branch=main"></a>
  <a href="https://doi.org/10.5281/zenodo.25163095"><img alt="DOI Zenodo du code OCR V12" src="https://zenodo.org/badge/DOI/10.5281/zenodo.25163095.svg"></a>
  <a href="https://www.bestpractices.dev/en/projects/18114/silver"><img alt="OpenSSF Best Practices Silver" src="https://www.bestpractices.dev/projects/18114/badge"></a>
  <a href="https://scorecard.dev/viewer/?uri=github.com/IX-World/OCR-AJAMI-Hausa"><img alt="OpenSSF Scorecard" src="https://api.scorecard.dev/projects/github.com/IX-World/OCR-AJAMI-Hausa/badge"></a>
</p>

## 🧭 Domaines de travail

Je conçois, évalue et implémente des systèmes d’intelligence artificielle. Mes travaux publics couvrent la reconnaissance de manuscrits, la génération augmentée par recherche (RAG) et les outils qui rendent ces expériences vérifiables.

| Domaine | Exemple public |
| --- | --- |
| **Développement logiciel** | [Studio Ajami](https://linguistics.apex.bzh/) pour la transcription et la relecture collaborative. |
| **Données et IA appliquée** | [OCR de manuscrits haoussa](https://github.com/IX-World/OCR-AJAMI-Hausa/releases) et [recherche documentaire pour le RAG](https://ceur-ws.org/Vol-3923/Paper_5.pdf). |
| **Recherche reproductible** | [Protocole par manuscrit](https://github.com/IX-World/OCR-AJAMI-Hausa/blob/main/README_HAUSA_GROUPED_20261016.md) et [tests automatisés sur CPU](https://github.com/IX-World/OCR-AJAMI-Hausa/actions/workflows/tests.yml). |

## 🔎 Projet présenté · Ajami

Comment passer d’une image de manuscrit haoussa en écriture ajami à une transcription latine vérifiable ? Le travail relie la constitution du corpus, la relecture des transcriptions et l’évaluation de la reconnaissance sur des manuscrits distincts.

| Images valides | Répartition expérimentale | Articles Ajami |
| :---: | :---: | :---: |
| **5 573** | **4 972 / 200 / 401** | **2** |
| Campagne d’octobre 2026 | Entraînement / validation / test | RECITAL 2025 et AfriLang AI 2026 |

[Voir le protocole d’évaluation par manuscrit](https://github.com/IX-World/OCR-AJAMI-Hausa/blob/main/README_HAUSA_GROUPED_20261016.md)

```mermaid
flowchart LR
    Corpus["Corpus"] --> Annotation["Annotation"]
    Annotation --> OCR["Reconnaissance"]
    OCR --> Evaluation["Évaluation"]
```

### Ressources publiques

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/IX-World/OCR-AJAMI-Hausa">OCR AJAMI Hausa</a></strong><br>
      Code, configurations et résultats d’expériences sur les manuscrits haoussa.<br>
      <a href="https://github.com/IX-World/OCR-AJAMI-Hausa/releases/tag/v12-hausa-all-grouped-20261018">Poids et résultats V12</a>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://huggingface.co/datasets/IntelligenceResearchLab/Hausa">Corpus haoussa</a></strong><br>
      Images de manuscrits et transcriptions associées, consultables sur Hugging Face.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://linguistics.apex.bzh/">Studio Ajami</a></strong><br>
      Interface d’annotation et de relecture collaborative.
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://linguistics.apex.bzh/recherche">Journal de recherche</a></strong><br>
      Du corpus multilingue AjamiXTranslit à la reconnaissance des manuscrits haoussa.
    </td>
  </tr>
</table>

<details>
<summary>Lire les résultats V12</summary>

Sur les **401 images** du test expérimental, V12 mesure **33,54 % d’erreur par caractère** et **79,68 % par mot**. Les sorties du modèle demandent une vérification humaine. La [release V12](https://github.com/IX-World/OCR-AJAMI-Hausa/releases/tag/v12-hausa-all-grouped-20261018) donne accès aux métriques, aux courbes et aux poids.

</details>

## 🔍 Recherche d’information et RAG

Travail collectif sur l’effet du découpage de documents dans un système de génération augmentée par recherche pour la détection de la désinformation en santé. [Étude AIxPAC](https://ceur-ws.org/Vol-3923/Paper_5.pdf).

## 🛠️ Contributions techniques publiques

- **Automatisation des tests.** [PR d’intégration de la CI](https://github.com/IX-World/OCR-AJAMI-Hausa/pull/3) et [exécution de référence sur `main`](https://github.com/IX-World/OCR-AJAMI-Hausa/actions/runs/49137294851) avec 50 tests unitaires et un parcours OCR sur des images synthétiques.
- **Évaluation expérimentale.** [Comparaison V9 à V12 sur la même partition](https://github.com/IX-World/OCR-AJAMI-Hausa/blob/main/models/v12_all_grouped_20261018/COMPARISON.md), avec résultats par caractère et par mot, limites de généralisation et métriques détaillées.
- **Documentation des résultats.** [Versions et rapports publics](https://github.com/IX-World/OCR-AJAMI-Hausa/releases), dont le [bilan V13](https://github.com/IX-World/OCR-AJAMI-Hausa/releases/tag/v13-hausa-all-grouped-20261018) qui documente la baisse de performance observée face à V10 et V12.

## 🤝 Contributions à d’autres projets GitHub

Sur d’autres projets GitHub, j’interviens comme **AI Scientist & Engineer**. Mon rôle est de transformer un besoin en solution testable, de la conception à l’implémentation et à la validation.

- **IA appliquée.** Je prépare les données, prototype des approches et compare leurs résultats par l’évaluation de modèles et l’analyse d’erreurs.
- **Ingénierie logicielle.** J’intègre ces approches dans des applications, j’automatise les tests et je documente les choix techniques. Les issues et les pull requests facilitent le suivi des changements et la reprise du code.

- **Workflows agentiques et CI/CD.** J’ai mis en place des pipelines CI/CD qui font intervenir plusieurs agents aux rôles distincts. J’en coordonne les tâches et l’ordre d’exécution au sein du pipeline.

## 📚 Publications sélectionnées

- **AfriLang AI 2026, article accepté** · **Idriss Saadallah** et Samy Ouzerrout. [Reading Between Scripts: Direct Cross-Script Recognition and Error Analysis of Hausa Ajami Manuscripts](https://openreview.net/forum?id=v3tQ0MlN0o). Analyse de la reconnaissance des manuscrits haoussa. [Liste officielle des articles acceptés](https://afrilangai.github.io/accepted-papers/).
- **RECITAL 2025** · Samy Ouzerrout et **Idriss Saadallah**. [Réhabiliter l’écriture Ajami : un levier technologique pour l’alphabétisation en Afrique](https://aclanthology.org/2025.jeptalnrecital-recital.14/). Présentation du corpus multilingue AjamiXTranslit.
- **AIxPAC 2024, actes CEUR-WS 2025** · Walid Taib, **Idriss Saadallah** et coll. [Health Misinformation Detection: A Chunking Strategy Integrated to Retrieval-Augmented Generation](https://ceur-ws.org/Vol-3923/Paper_5.pdf). Article court sur le découpage des documents en RAG.

[Publications sur Google Scholar](https://scholar.google.com/citations?user=pTz-PlsAAAAJ)


## 🧰 Outils

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-24567D?style=for-the-badge">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-AB3D2F?style=for-the-badge">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-755718?style=for-the-badge">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-376A37?style=for-the-badge">
  <img alt="Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-774B18?style=for-the-badge">
</p>

## 📊 Activité GitHub

[Calendrier et aperçu d’activité](https://github.com/IX-World?tab=overview#js-contribution-activity-description) · [PR publiques fusionnées](https://github.com/search?q=author%3AIX-World%20is%3Apr%20is%3Apublic%20is%3Amerged&type=pullrequests) · [Issues publiques](https://github.com/search?q=author%3AIX-World%20is%3Aissue%20is%3Apublic&type=issues) · [Badges GitHub](https://github.com/IX-World?tab=achievements)
