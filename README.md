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
Ici il à fallut crée un conteneur et les volumes et le mdp de Mysql

COMMANDE : 
(docker run -d --name mysql --network wp-net \
  -v mysql_data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=<mot_de_passe> \
  -e MYSQL_DATABASE=wordpress \
  -e MYSQL_USER=wpuser \
  -e MYSQL_PASSWORD=<mot_de_passe> \
  mysql:8.0)

  EXPLICATION :
docker run -d : crée et démarre le conteneur en arrière-plan.
--name mysql : lui donne le nom mysql (WordPress s'en servira pour le trouver).
--network wp-net : le met sur votre réseau.
-v mysql_data:/var/lib/mysql : garde les données de MySQL dans un volume.
-e ... : réglages de MySQL (mot de passe admin, base wordpress, utilisateur wpuser et son mot de passe).
mysql:8.0 : l'image utilisée, version 8.0.

  SCREEN : 
  <img width="976" height="502" alt="Capture d&#39;écran 2026-12-16 124229" src="https://github.com/user-attachments/assets/64df0052-8484-4a7e-8f64-5e8d8fe6db16" />

ERREUR RENCONTRE :
Lors du lancement de la commande la 1er fois, la console est resté bloqué sur la cr"ation du docker.
mais cela ne ma pas bloquer pour la suite, le docker était up quand j'ai ouvert un deuxième terminal.

ERREUR SCREEN :
<img width="981" height="412" alt="Capture d&#39;écran 2026-12-16 124237" src="https://github.com/user-attachments/assets/adc4a4db-e908-4311-b7a2-b23a32e981fe" />

Étape 3 : Lancer WordPress
Ici il à fallut crée le conteneur WordPress.

COMMANDE EXPLICATION :
docker run -d --name wordpress --network wp-net \
  -v wp_data:/var/www/html \
  -p 3000:80 \
  -e WORDPRESS_DB_HOST=mysql \
  -e WORDPRESS_DB_USER=wpuser \
  -e WORDPRESS_DB_PASSWORD=<mot_de_passe> \
  -e WORDPRESS_DB_NAME=wordpress \
  wordpress
  
COMMANDE EXPLICATION :
-d : tourne en arrière-plan.
--name wordpress : nom du conteneur.
--network wp-net : même réseau que MySQL, pour qu'ils se parlent.
-v wp_data:/var/www/html : garde les fichiers WordPress dans un volume.
-p 3000:80 : accès via http://localhost:3000.
-e WORDPRESS_DB_HOST=mysql : où trouver la base de données (le conteneur mysql).
Les autres -e : utilisateur, mot de passe et base, identiques à ceux de MySQL.

SCREEN :
<img width="962" height="435" alt="Capture d&#39;écran 2026-12-16 124301" src="https://github.com/user-attachments/assets/cbea8268-8625-46c1-82ef-d57f7cd11649" />


VERIFICATION RESEAUX ET DOCKER MySQL et Wordpress: 
<img width="968" height="467" alt="Capture d&#39;écran 2026-12-16 124251" src="https://github.com/user-attachments/assets/e6743529-d926-4fd7-91da-6d3a501b938d" />
<img width="975" height="202" alt="Capture d&#39;écran 2026-12-16 124310" src="https://github.com/user-attachments/assets/f4e94515-8aa9-41c1-b0f1-cad9efed4f2a" />

Étape 4 : Installer WordPress et créer un article

Ici je suis aller sur une page web et j'ai lancée cette recherche : http://localhost:3000.
Puis j'ai installer WordPress et crée un article.

SCREEN :
<img width="1015" height="762" alt="Capture d&#39;écran 2026-12-16 124349" src="https://github.com/user-attachments/assets/8135f4b7-c381-4de0-a659-a9fc20cda8c3" />
<img width="787" height="723" alt="Capture d&#39;écran 2026-12-16 124928" src="https://github.com/user-attachments/assets/6680a6da-918f-45ce-ad12-a58180be1afd" />
<img width="792" height="360" alt="Capture d&#39;écran 2026-12-16 124955" src="https://github.com/user-attachments/assets/f53e18a8-0b97-48d8-80ab-9f0f15a948f4" />
<img width="1036" height="760" alt="Capture d&#39;écran 2026-12-16 125412" src="https://github.com/user-attachments/assets/06c523f5-ff13-4b2a-a924-45262a83f11e" />

Étape 5 : Arrêter puis supprimer les conteneurs
Ici pour le test de sauvegarde des donnée persistante, il à fallut supprimer les docker et vérifié que les volume y sont encore mais plus les docker.

COMMANDE :
docker stop wordpress mysql
docker rm wordpress mysql
docker ps -a
docker volume ls

SCREEN :
<img width="968" height="503" alt="Capture d&#39;écran 2026-12-16 124637" src="https://github.com/user-attachments/assets/5f7fb516-73b4-4be4-9e56-c31b2255ccaa" />

Étape 6 : Relancer et vérifier
Ici il à fallut recrée les docker et vérifié que tout refonctionne comme avant.

COMMANDE :
<img width="973" height="456" alt="Capture d&#39;écran 2026-12-16 124731" src="https://github.com/user-attachments/assets/579f510e-7d2a-4df6-8b7d-73237497d6de" />
<img width="991" height="122" alt="Capture d&#39;écran 2026-12-16 124739" src="https://github.com/user-attachments/assets/fb5d2eb7-5815-40ee-907a-6bce93be176c" />
<img width="981" height="318" alt="Capture d&#39;écran 2026-12-16 124750" src="https://github.com/user-attachments/assets/a65e6f7d-c8cb-4b66-baa8-2c387b6e2c98" />

VERIFICATION : 
<img width="1033" height="817" alt="Capture d&#39;écran 2026-12-16 125208" src="https://github.com/user-attachments/assets/2b9060c5-1b9e-4a8b-abd6-bfe0153bd15c" />
<img width="1036" height="760" alt="Capture d&#39;écran 2026-12-16 125412" src="https://github.com/user-attachments/assets/7ef17c6b-05ea-4088-bbf0-535f06634c04" />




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
