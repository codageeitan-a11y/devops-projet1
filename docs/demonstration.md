# Démonstration — 5 minutes

[Retour au README](../README.md)

Répartition proposée : les deux membres prennent la parole. Ouvrir les liens avant l'oral, garder le runner en ligne, vérifier la production et ne pas redéployer le bug pour la démo.

| Temps | Intervenant | Sujet et preuve |
|---|---|---|
| 0:00–0:55 | Eitan | [Run complet L3](https://github.com/codageeitan-a11y/devops-projet1/actions/runs/47207250082) : matrice, couverture, staging, approbation, production, release |
| 0:55–1:45 | Eitan | [PR L3](https://github.com/codageeitan-a11y/devops-projet1/pull/26), [CI rouge](https://github.com/codageeitan-a11y/devops-projet1/actions/runs/47205905602), correction puis CI verte et relecture |
| 1:45–3:20 | Delta-H3 puis Eitan | [Incident #31](https://github.com/codageeitan-a11y/devops-projet1/issues/31), [rollback réussi](https://github.com/codageeitan-a11y/devops-projet1/actions/runs/47213641941), [revert #32](https://github.com/codageeitan-a11y/devops-projet1/pull/32), [L5 #34](https://github.com/codageeitan-a11y/devops-projet1/pull/34), durée 6 min selon le journal et 6 min 52 s au chronomètre |
| 3:20–4:20 | Delta-H3 | `GET /` port 3002, historique des Deployments, [releases](https://github.com/codageeitan-a11y/devops-projet1/releases), [PR Dependabot](https://github.com/codageeitan-a11y/devops-projet1/pulls), badge README |
| 4:20–5:00 | Les deux | Difficulté : checks M8 bloqués après changement de matrice ; mise à jour de la branche depuis main. Expliquer aussi l'erreur de tag au premier rollback et les leçons du post-mortem. Montrer les bonus réellement fusionnés. |

## Commandes de démonstration (lecture seule)

```bash
curl -fsS localhost:3002/; echo
curl -fsS localhost:3002/health; echo
curl -fsS localhost:3002/stats; echo
gh release list
```

Comparer le SHA affiché avec celui du dernier déploiement réussi, pas avec un tag choisi uniquement parce qu'il est le plus récent.

## Preuves supplémentaires

- [M2 : PR fermée sans fusion](https://github.com/codageeitan-a11y/devops-projet1/pull/35).
- [M4 : couverture](https://github.com/codageeitan-a11y/devops-projet1/pull/20).
- [Bonus : modèle de PR](https://github.com/codageeitan-a11y/devops-projet1/pull/36).

![CI rouge L3](images/l3-ci-rouge.webp)

![Historique des checks M2, L5 et bonus](images/m2-l5-bonus.webp)

Après la démonstration, retirer le runner et supprimer les Codespaces selon les consignes du sujet.
