# Incident L4 — Synthèse et preuves

[Retour au README](../README.md) · [Post-mortem officiel, issue #31](https://github.com/codageeitan-a11y/devops-projet1/issues/31)

Cette page renvoie au post-mortem existant ; elle ne le remplace pas.

## Chronologie (3 décembre 2026, UTC)

| Événement | Preuve |
|---|---|
| L4 : cache de statistiques non invalidé | [PR #30](https://github.com/codageeitan-a11y/devops-projet1/pull/30), release v1.0.31 |
| 22:00:48 : début consigné | [Issue #31](https://github.com/codageeitan-a11y/devops-projet1/issues/31) |
| Première tentative de rollback échouée | [Run 47213141046](https://github.com/codageeitan-a11y/devops-projet1/actions/runs/47213141046) |
| 22:06:48 : restauration consignée | [Run 47213641941](https://github.com/codageeitan-a11y/devops-projet1/actions/runs/47213641941), v1.0.29, SHA `6672533feeff70938f5c73d8f2cd45cc9d61b194` |
| Revert de L4 | [PR #32](https://github.com/codageeitan-a11y/devops-projet1/pull/32), v1.0.37 |
| Test de non-régression | [PR #34](https://github.com/codageeitan-a11y/devops-projet1/pull/34), v1.0.39 |

Durée d'incident consignée : **6 min 00 s**. Chronométrage manuel communiqué : **6 min 52 s**. L'origine exacte de l'écart de 52 secondes n'est pas établie. Le workflow réussi seul dure 1 min 29 s.

## Symptôme

Le total reste à zéro après un POST créant une tâche. Les tests existants ne contrôlaient pas l'évolution des statistiques après un ajout, et le smoke test staging ne vérifiait pas /stats.

![Statistiques figées](images/l4-incident.webp)

## Restauration et écarts

Selon le post-mortem, la première tentative a échoué car le tag a été saisi sans le préfixe v. La seconde a utilisé la référence complète `refs/tags/v1.0.29`. Le déploiement L4 a été approuvé par la personne ayant fusionné, contrairement à la règle des quatre yeux rapportée dans le post-mortem. Ces écarts doivent être assumés en démonstration.

![Première tentative échouée](images/rollback-echec.webp)

### Preuve de la version restaurée

Le test de fumée confirme la restauration de la release
v1.0.29 et du commit 6672533.

![Confirmation de la version restaurée](images/rollback-version-restauree.png)

## Prévention

L5 ajoute un test de non-régression qui échoue sur L4 et passe sur main (preuve locale rapportée par Delta-H3). Les recommandations encore à mettre en œuvre sont la validation du tag avant checkout, le contrôle dynamique de /stats en staging et l'application systématique des approbations croisées.

- Activation de Prevent self-review sur l'environnement
  production afin d'empêcher l'auteur du déclenchement
  du déploiement d'approuver sa propre demande.

  - Activation de Prevent self-review sur l'environnement
  production après l'incident.