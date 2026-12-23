# Compte rendu : tester, sécuriser et appeler l'API LogiAI

**Noms :** Samia Bouchgl et Inass Eddhibi  
**Groupe :** [À compléter]

## 1. Casser son API (activité 1)

Les cinq cas de test réalisés :

| Cas | Requête (corps ou URL) | Prévu | Obtenu |
|---|---|---|---|
| Champ manquant | POST `/v1/predict` sans un champ obligatoire | 422 | Test réalisé |
| Valeur absurde | Poids négatif ou hors limites | 422 | Test réalisé |
| Texte au lieu d'un nombre | Une valeur textuelle dans un champ numérique | 422 | Test réalisé |
| Champ en trop | Ajout d'un champ inconnu | 422 | Test réalisé |
| Mauvaise route | GET sur une route inexistante | 404 | Test réalisé |

**Résultat :** les cinq tests de l'activité 1 sont réussis (5 passed).

Une requête acceptée alors qu'elle devait être refusée : aucune anomalie restante n'a été confirmée après les corrections et les tests.

## 2. Les 2 bugs (activité 2)

Les tests de limites ont été réalisés dans `tests/test_limites.py`.

| Bug | Test qui l'a révélé | Comportement avant | Correction |
|---|---|---|---|
| Bug 1 | À documenter | Non identifié avec certitude | Non documentée |
| Bug 2 | À documenter | Non identifié avec certitude | Non documentée |

**Sortie des tests :**
- Tests de l'activité 1 : 5 passed.
- Tests de limites : 27 passed.
- Tests globaux : 51 passed lors de la dernière exécution confirmée.

Remarque : les deux bugs volontaires n'ont pas pu être identifiés avec certitude dans la version du starter utilisée.

## 3. La clé API (sprint 1)

La fonction `verify_api_key()` est située dans `logiai/api/security.py`.

```python
def _egal(a: str | None, b: str | None) -> bool:
    if not a or not b:
        return False
    return secrets.compare_digest(a.encode("utf-8"), b.encode("utf-8"))


def verify_api_key(x_api_key: str | None = Header(default=None)) -> str:
    entetes = {"WWW-Authenticate": "ApiKey"}
    if not x_api_key:
        raise HTTPException(status_code=401, detail="Clé API absente.", headers=entetes)
    if _egal(x_api_key, config.ADMIN_KEY):
        return "admin"
    if _egal(x_api_key, config.API_KEY):
        return "user"
    raise HTTPException(status_code=401, detail="Clé API invalide.", headers=entetes)


def require_admin(role: str = Depends(verify_api_key)) -> str:
    if role != "admin":
        raise HTTPException(status_code=403, detail="Réservé à l'administrateur.")
    return role
```

### Résultats des requêtes de sécurité

| Requête | Code HTTP attendu |
|---|---:|
| `/v1/predict` sans clé | 401 |
| `/v1/predict` avec fausse clé | 401 |
| `/v1/predict` avec clé utilisateur | 200 |
| `/v1/model-info` avec clé utilisateur | 403 |
| `/v1/model-info` avec clé administrateur | 200 |
| `/health` sans clé | 200 |

La clé API est transmise dans l'en-tête HTTP `X-API-Key`. La comparaison utilise `secrets.compare_digest()`.

**Protection du fichier `.env` :**

La commande `git ls-files .env` ne retourne aucun résultat. Le fichier `.env` n'est donc pas suivi par Git.

## 4. Le client web (sprint 2)

La page web est située dans `web/index.html`.

### Fonction fetch

```javascript
async function appelerApi(livraison, cle) {
  const reponse = await fetch(API_URL, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "X-API-Key": cle
    },
    body: JSON.stringify(livraison)
  });

  return {
    status: reponse.status,
    corps: await reponse.json()
  };
}
```

### Explication

- `fetch()` envoie une requête POST à l'API.
- `Content-Type` indique que les données sont au format JSON.
- `X-API-Key` transmet la clé d'authentification.
- `JSON.stringify()` transforme les données de livraison en JSON.
- La réponse contient le code HTTP et le résultat JSON.

La page permet de saisir les informations d'une livraison et une clé API. Elle affiche une probabilité de retard et une alerte selon la réponse de l'API.

**Résultat de la prédiction :** la page web a été créée et son affichage a été vérifié. Le résultat de la prédiction n'a pas été confirmé.

**Expérience CORS :** le test depuis le port 5501 reste à réaliser. Le blocage CORS n'est donc pas confirmé.

`curl` n'est pas soumis à la politique CORS des navigateurs. Il peut envoyer directement une requête HTTP à l'API.

**Clé API dans F12 :** elle est transmise dans l'en-tête de la requête `X-API-Key`. Il faut éviter de partager une capture montrant sa valeur.

## 5. Questions de compréhension

### 1. Quelle différence entre 401, 403 et 422 ?

- 401 : la clé API est absente ou invalide.
- 403 : l'utilisateur est authentifié, mais n'a pas les droits nécessaires.
- 422 : les données envoyées ne respectent pas les règles de validation.

### 2. Pourquoi la clé n'est-elle ni dans le code ni dans Git ?

Pour protéger les informations sensibles et éviter qu'une personne non autorisée puisse utiliser l'API. La clé est conservée dans le fichier `.env`, exclu du dépôt Git.

### 3. Pourquoi comparer avec `compare_digest` plutôt qu'avec `==` ?

`compare_digest` effectue une comparaison conçue pour limiter les fuites d'informations liées au temps de comparaison, ce qui améliore la sécurité.

### 4. Pourquoi `curl` fonctionne-t-il alors que la page du port 5501 est bloquée ?

Parce que CORS est une politique appliquée par les navigateurs web. `curl` n'applique pas cette politique et peut envoyer directement les requêtes HTTP.

### 5. Pourquoi la validation du navigateur ne remplace-t-elle pas celle de l'API ?

La validation du navigateur peut être contournée. L'API doit donc vérifier elle-même toutes les données reçues afin de garantir la sécurité et la fiabilité du système.

## 6. Qualité du code

Ruff a été installé et exécuté.

Résultat :

`All checks passed!`

Les tests de l'API ont également été exécutés :

`8 passed, 1 warning`

## 7. Git et dépôt distant

Branche utilisée : `tp-securite`

Dernier commit confirmé : `f3d3391`

Message du commit : `Correction des imports et amélioration des tests`

La commande `git push origin tp-securite` a été exécutée avec succès.

**Lien du dépôt GitHub :**  
https://github.com/Samia23348/logiai-atelier4

**Lien de la pull request :https://github.com/Samia23348/logiai-atelier4/pull/1
