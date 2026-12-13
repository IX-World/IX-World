<h1 align="center">IX-World</h1>
<p align="center"><strong>OCR de manuscrits · Corpus annotés · Langues africaines</strong></p>
<p align="center">
  <a href="https://github.com/IX-World/OCR-AJAMI-Hausa"><img alt="Dépôt OCR AJAMI Hausa" src="https://img.shields.io/badge/D%C3%A9p%C3%B4t%20OCR-155E75?style=for-the-badge"></a>
  <a href="https://huggingface.co/datasets/IntelligenceResearchLab/Hausa"><img alt="Corpus haoussa sur Hugging Face" src="https://img.shields.io/badge/Corpus%20haoussa-8A4B16?style=for-the-badge"></a>
  <a href="https://linguistics.apex.bzh/"><img alt="Studio Ajami" src="https://img.shields.io/badge/Studio%20Ajami-176746?style=for-the-badge"></a>
</p>

## 🔎 Axe de recherche

Comment passer d’une image de manuscrit haoussa en écriture ajami à une transcription latine vérifiable ? Le travail relie la constitution du corpus, la relecture des transcriptions et l’évaluation de la reconnaissance sur des manuscrits distincts.

| Images valides | Répartition expérimentale | Articles |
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

## 📂 Projets et ressources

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

## 📚 Articles

- **RECITAL 2025** · Samy Ouzerrout et Idriss Saadallah. [Réhabiliter l’écriture Ajami : un levier technologique pour l’alphabétisation en Afrique](https://aclanthology.org/2025.jeptalnrecital-recital.14/). Présentation du corpus multilingue AjamiXTranslit.
- **AfriLang AI 2026** · Idriss Saadallah et Samy Ouzerrout. [Reading Between Scripts: Direct Cross-Script Recognition and Error Analysis of Hausa Ajami Manuscripts](https://openreview.net/forum?id=v3tQ0MlN0o). Analyse de la reconnaissance des manuscrits haoussa. [Liste officielle des articles acceptés](https://afrilangai.github.io/accepted-papers/).

## 🧰 Outils

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-24567D?style=for-the-badge">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-AB3D2F?style=for-the-badge">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-755718?style=for-the-badge">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-376A37?style=for-the-badge">
  <img alt="Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-774B18?style=for-the-badge">
</p>

## 📊 Activité GitHub

[Calendrier des contributions](https://github.com/IX-World?tab=overview) · [Dépôts publics](https://github.com/IX-World?tab=repositories) · [Badges GitHub](https://github.com/IX-World?tab=achievements)
