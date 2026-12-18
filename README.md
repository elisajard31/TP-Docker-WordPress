# TP-Docker-WordPress
TP Niveau 1 : Déploiement de WordPress et MySQL avec Docker
TP Docker – Niveau 1 : Novice
1. Présentation du TP
Objectif : Déployer un site WordPress connecté à une base de données MySQL à l'aide de Docker.
Ce TP permet de découvrir :
La création d'un réseau Docker.
Le lancement de conteneurs.
La gestion des volumes.
La communication entre WordPress et MySQL.
La persistance des données.
2. Architecture technique
Deux conteneurs sont utilisés :
MySQL : serveur de base de données.
WordPress : serveur web.
Les deux conteneurs communiquent via un réseau Docker nommé wp-network.
Le site WordPress est accessible sur le port 3000.
3. Création du réseau Docker
Commande utilisée :
docker network create wp-network
Cette commande crée un réseau dédié permettant aux conteneurs de communiquer entre eux.
4. Création des volumes
docker volume create mysql_data
docker volume create wp_data
Ces volumes permettent de conserver les données MySQL et les fichiers WordPress.
5. Déploiement de MySQL
Lancement du conteneur MySQL avec :
Une base de données nommée wordpress.
Un utilisateur dédié.
Un mot de passe.
Un volume persistant.
6. Déploiement de WordPress
Lancement du conteneur WordPress connecté à MySQL via le réseau Docker.
Accès au site :
http://localhost:3000
7. Installation et création d'un article
WordPress a été installé et un premier article a été publié afin de vérifier le fonctionnement du site.
8. Test de persistance des données
Les conteneurs ont été arrêtés puis supprimés.
Ils ont ensuite été recréés en utilisant les mêmes volumes.
Résultat attendu : l'article WordPress est toujours présent après le redémarrage.
9. Captures d'écran
Les captures des différentes étapes sont disponibles dans le dossier captures.
10. Conclusion
Ce TP m'a permis de découvrir Docker, de déployer deux services dans des conteneurs distincts et de comprendre l'importance des réseaux et des volumes pour assurer la communication et la persistance des données.
