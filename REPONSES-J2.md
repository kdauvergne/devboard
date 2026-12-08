### Q1. Dans l'onglet Actions, comment les jobs api et front sont-ils disposés sur le graphe de l'exécution ? Pourquoi ?

Ils sont disposés l'un sur l'autre, donc au même niveau. Ils s'exécutent en même temps, en parallèle, sur deux machines différentes. 

### Q2. Relevez la couverture globale des lignes et celle des branches. Pourquoi celle des branches est-elle nettement plus basse ?

La couverture des lignes compte une ligne dès qu'elle s'exécute. Celle des branches compte seulement si chaque chemin d'une condition est parcouru. Vu que les chemins d'erreur (ex: throw error, return res.status(404)), ne sont pas parcourus, ils ne sont pas comptabilisés et donc la couverture globale des branches est plus basse.

### Q3. Dans le rapport HTML, trouvez la ligne rouge de app.js. Quel cas n'est jamais testé ? Quel test faudrait-il écrire ?

La ligne rouge de app.js est : 
      return res.status(404).json({ error: "Tâche introuvable." });
Le cas où on supprime une tâche qui n'existe pas n'est jamais testé.
Pour le faire, il faudrait écrire un test qui renvoie 404 avec "Tâche introuvable" si on essaye de supprimer une tâche inexistante. 

### Q4. Quel message avez-vous obtenu avec le seuil à 75 ? Quel code de sortie ? Que se passera-t-il dans le pipeline si la couverture passe sous un seuil ?

ERROR: Coverage for branches (69.56%) does not meet global threshold (75%)
Code de sortie : 1
Si la couverture passe sous un seuil,  le processus se termine avec un code de sortie 1 ce qui équivaut à un échec. 

### Q5. Pourquoi l'étape de publication porte-t-elle if: always() ? À quoi sert retention-days: 7 ?

Elle porte if:always() pour que le rapport de couverture soit publié dans tous les cas, même si les tests ont échoué. 
retention-days:7 signifie que les rapports sont conservés pendant 7 jours.

### Q6. Décrivez en une phrase ce que vérifie chacun des deux scénarios. Pourquoi le titre de la tâche créée contient-il Date.now() ?

Scénario 1 : affiche l'application et la version de l'API
Ce scénario teste que la page d'accueil s'ouvre bien, qu'elle contient un titre h1 "DevBoard" et s'assure que l'élément data-cy="version" n'affiche pas "?". 

Scénario 2 : ajoute, coche puis supprime une tâche
Ce scénario donne d'abord un titre à la tâche avec la date du jour puis il ouvre la page d'accueil, ajoute un titre dans l'élément "task-input" et envoie le formulaire grâce à l'élément "task-form". Ensuite il vérifie que cette tâche ajoutée existe bien. Il coche ensuite la tâche, vérifie qu'elle a bien la classe CSS "done" puis la suprime et vérifie qu'elle n'existe plus.  

Le titre de la tâche créée contient Date.now() pour que chaque test soit unique à chaque exécution.

### Q7. Pourquoi le job e2e dépend-il des jobs api et front ? Que se passerait-il, en temps et en minutes de calcul, sans ce needs ?

Le job e2e dépend des jobs api et front car son objectif est de tester l'application de bout en bout. Sans l'assurance que l'api et le front sont opérationnels, les tests e2e ne pourraient pas s'effectuer ou seraient faussés. Aussi, le job e2e étant le plus coûteux et le plus long, il ne serait pas économique de lancer celui-ci sans s'assurer avant que l'api et le front n'aient pas réussis. 

Sans needs, les 3 jobs s'exécuteraient en même temps, en parallèle. Si tout passe bien, le temps serait réduit car le job e2e n'aurait plus à attendre api et front. Cependant, si api ou front échouent, e2e tournerait quand même et des minutes de calcul seraient consommées alors que le pipeline serait en échec.

### Q8. Lors de l'échec, quelles étapes du job e2e se sont exécutées après « Lancer Cypress » ? Expliquez pourquoi chacune s'est exécutée ou non.

Après "Lancer Cypress" les étapes qui se sont exécutées :
- Afficher les logs des conteneurs : `if: failure()` indique que cette étape doit s'effectuer seulement en cas d'échec pour comprendre 
- Publier les captures d'écran :  `if: failure()`  comme les logs, s'exécute seulement en cas d'échec pour identifier l'endroit précis de l'échec
- Arrêter la stack : `always()` : arrête la stack peu importe si le pipeline échoue et réussit. 
- Post Récupérer le code : étape de nettoyage de GitHubAction 
- Complete job : étape de clôture 

### Q9. Pourquoi règle-t-on le nombre d'approbations requises à 0, alors qu'en entreprise on en exige au moins une ?

Ici on règle le nombre d'approbations à 0 car on travaille seul sur le projet. On ne peut pas approuver notre propre pull request donc si on ne met pas sur 0, aucune PR ne pourrait jamais être fusionnée. En entreprise, il y a au moins un collègue qui peut approuver. 

### Q10. Après avoir créé la règle, vous renommez le job « API - lint et tests » en « API ». Que devient votre prochaine pull request ? Comment corriger ?

Si on renomme le job, la prochaine PR reste bloquée car dans la règle mise en place il n'y en a aucune qui s'appelle "API". Pour corriger ça, il faut modifier le nom de la règle directement dans les settings. 


| #   | Modification à faire                                                                                                         | Votre prédiction                                                                      | Ce qui s'est passé                                                                                                                               |
| --- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| 2   | Dans api/src/app.js, remplacer res.status(201) par res.status(200)                                                           | le job API passe au rouge (il attend 200)                                             | job API rouge<br><br>`AssertionError: expected 200 to be 201 // Object.is equality`<br><br>                                                      |
| 3   | Dans api/tests/tasks.test.js, supprimer les tests « refuse une tâche sans titre » et « renvoie 404 pour une tâche inconnue » | Les jobs passent toujours.                                                            | job API rouge<br>`Error: Process completed with exit code 1.`<br>Le taux de couverture de la branche est en dessous du seuil donc le job échoue. |
| 4   | Dans ci.yml, décaler une ligne run: de deux espaces vers la gauche                                                           | Le YAML est sensible à la casse. Il devient donc invalide, aucun job de va se lancer. | `Invalid workflow file: .github/workflows/ci.yml#L1`<br><br>le workflow n'a pas pu se lancer.                                                    |
| 5   | Ajouter "dayjs": "^1.11.0" dans les dependencies de api/package.json, sans lancer npm install                                | Les dépendances ne sont plus bonnes. Le job API va échouer.                           | Le job API échoue à l'installation des dépendances car les package.json et pakage-lock.json ne sont plus synchronisés.                           |
| 7   | Dans front/nginx.conf, remplacer api:3000 par api:3001                                                                       | Le port change mais je ne sais pas quel impact ça aura.                               | Le job e2e échoue. La version reste "?" et il ne peut pas ajouter de tâche.                                                                      |
| 8   | Dans docker-compose.yml, remplacer 127.0.0.1 par localhost dans le healthcheck de l'API                                      | Rien ne va changer.                                                                   | Jobs API et front au vert mais job e2e rouge.<br><br>`dependency failed to start: container devboard-api-1 is unhealthy`<br>                     |

### Q11. Pour quelles pannes le symptôme apparaissait-il loin de sa cause ? Comment avez-vous remonté jusqu'à elle ?

Pour les 7 et 8. Dans les deux cas c'était le job e2e qui échouait, les jobs API et front passaient. 
Pour remonter jusqu'à la cause de la 7 j'ai regardé les logs des conteneurs qui montrent une erreur Nginx, ce qui mène à nginx.conf.
Pour la 8, les logs montraient l'API unhealthy donc je suis remontée au healthcheck de docker-compose.yml

### Q12. La panne 3 ne casse aucun test, et pourtant le pipeline est rouge. Pourquoi est-ce une bonne chose ?

C'est une bonne chose car si le pipeline était vert, la suppressions de ces tests serait passée inaperçue. Le seul permet d'éviter que cela se produise.