# Procédure de déploiement

## 1. Objet et périmètre

Ce document explique comment déployer l'application DevBoard.

DevBoard a deux composants :
- **le front** : l'interface affichée dans le navigateur ;
- **l'API** : elle enregistre les tâches et renvoie la version déployée sur `/api/health`.

- Auteur : Key-Sône Dauvergne
- Date : 10/12/2026

## 2. Environnements

|             | Staging                              | Production                                 |
| ----------- | ------------------------------------ | ------------------------------------------ |
| Où          | La VM Debian de staging              | Render (un service front, un service API)  |
| Adresse     | http://192.168.1.25:8080             | https://devboard-front-mtd2.onrender.com   |
| Port        | 8080                                 | 10000                                      |
| Déploiement | Automatique à chaque fusion sur main | Sur un tag de version, après approbation   |
| Version     | `sha-` + début du commit, ex. `sha-fa6862c` | Numéro de version, par exemple `1.2.1`     |
| Données     | Conservées entre deux déploiements   | Perdues à chaque déploiement               |

## 3. Prérequis

**Accès**
- Accès au dépôt GitHub DevBoard, avec le droit de fusionner et de créer des tags.
- Être approbateur de l'environnement `production` sur GitHub.
- Accès au tableau de bord Render.
- Accès à la VM de staging.

**Runner**
- La VM est démarrée.
- Le runner apparaît en **Idle** dans GitHub : Settings → Actions → Runners.

**Secrets et variables** (GitHub : Settings → Environments → production)

| Nom                        | Type     | Rôle                                         |
| -------------------------- | -------- | -------------------------------------------- |
| `RENDER_DEPLOY_HOOK_API`   | Secret   | Lance le déploiement de l'API sur Render     |
| `RENDER_DEPLOY_HOOK_FRONT` | Secret   | Lance le déploiement du front sur Render     |
| `PROD_URL`                 | Variable | Adresse du front, pour vérifier la version   |


## 4. Procédure standard

1. Créer une branche et faire les modifications :
   ```bash
   git switch main
   git pull
   git switch -c ma-branche
   git commit -am "Ma modification"
   git push -u origin ma-branche
   ```
2. Ouvrir la pull request sur GitHub, attendre les checks verts, puis fusionner.
   → Le staging se met à jour tout seul. Le pied de page affiche la nouvelle version, par exemple `sha-fa6862c`.
3. Créer le tag de la nouvelle version :
   ```bash
   git switch main
   git pull
   git tag -a v1.3.0 -m "Version 1.3.0"
   git push origin v1.3.0
   ```
   → Dans l'onglet Actions, le job « Déployer en production » attend une approbation.
4. Cliquer sur **Review deployments**, cocher `production`, puis approuver.
   → Après quelques minutes, le job passe au vert et la production affiche `1.3.0`.

## 5. Vérifications

- **Route de santé** : ouvrir http://192.168.1.25:8080/api/health (staging) ou https://devboard-front-mtd2.onrender.com/api/health (production). La page doit afficher la bonne version.
- **Version affichée** : vérifier le numéro en pied de page.
- **Parcours minimal** : ajouter une tâche, la cocher, la supprimer.

## 6. Retour arrière

**En production**
1. Onglet **Actions → Livraison → Run workflow**.
2. Saisir la version précédente, par exemple `1.2.1`, puis lancer.
3. Approuver le déploiement.
4. Corriger ensuite le bug et publier une nouvelle version, par exemple `1.3.1`.

**En staging**
1. Trouver l'empreinte du commit fautif (par exemple `fa6862c`) :
   ```bash
   git switch main
   git pull
   git log --oneline -5
   ```
2. Annuler ce commit sur une nouvelle branche, en remplaçant `fa6862c` par l'empreinte trouvée :
   ```bash
   git switch -c fix/annulation
   git revert fa6862c
   git push -u origin fix/annulation
   ```
3. Ouvrir la pull request et fusionner : le staging se met à jour tout seul.

**Limites**
- Impossible de revenir avant la version 1.1.0 : les anciennes versions ne fonctionnent pas sur Render.
- Les données de production ne reviennent pas.

## 7. En cas d'incident

**Où lire les logs**
- **GitHub** : onglet Actions, ouvrir le job en échec.
- **Render** : onglet Logs du service concerné.
- **VM** :
  ```bash
  docker compose -p devboard-staging logs
  ```

**Qui prévenir**
Key-Sône Dauvergne
