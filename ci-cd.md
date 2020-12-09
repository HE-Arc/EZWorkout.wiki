# GitHub actions
deux actions sont configurées,
* La première consiste à effectué un test automatisé de qualité du code SonarQube.
* la deuxième exécute les tests Laravel puis s’ils sont ok, le conteneur docker est créé.
# Création du conteneur docker
pour créer le conteneur, on exécute les instructions présente dans le DockerFile, principalement :
1. Installation des dépendances et extension PHP dans le conteneur de base php7.4
2. Installation de NPM
3. Installation de Composer
4. Définition du port exposé sur le web
5. Préparation du fichier .env
6. Installation des librairies par composer
7. Installation des librairies par NPM
8. Compilation des CSS et JS par NPM
9. Définition de la commande lancée au démarrage du conteneur