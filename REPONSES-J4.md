### Q1. Que contient la configuration générée dans le conteneur, aux lignes listen et proxy_pass ? Pourquoi $proxy_host n'a-t-il pas été remplacé ?

`listen 80;` et `proxy_pass http://api:3000;`
$proxy_host n'a pas été remplacé car l'image nginx ne remplace que les variables d'environnement définies dans le conteneur. proxy_host est une variable propre à nginx, elle ne change donc pas.

### Q2. À quoi servent les valeurs par défaut ajoutées dans le Dockerfile ? Que se passerait-il sans elles dans le job e2e de la CI ?

Elles permettent à l'image de fonctionner sans configuration avec docker compose : port 80 et API sur http://api:3000.
Sans elles, ${PORT} et ${API_UPSTREAM} resteraient tels quels dans la configuration. nginx ne démarrerait pas, le front ne répondrait pas et le job e2e échouerait.

### Q3. Pourquoi faire tourner le runner avec un utilisateur dédié ? Pourquoi cette précaution ne suffit-elle pas, si cet utilisateur appartient au groupe docker ?

Le runner exécute du code venu du dépôt. Avec un utilisateur dédié, sans sudo, ce code n'a accès ni à mes fichiers ni aux droits root.
Mais le groupe docker revient à être root : l'utilisateur peut lancer un conteneur qui monte tout le disque de la VM et y faire ce qu'il veut.

### Q4. Votre VM n'est pas joignable depuis Internet, et vous n'avez ouvert aucun port. Comment le runner reçoit-il quand même les jobs à exécuter ?

C'est le runner qui contacte GitHub en HTTPS et lui demande en continu s'il y a un job à exécuter. La connexion part de la VM, GitHub n'a jamais besoin de la joindre.

### Q5. Quelle version affiche le pied de page du staging ? À quel commit correspond-elle (git log --oneline -1 sur main) ?

Le pied de page affiche API version **sha-fa6862c**. Elle correspond  à l'empreinte du dernier commit. 

### Q6. Après la seconde fusion, les tâches créées avant sont-elles toujours là ? Pourquoi ?

Oui. Les données sont dans le volume devboard-data. Le déploiement remplace les conteneurs mais garde le volume.

### Q7. Pourquoi le job de staging vérifie-t-il la version avec curl, alors que docker compose up --wait a déjà réussi ?

--wait vérifie seulement que les conteneurs sont en bonne santé. Il ne prouve pas que c'est la nouvelle version qui répond. curl passe par le front, comme un utilisateur.

### Q8. Pourquoi crée-t-on les services avec le tag main, et non avec 1.0.0 ?

Le tag main désigne toujours la dernière image construite sur main. La 1.0.0 est plus ancienne : son front ne lit ni PORT ni API_UPSTREAM, il ne fonctionnerait donc pas sur Render.

### Q9. Pourquoi faut-il PORT = 10000 sur les deux services ? Comment le front tient-il compte de cette valeur ?

Render envoie le trafic sur le port 10000 par défaut. Chaque service doit donc écouter sur ce port.
Au démarrage du conteneur, nginx remplace ${PORT} dans le modèle de configuration, ce qui donne listen 10000.

### Q10. Les tâches que vous aviez créées en production avant la v1.1.0 sont-elles toujours là ? Pourquoi ? Que faudrait-il à une vraie application pour garder ses données ?

Non. Sur l'offre gratuite le disque n'est pas conservé. Chaque déploiement démarre un nouveau conteneur et le fichier de base de données est perdu.
Il faudrait un disque persistant (payant chez Render) ou une base de données externe, par exemple PostgreSQL.

### Q11. Combien de temps a duré le retour arrière, comparé à la publication de la v1.2.0 ? Pourquoi cette différence ? Pourquoi publier 1.2.1 plutôt que de republier une 1.2.0 corrigée ?

Retour arrière : 1min23s. Publication de la v1.2.0 : 3m 1s.
Le retour arrière ne reconstruit rien : le job image est sauté et l'image 1.1.0 existe déjà sur GHCR. Il reste seulement le déploiement sur Render et la vérification.
Une version publiée ne doit pas changer. La 1.2.0 a déjà été tirée et déployée : si on la republiait, le même numéro désignerait deux images différentes et on ne saurait plus ce qui tourne.

### Q12. Selon vous, un retour arrière vers la version 1.0.0 fonctionnerait-il ? Justifiez à partir de ce que vous avez modifié en partie 1.

Non. Le front 1.0.0 a la configuration nginx par défaut : il écoute sur le port 80 et envoie les requêtes à http://api:3000. Sur Render, le service doit écouter sur le port 10000 et le nom api n'existe pas. Le front ne répondrait pas et la vérification échouerait. 