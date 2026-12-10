# HelmetGuard AI — Datasets

## Projet académique — ENSA Marrakech

Ce dépôt rassemble les données utilisées pour
le développement et l'évaluation de HelmetGuard AI.

## EdgeVision

Dataset original de 2392 images.
Utilisé pour l'entraînement du modèle V4.0.

Auteurs : Kandarp Gajjar et al.
Licence : CC BY 4.0
Source : https://doi.org/10.17632/j82bnw7gsr.1

## RideSafe-400

Dataset de vidéos annotées pour la détection
des infractions liées au port du casque.

Notre projet utilise une partie de ce dataset,
avec conversion des annotations XML vers YOLO.

Licence : CC BY-NC-SA
Source : https://huggingface.co/datasets/DeepBug/RideSafe-400

## Classes du modèle

- 0 : BikeWithRider
- 1 : NoHelmet
- 2 : Helmet

## Téléchargement

Les archives seront disponibles dans GitHub Releases.

## Reconstruction de RideSafe

cat RideSafe-Videos.zip.part-* > RideSafe-Videos.zip

## Limites de reproductibilité

Les données sources et les versions prétraitées
sont disponibles localement. Le dataset combiné exact
utilisé pour V4.1 reste à récupérer depuis Colab ou Drive.

Les licences originales restent applicables.

## Livrables du projet

| Livrable | Accès |
|---|---|
| Code source du projet | [HelmetGuard AI](https://github.com/yahyawx05/helmetguard-ai) |
| Rapport technique final | [Télécharger le rapport PDF](./01_HelmetGuard_AI_Rapport_Technique_Final.pdf) |
| Présentation finale | [Télécharger la présentation PDF](./02_HelmetGuard_AI_Presentation_Finale.pdf) |
| Datasets | [Télécharger les datasets](../../releases) |

## Membres de l'équipe

- Yahya Rtiby — Intelligence artificielle et intégration
- Hiba Azendour — Datasets et évaluation scientifique
- Soufiane Laghzaoui — Backend
- Ilyas Zaouia — Frontend
- Ali Saba — Infrastructure et DevOps

**Établissement :** ENSA Marrakech

**Filière :** RSSP — 5ème année

**Année universitaire :** 2026/2027
