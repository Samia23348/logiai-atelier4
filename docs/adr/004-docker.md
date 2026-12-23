# ADR 004 : Conteneurisation de LogiAI

## Décision 1 : le modèle est copié dans l'image ET monté en volume
L'image contient le modèle (COPY) ; avec Compose, ./models masque ce dossier à l'exécution.

- Sans volume : après un ré-entraînement, il faudrait reconstruire l'image.
- Sans COPY : l'image ne serait plus autonome (docker run seul ne trouverait pas de modèle).
- Limite : la version servie dépend du disque de la machine. Un redémarrage de l'API peut être nécessaire pour recharger un nouveau modèle.

## Décision 2 : les ports 8080 et 8001 sont publiés
8080 sert la page et relaie /api/ ; 8001 donne un accès direct à l'API (/docs, /health) pendant le TP.

- Avec 8080 seul : on perdrait l'accès direct pour tester et déboguer.
- Risque accepté : un visiteur peut contourner Nginx et atteindre /health, /docs et /v1 (protégé par la clé).
- En production : publier uniquement 8080.
