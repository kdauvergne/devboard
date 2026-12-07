### **Q1. Quels sont les trois dossiers ou fichiers principaux du projet, et le rôle de chacun ?**

- **api** : contient tous les fichiers liés à l'API du projet (API REST Express, stockage dans un fichier JSON, tests Vitest + Supertest)
- **front** : contient tous les fichiers liés au front (Front Vue 3 / Vite, tests unitaires Vitest, tests E2E Cypress, config nginx)
- **racine** : .gitignore, README.md et docker-compose.yml. Le dernier le plus important contient toute la stack complète (front + api + volume de données) dans une image docker.

### Q2. Lisez front/nginx.conf. Quand le navigateur demande /api/tasks, à qui nginx transmet-il la requête ? Et pour / ?

Il transmet la requête à http://api:3000 lorsque le navigateur demande /api/tasks.
Pour / il ne transmet à personne.

### Q3. Que signifie l'état healthy affiché pour le service api ? Quelle ligne de docker-compose.yml le produit ?

L'état healthy affiché pour le service api indique que le test de santé est passé et qu'il a été validé pour le service api. La ligne de docker-compose.yml qui le produit est :
test: ["CMD", "wget", "-qO-", "http://127.0.0.1:3000/api/health"]

### Q4. Pourquoi le service front attend-il que l'API soit healthy avant de démarrer ?

Car si le front est lancé mais que l'API n'est pas healthy, on va avoir des appels API qui vont échouer. C'est pour cela qu'il vaut mieux que tout soit correct avant de démarrer pour éviter que cela ne se produise.

### Q5. Les tâches survivent à docker compose down mais pas à docker compose down -v. Pourquoi ?

Car compose down -v supprime également les volumes.

### Q6. Le fichier front/Dockerfile contient deux instructions FROM. À quoi sert la première étape, et que contient l'image finale ?

La première étape sert à compiler le front avec Node (FROM node:26-alpine AS build). L'image finale elle sera beaucoup plus légère et contiendra une configuration Nginx.

### Q7. À l'étape 5, la version a changé sans toucher au code. Quel est l'intérêt de passer la configuration par des variables d'environnement ?

L'intérêt est de pouvoir changer la configuration (par exemple le numéro de version) sans modifier le code ni reconstruire l'image.

### Q8. Quelle différence entre npm ci et npm install ? Pourquoi npm ci convient-il mieux à un pipeline ?

npm ci installe exactement les versions de package-lock.json, sans jamais le modifier alors que npm install résout les versions à partir des plages de package.json (^1.2.0…) et peut mettre à jour package-lock.json.
npm ci convient mieux à un pipeline car chaque build utilise exactement les mêmes versions que celles testées en local.

### Q9. Quels codes de sortie avez-vous obtenus à l'étape 3 ? Comment un outil de CI s'en sert-il ?

Premier code de sortie : 1
Deuxième code de sortie : 0

L'outil de CI lit le code de sortie, si c'est un 0 il continue sa pipeline, si c'est un code différent de 0 il s'arrête.

### Q10. Les tests de l'API (api/tests/) et ceux du front (front/tests/unit/) ne testent pas la même chose. Pour chacun, dites ce qui est testé et s'il s'agit de tests unitaires ou d'intégration.

Pour api/tests/ il s'agit de tests unitaires. (ex : crée une tâche, renvoie une liste vide au départ, marque une tâche comme faite...). Ils permettent de tester que toutes les routes HTTP sont bien configurées et que l'API fonctionne comme prévu.
Pour front/tests/unit/, ils testent un seul composant, TaskItem : il affiche le titre, applique la classe done quand la tâche est faite, et émet toggle ou remove lors d'un clic.
C'est également des tests unitaires.

### Q11. Citez deux avantages de la pull request par rapport à un push direct sur main, même pour un développeur seul.

- Réviser un code avant de le merger définitivement au code principal afin d'éviter tout conflit.
- Isoler le travail : réserver une branche par fonctionnalité, ce qui permet d'avancer sur plusieurs fonctionnalités en même temps sans se marcher dessus, même en développeur seul.

### Q12. Pourquoi le workflow commence-t-il par actions/checkout ?

Car GitHubActions démarre sur une machine virtuelle. actions/checkout a pour fonction de cloner le dépôt sur cette machine virtuelle pour pouvoir lancer les étapes suivantes du workflow.

### Q13. Quand le lint a échoué, l'étape « Tests » s'est-elle exécutée ? Pourquoi ?

Non car l'étape Tests est après le lint. Le job s'exécute dans l'ordre. Si une étape échoue (renvoie un code de sortie autre que 0), les étapes suivantes sont ignorées et le job est marqué en échec.

### Q14. Décrivez, en 4 étapes, votre démarche face à un pipeline rouge.

- Étape 1 : identifier l'échec. Dans l'onglet Actions, je vérifie à quelle étape du job il y a eu un échec.
- Étape 2 : je regarde dans le détail cette étape. Grâce aux logs, j'identifie le fichier, la ligne, ou le test qui a échoué.
- Étape 3 : je corrige l'erreur et je test en local.
- Étape 4 : je fais une PR et je check que la pipeline passe bien au vert cette fois-ci.
