# Architecture technique

[Retour au README](../README.md)

## Chaîne CI/CD

```mermaid
flowchart TD
  PR[Pull request] --> N22[CI Node 22]
  PR --> N24[CI Node 24]
  N22 --> Review[Checks et approbation]
  N24 --> Review
  Review --> Main[Merge main]
  Main --> CI[CI matrice et app.zip]
  CI --> Staging[Staging 3001]
  Staging --> Smoke[Health, SHA, POST et GET]
  Smoke --> Gate[Approbation production]
  Gate --> Prod[Production 3002]
  Prod --> Release[Release automatique]
```

| Job | Exécution | Rôle |
|---|---|---|
| ci | ubuntu-latest | npm ci, lint, test:coverage sur Node 22 et 24 ; seuil de couverture des lignes 80 % |
| ci (24) | ubuntu-latest | Construction de app.zip avec les dépendances de production et publication de l’artefact (7 jours) |
| deploy-staging | self-hosted | Extraction, démarrage port 3001, contrôle /health et SHA, création puis lecture d’une tâche |
| deploy-production | self-hosted | Après staging et approbation : installation port 3002, contrôles /health et SHA |
| release | ubuntu-latest | Tag v1.0.<numéro du run> et release ciblant le SHA du commit déployé |

Les jobs de déploiement ne sont exécutés que sur push dans main, pas sur les PR. La production est protégée par des reviewers et la prévention de l’auto-approbation doit rester activée. Le binôme relit chaque PR avant fusion. Les checks requis sont ci (22) et ci (24).

## Runner

Le runner Linux auto-hébergé est installé dans le Codespace. Les répertoires sont `/tmp/devops-projet/staging` et `/tmp/devops-projet/production`. Le processus Node est lancé par le pipeline avec `nohup` et `RUNNER_TRACKING_ID=""`. Le port 3000 est réservé au développement local. Ne jamais relancer la production manuellement. Le Codespace arrêté rend le runner indisponible ; relancer le runner, puis utiliser le pipeline et ses approbations.

## Rollback

Le workflow `rollback.yml` est déclenché manuellement depuis main avec une référence de release (ex. `refs/tags/v1.0.29`). Le job build récupère le commit correspondant, reconstruit l’artefact et transmet son SHA au job rollback-production. Après approbation, ce dernier déploie sur 3002 et contrôle la santé et le SHA restauré. Un rollback ne change pas main ; un revert séparé par PR réaligne le dépôt.

## Limites et maintenance

Les tâches sont en mémoire : un redémarrage perd les données. Le runner et les serveurs dépendent du même Codespace. Dependabot propose des mises à jour hebdomadaires npm et Actions. Le modèle de PR aide à vérifier les issues, les tests et les approbations. La sérialisation des déploiements et les résumés Actions ne sont pas encore intégrés à la date de cette documentation.
