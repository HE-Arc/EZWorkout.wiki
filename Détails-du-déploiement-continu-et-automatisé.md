# GitHub actions
trois actions sont configurées,
* La première consiste à effectuer un test automatisé de qualité du code SonarQube.
* La deuxième exécute les tests Laravel.
* La troisième va créer un conteneur Docker de notre application.
# Création du conteneur docker
pour créer le conteneur, on exécute les instructions présentes dans le `DockerFile`, principalement :
1. Installation des dépendances et extension PHP dans le conteneur de base php7.4
2. Installation de NPM
3. Installation de Composer
4. Définition du port exposé sur le web
5. Préparation du fichier `.env`
6. Installation des librairies par Composer
7. Installation des librairies par NPM
8. Compilation des CSS et JS par NPM
9. Définition de la commande lancée au démarrage du conteneur

On envoie ensuite cette image sur notre registry docker privée.
# Déploiement du conteneur
Le déploiement est fait sur une machine virtuelle qui exécute docker, on lance le conteneur avec la commande décrite dans le readme.
On définit les variables d'environnement afin d'écraser celles présentes dans notre fichier `.env` par défaut.
Au démarrage du conteneur, le fichier run.sh est exécuté. Il est responsable d'effectuer les tâches de déploiement qui ne peuvent être exécutées qu'une fois dans l'environnement de production. Il s'agit de :
1. générer la clé de chiffrement aléatoire unique
2. effectuer les migrations sur la base de donnée
3. démarrer le serveur web
# Accès depuis internet
L'accès depuis internet est fait à l'aide d'un reverse proxy qui fait office de point d'entrée pour la plupart des services hébergés sur ce réseau.
Il s'occupe également de fournir un certificat Let's encrypt pour rendre le site disponible en https.
L'utilisation de la directive HSTS et le fait de faire un [preload](https://hstspreload.org/) dans les navigateurs permettent de s'assurer que les utilisateurs utilisent soit directement https soit après le premier redirect http->https. 
# Autre
La base de donnée se trouve dans un conteneur annexe.

Afin d'avoir toujours la dernière version déployée, un conteneur de type [watchtower](https://hub.docker.com/r/containrrr/watchtower)
vérifie toutes les 5 minutes si une nouvelle image est disponible, si c'est le cas il recrée le conteneur avec la nouvelle image.

Les dépendances sont mise à jour automatiquement en cas de faille de sécurité à l'aide de Dependabot sur github.