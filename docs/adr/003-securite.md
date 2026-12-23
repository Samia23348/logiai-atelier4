# ADR 003 : sécurité de l'API LogiAI

## Décision 1 : où transmettre la clé (en-tête, URL ou corps) ?

- **Notre choix :** transmettre la clé API dans l'en-tête HTTP `X-API-Key`.
- **Justification :** l'en-tête permet de séparer les informations d'authentification des données de livraison. Il évite également l'exposition de la clé dans les URL et les historiques de navigation.
- **Ce que les autres options feraient perdre :**
  - URL : la clé peut apparaître dans les journaux, l'historique et les outils de suivi.
  - Corps : l'authentification serait mélangée aux données métier et serait moins standardisée.

## Décision 2 : quelles origines autoriser (CORS) ?

- **Notre choix :** autoriser uniquement les origines nécessaires, notamment `http://127.0.0.1:5500`.
- **Justification :** limiter les origines réduit les possibilités d'accès depuis des sites non autorisés.
- **Ce que l'autre option ferait perdre :** utiliser `*` autoriserait toutes les origines et réduirait le contrôle des accès depuis les navigateurs.