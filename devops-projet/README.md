# API de gestion de tâches

Projet DevOps en binôme — Eitan et Daniel.

## Technologies

- Node.js 22 et 24
- Express
- Node.js Test Runner
- ESLint

## Installation locale

```bash
npm ci
npm run lint
npm test
npm run test:coverage
npm start
```

Le serveur de développement écoute sur le port 3000.

## Environnements

| Environnement | Adresse |
|---|---|
| Développement | http://localhost:3000 |
| Staging | http://localhost:3001 |
| Production | http://localhost:3002 |

Les déploiements en staging et en production sont
exclusivement réalisés par GitHub Actions.

## Routes disponibles

| Méthode | Route | Fonction | Codes HTTP |
|---|---|---|---|
| GET | / | Message et version | 200 |
| GET | /health | Etat de santé | 200 |
| GET | /tasks | Liste des tâches | 200 |
| GET | /tasks?done=true | Tâches terminées | 200 |
| GET | /tasks?done=false | Tâches restantes | 200 |
| POST | /tasks | Créer une tâche | 201, 400 |
| GET | /tasks/:id | Lire une tâche | 200, 404 |
| PATCH | /tasks/:id | Modifier son statut | 200, 400, 404 |
| DELETE | /tasks/:id | Supprimer une tâche | 204, 404 |
| GET | /stats | Statistiques | 200 |

## Priorités

Depuis la livraison L3, une tâche peut avoir
trois niveaux de priorité :

- basse
- normale (par défaut)
- haute

## Exemples en développement

Créer une tâche :

```bash
curl -X POST http://localhost:3000/tasks \
  -H 'Content-Type: application/json' \
  -d '{"title":"Préparer la démo","priority":"haute"}'
```

Afficher les tâches restantes :

```bash
curl http://localhost:3000/tasks?done=false
```

Marquer une tâche comme terminée :

```bash
curl -X PATCH http://localhost:3000/tasks/1 \
  -H 'Content-Type: application/json' \
  -d '{"done":true}'
```

Afficher les statistiques :

```bash
curl http://localhost:3000/stats
```

## Tests et qualité

La CI vérifie le code sur Node.js 22 et 24.
Le seuil minimal de couverture des lignes est de 80 %.

Un test de non-régression vérifie que les statistiques
restent à jour après la création d'une tâche.

## Limites

Les données sont stockées en mémoire.
Elles sont perdues au redémarrage du serveur.

La version affichée par GET / correspond à la variable
APP_VERSION, alimentée par le SHA Git du commit déployé.

## Documentation générale

[Retour au README principal](../README.md)
