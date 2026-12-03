# Projet DevOps — API de gestion de tâches

[![CI/CD](https://github.com/codageeitan-a11y/devops-projet1/actions/workflows/ci-cd.yml/badge.svg?branch=main)](https://github.com/codageeitan-a11y/devops-projet1/actions/workflows/ci-cd.yml)

## Équipe

Projet réalisé en binôme :

- Eitan — @codageeitan-a11y
- Daniel — @Delta-H3

## Présentation

Ce projet consiste à mettre en place une chaîne
d'intégration et de déploiement continus (CI/CD)
pour une API de gestion de tâches développée
avec Node.js et Express.

Le projet couvre l'automatisation des tests,
le déploiement, la gestion des versions,
la collaboration Git et la gestion d'incident.

## Technologies utilisées

- Git et GitHub
- GitHub Actions
- GitHub Codespaces
- Self-hosted runner
- Node.js 22 et 24
- Express
- ESLint
- Dependabot

## Architecture CI/CD

```mermaid
flowchart TD
    A[Pull Request] --> B[CI Node.js 22]
    A --> C[CI Node.js 24]
    B --> D[Validation du binome]
    C --> D
    D --> E[Merge dans main]
    E --> F[CI et artefact]
    F --> G[Staging - Port 3001]
    G --> H[Smoke test fonctionnel]
    H --> I[Approbation production]
    I --> J[Production - Port 3002]
    J --> K[Release automatique]
```

## Environnements

| Environnement | Port | Déploiement |
|---|---|---|
| Développement | 3000 | Local |
| Staging | 3001 | Automatique |
| Production | 3002 | Après approbation |

## Intégration continue

Chaque Pull Request déclenche :

- Installation des dépendances
- Vérification ESLint
- Tests automatisés
- Vérification de la couverture minimale de 80 %
- Exécution sur Node.js 22 et 24
- Construction de l'artefact sur Node.js 24

## Déploiement continu

Après fusion dans main :

1. Exécution de la CI.
2. Téléchargement de l'artefact.
3. Déploiement automatique en staging.
4. Tests de fumée et validation fonctionnelle.
5. Approbation de la production.
6. Déploiement en production.
7. Création automatique d'une release GitHub.

## Protection de la branche main

- Pull Request obligatoire.
- Une approbation minimum.
- Checks ci (22) et ci (24) obligatoires.
- Interdiction des push directs.
- Protection contre les force push.
- Protection contre la suppression de main.

## Livraisons

| Livraison | Fonctionnalité | PR |
|---|---|---|
| L1 | Filtrage des tâches | #19 |
| L2 | Statistiques | #23 |
| L3 | Priorité des tâches | #26 |
| L4 | Cache des statistiques et incident | #30 |
| L5 | Test de non-régression | #34 |

## Gestion d'incident

La livraison L4 a introduit volontairement un bug
provoquant le gel des statistiques.

La production a été restaurée avec le workflow
Rollback production, puis le code défectueux a
été retiré de main par une Pull Request de revert.

- Version défectueuse : v1.0.31
- Version restaurée : v1.0.29
- Version corrigée après revert : v1.0.37
- Version avec test de non-régression : v1.0.39

Temps de restauration :

- 6 min selon les horodatages du post-mortem.
- 6 min 52 s selon le chronométrage manuel.

[Consulter le post-mortem](https://github.com/codageeitan-a11y/devops-projet1/issues/31)

## Maintenance

Dependabot vérifie chaque semaine les dépendances
npm et les GitHub Actions.

Les mises à jour proposées passent par les mêmes
contrôles CI et règles de validation.

Un modèle de Pull Request standardise les
vérifications réalisées par le binôme.

## Documentation complémentaire

- [Documentation de l'API](devops-projet/README.md)
- [Architecture technique](docs/architecture.md)
- [Gestion de l'incident](docs/incident.md)
- [Démonstration finale](docs/demonstration.md)

## Liens utiles

- [GitHub Actions](https://github.com/codageeitan-a11y/devops-projet1/actions)
- [Releases](https://github.com/codageeitan-a11y/devops-projet1/releases)
- [Issues](https://github.com/codageeitan-a11y/devops-projet1/issues)
- [Pull Requests](https://github.com/codageeitan-a11y/devops-projet1/pulls)
 