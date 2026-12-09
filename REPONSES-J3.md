### Q1. Relevez les notes de fiabilité (Reliability), de sécurité (Security) et de maintenabilité (Maintainability) de DevBoard, ainsi que le verdict du quality gate.

Reliability : 0
Security : 6
Maintainability : 0
Quality gate : Not computed

### Q2. Qu'a répondu docker compose exec api whoami ? Pourquoi est-il préférable que l'API ne tourne pas en root ?

La commande a répondu "node". Il est préférable que l'API ne tourne pas en root pour prévenir que dans le cas d'une attaque, l'attaquant n'ait pas les permissions root mais des permissions limitées.

### Q3. Que se serait-il passé sans le docker compose down -v de l'étape 2 ? Pourquoi ?

On n'aurait pas pu ajouter une tâche car le volume aurait conservé les permissions de root. En tant que node, on n'aurait pas eu les permissions.

### Q4. Quelle était la taille de l'image de l'API avant et après ? Qu'est-ce qui explique la différence ?

devboard-api:latest 68c225c12869 **70.1MB** 0B  
devboard-api:latest da7a97e238d9 **69.4MB** 0B
Pour moi il n'y a que très peu de différence de taille.

### Q5. Comparez les deux résultats. Où se trouvent les failles éventuelles, et menacent-elles les utilisateurs de DevBoard ? Pourquoi cela change-t-il l'urgence de la correction ?

| Commande             | Résultat dans api/                   | Résultat dans front/                           |
| -------------------- | ------------------------------------ | ---------------------------------------------- |
| npm audit            | 2 vulnerabilites (1 low, 1 critical) | 6 vulnerabilities (5 moderate, 1 critical)<br> |
| npm audit --omit=dev | 0 vulnerabilities                    | 0 vulnerabilities                              |

Toutes les failles éventuelles se trouvent dans les dépendances de dev. Elles ne menancent pas les utilisateurs de DevBoard du coup car elles ne sont pas poussées vers les utilisateurs.
La correction est donc moins urgente qu'elle n'y parait.

### Q6. Quels tags portent vos deux images ? D'où vient chacun, et pourquoi le v du tag Git a-t-il disparu ?

Les deux images ont les tags latest, 1.0 et 1.0.0. Ils sont calculés à partir du tag Git 1.0.0.
Le v disparaît parce que l'action lit le tag comme une version semver, et ce format n'a pas de préfixe.

### Q7. Pourquoi la publication sur GHCR n'a-t-elle demandé la création d'aucun secret ? Que se passerait-il si le job n'avait pas la permission packages: write ?

Car il n'y avait pas de secret à créer. GitHub fournit lui-même un jeton GITHUB_TOKEN à chaque fois que le workflow se lance. Sans la permission packages:write GHCR refuserait la publication et le job échouerait.

### Q8. Quelle version affiche /api/health ? Pourquoi, alors que vous n'avez passé aucune variable d'environnement au lancement ?

La version affichée est la version 1.0.0.
Dans `release.yml`, on trouve :

```yaml
build-args: APP_VERSION=${{ steps.meta.outputs.version }}
```

ce qui signifie que la version est passée en argument au moment du build.
Ensuite dans `api/Dockerfile` :

```dockerfile
ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION
```

La version fait donc partie de l'image et n'a pas besoin d'être passée en variable d'environnement au lancement.

### Q9. Quels paquets vulnérables Trivy a-t-il trouvés, avec quelle gravité et quelle version corrigée ? Retrouvez-vous les paquets signalés par npm audit ? Qu'est-ce qui a été publié pour l'API ?

Total: 7 (HIGH: 7, CRITICAL: 0)

Trivy a trouvé 7 failles dans 3 paquets : body-parser, path-toregexp et qs.
On retrouve les trois paquets que npm audit --omit=dev classe en gravité haute.
Pour l'API, rien n'a été publié : le scan a échoué (exit code 1).

### Q10. Quelles sont les trois sources surveillées par ce fichier ? Pourquoi est-il utile de surveiller aussi les actions GitHub, alors qu'elles sont désignées par une empreinte fixe ?

Le fichier surveille les paquets npm, les images Docker et les actions GitHub.
Une empreinte fixe ne change jamais, donc l'action GitHub ne reçoit pas les correctifs. Dependabot prévient quand une nouvelle version sort et propose de mettre l'empreinte à jour.

### Q11. La branche test/scan-rouge contenait une version d'Express pleine de failles. Pourquoi Dependabot n'a-t-il émis aucune alerte ?

Dependabot scan sur la branche main. La branche test n'a jamais été fusionnée à main donc Dependabot ne l'a pas scanné.

### Q12. Quel verdict SonarQube Cloud a-t-il rendu, et pour quelle condition ? Pourquoi ESLint n'a-t-il rien signalé ? La fusion était-elle bloquée ?

SonarQube Cloud a rendu un verdit Quality gate failed avec la raison :
C Reliability Rating on New Code (required ≥ A)
Il a détecté dans le code que les deux branches du if renvoyaient la même valeur.
ESLint n'a rien signalé car le code reste valide pour lui. Il fonctionne.
La fusion n'était pas bloquée mais le check SonarQube s'affiche en rouge.
