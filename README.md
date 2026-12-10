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
