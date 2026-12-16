tp-docker-wordpress

.....................................................................................

TP Docker Niveau 1 : NOVICE : WordPress + MySQL en CLI

.....................................................................................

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

ERREUR RENCONTREE :

ERREUR 1 :
J'ai rencontré une erreur car j'oubliais parfois d'ajouter « sudo » au début de certaines commandes. 
Cela m'empêchait d'effectuer certaines opérations. 
L'ajout systématique de « sudo » au début de chaque commande a permis de résoudre le problème.

ERREUR 2 :
J'ai rencontré un souci lié à une mauvaise orthographe de « WordPress ». La correction de l'orthographe a permis de résoudre le problème.
<img width="961" height="255" alt="Capture d&#39;écran 2026-12-16 124440" src="https://github.com/user-attachments/assets/78690f50-e4ae-44e3-88f9-c1699ae3607f" />

.....................................................................................

TP Docker Niveau 2 : ENGINEER

.....................................................................................

Objectif
Améliorer le déploiement WordPress + MySQL du niveau 1 : image personnalisée
avec Dockerfile, health check, restart policy, limite mémoire, inspection du
réseau et mots de passe dans un fichier `.env`.

Structure du projet
```
tp2/
├── Dockerfile
├── .env            (non publié, ignoré par git)
├── .env.example    (valeurs d'exemple)
└── .gitignore
```

Étape 1 : Fichier .env (mots de passe)
Ici il a fallut crée le dossier du tp et le fichier .env ou l'on met tout nos accès à MySQL et Wordpress

COMMANDE :
mkdir tp2 && cd tp2
nano .env

CONTENUE .ENV :
MYSQL_ROOT_PASSWORD=changeme
MYSQL_DATABASE=wordpress
MYSQL_USER=wpuser
MYSQL_PASSWORD=changeme
WORDPRESS_DB_HOST=mysql
WORDPRESS_DB_USER=wpuser
WORDPRESS_DB_PASSWORD=changeme
WORDPRESS_DB_NAME=wordpress

SCREEN :
<img width="633" height="51" alt="Capture d&#39;écran 2026-12-16 144753" src="https://github.com/user-attachments/assets/ed0da933-8a2d-4650-80f0-5eebe1aa9304" />
<img width="795" height="472" alt="Capture d&#39;écran 2026-12-16 144801" src="https://github.com/user-attachments/assets/a587538b-dce1-4e00-a4ca-db1459f2d52d" />
<img width="813" height="275" alt="Capture d&#39;écran 2026-12-16 144918" src="https://github.com/user-attachments/assets/e5a1af46-dc26-4708-a66c-8216da480158" />

## Étape 2 : Dockerfile
Ici il à fallut crée le Dockerfile

COMMANDE :
nano Dockerfile

CONTENU DOCKERFILE :
FROM wordpress
RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
  CMD curl -f http://localhost/ || exit 1
  <img width="547" height="88" alt="Capture d&#39;écran 2026-12-16 145233" src="https://github.com/user-attachments/assets/2e699107-7374-400a-b96b-a757e958ac9c" />


SCREEN :
<img width="641" height="51" alt="Capture d&#39;écran 2026-12-16 144955" src="https://github.com/user-attachments/assets/a3061715-a1c0-4c54-a57f-4beaab525dcb" />
<img width="806" height="441" alt="Capture d&#39;écran 2026-12-16 145219" src="https://github.com/user-attachments/assets/2a2e3a69-2c60-4e96-a6aa-d83618b6b11f" />
<img width="867" height="170" alt="Capture d&#39;écran 2026-12-16 145247" src="https://github.com/user-attachments/assets/13b6f961-0859-4135-94a7-9f79181d2cce" />


## Étape 3 : Construire l'image
```bash
docker build -t my-wordpress .
```
(À COMPLÉTER : rôle de `-t` et du `.`)

![Build](screenshots/03-build.png)

## Étape 4 : Relancer MySQL avec le .env
```bash
docker rm -f wordpress mysql
docker run -d --name mysql --network wp-net \
  -v mysql_data:/var/lib/mysql \
  --env-file .env \
  mysql:8.0
```
`--env-file .env` remplace tous les `-e`.

![MySQL](screenshots/04-run-mysql.png)

## Étape 5 : Lancer WordPress (restart policy + limite mémoire)
```bash
docker run -d --name wordpress --network wp-net \
  -v wp_data:/var/www/html \
  -p 3000:80 \
  --env-file .env \
  --restart unless-stopped \
  --memory 512m \
  my-wordpress
```
| Option | Rôle |
|---|---|
| `--restart unless-stopped` | (À COMPLÉTER) |
| `--memory 512m` | (À COMPLÉTER) |
| `my-wordpress` | (À COMPLÉTER) |

![WordPress](screenshots/05-run-wordpress.png)

## Étape 6 : Vérifications

### Health check
```bash
docker ps
docker inspect --format '{{.State.Health.Status}}' wordpress
```
Résultat : `healthy`.

![Health](screenshots/06-healthy.png)

### Restart policy
```bash
docker inspect --format '{{.HostConfig.RestartPolicy.Name}}' wordpress
docker kill wordpress
docker ps
```
(À COMPLÉTER : ce que vous avez observé après le `kill`)

![Restart](screenshots/07-restart.png)

### Limite mémoire
```bash
docker stats --no-stream wordpress
```
La colonne LIMIT affiche 512MiB.

![Mémoire](screenshots/08-memory.png)

### Inspection du réseau
```bash
docker network inspect wp-net
```
On voit les deux conteneurs `mysql` et `wordpress` avec leur adresse IP
dans la section `Containers`.

![Réseau](screenshots/09-network.png)

## Résultat final
![WordPress fonctionnel](screenshots/10-final.png)

ERREUR RENCONTREE : 

ERREUR 1 :
Lors de la vérification du site WordPress, j'ai rencontré une erreur de connexion

SCREEN ERREUR :
<img width="882" height="602" alt="Capture d&#39;écran 2026-12-16 150336" src="https://github.com/user-attachments/assets/65d494e2-6f69-423d-b0e3-fc9068af726e" />

SOLUTION :
Comme une erreur venais de la DATABASE, je me suis demandé si je m'étais pas trompé lors de la saisie des mdp du .env, et après vérification c'étais bien ça, donc je les corrigé et cela à refonctionner.

SCREEN SOLUTION : 
<img width="527" height="460" alt="image" src="https://github.com/user-attachments/assets/e9ebd5d4-b090-4d21-9c45-8cfe6525e592" />

