tp-docker-wordpress

TP Docker Niveau 1 : WordPress + MySQL en CLI

> Objectif
Déployer WordPress et MySQL avec Docker en ligne de commande, sur un réseau
dédié, avec des volumes pour que les données survivent à la suppression des
conteneurs.

> Notions utilisées
- **Image** : modèle figé d'un logiciel (ex : `mysql:8.0`).
- **Conteneur** : image en cours d'exécution.
- **Réseau** : permet aux conteneurs de se joindre par leur nom.
- **Volume** : dossier stocké hors du conteneur, pour conserver les données.

> Environnement
- Ubuntu 24.04
- Docker installé via `sudo apt install docker.io`

Étape 1 : Créer le réseau
Ici le réseau a été crée via cette commande :

(docker network create wp-net)

SCREEN :
<img width="813" height="167" alt="Capture d&#39;écran 2026-12-16 121955" src="https://github.com/user-attachments/assets/22538ef1-43b4-4e65-a798-d3e361a74e4d" />

Étape 2 : Lancer MySQL
```bash
docker run -d --name mysql --network wp-net \
  -v mysql_data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=<mot_de_passe> \
  -e MYSQL_DATABASE=wordpress \
  -e MYSQL_USER=wpuser \
  -e MYSQL_PASSWORD=<mot_de_passe> \
  mysql:8.0
```
| Option | Rôle |
|---|---|
| `-d` | (À COMPLÉTER) |
| `--name mysql` | (À COMPLÉTER) |
| `--network wp-net` | (À COMPLÉTER) |
| `-v mysql_data:/var/lib/mysql` | (À COMPLÉTER) |
| `-e ...` | (À COMPLÉTER) |

![MySQL](screenshots/02-mysql.png)
![Logs MySQL](screenshots/03-mysql-logs.png)

## Étape 3 : Lancer WordPress
```bash
docker run -d --name wordpress --network wp-net \
  -v wp_data:/var/www/html \
  -p 3000:80 \
  -e WORDPRESS_DB_HOST=mysql \
  -e WORDPRESS_DB_USER=wpuser \
  -e WORDPRESS_DB_PASSWORD=<mot_de_passe> \
  -e WORDPRESS_DB_NAME=wordpress \
  wordpress
```
Explication de `-p 3000:80` et de `WORDPRESS_DB_HOST=mysql` : (À COMPLÉTER)

![WordPress](screenshots/04-wordpress.png)

## Étape 4 : Installer WordPress et créer un article
Accès via `http://localhost:3000`.

![Installation](screenshots/05-install.png)
![Article](screenshots/06-article.png)

## Étape 5 : Arrêter puis supprimer les conteneurs
```bash
docker stop wordpress mysql
docker rm wordpress mysql
docker ps -a
docker volume ls
```
Les conteneurs ont disparu mais les volumes sont toujours là.

![Suppression](screenshots/07-stop-rm.png)

## Étape 6 : Relancer et vérifier
Mêmes commandes que les étapes 2 et 3.

![Relance](screenshots/08-relance.png)
![Article retrouvé](screenshots/09-final.png)

## Erreurs rencontrées

### Erreur 1 : `hello world` avec un espace
- **Commande** : `docker run hello world`
- **Message** : `Unable to find image 'hello:latest' locally`
- **Cause** : l'espace fait que Docker lit `hello` comme l'image et `world` comme commande.
- **Correction** : `docker run hello-world`

### Erreur 2 : permission denied
- **Commande** : `docker run hello-world` (sans sudo)
- **Message** : `permission denied while trying to connect to the docker API at unix:///var/run/docker.sock`
- **Cause** : mon utilisateur n'est pas dans le groupe `docker`.
- **Correction** : `sudo` ou `sudo usermod -aG docker $USER`

### Erreur 3 : `docker rm` avec le nom de l'image
- **Commande** : `sudo docker rm hello-world`
- **Message** : `No such container: hello-world`
- **Cause** : `docker rm` attend le nom ou l'ID du **conteneur**, pas de l'image.
- **Correction** : `docker rm musing_bhaskara` (nom trouvé avec `docker ps -a`)

### Erreur 4 : test de persistance sans contenu
(Racontez ce qui s'est passé : vous avez supprimé les conteneurs avant
d'avoir installé WordPress et créé un article, donc rien à retrouver.
Correction : installer, créer l'article, puis refaire le test.)

## Conclusion
(2-3 phrases : ce que vous avez compris sur les volumes et les réseaux.)

> Les mots de passe sont des exemples, remplacez-les par les vôtres.
