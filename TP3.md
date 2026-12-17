# TP 3 – Séance 4 : Application multi-services avec Docker Compose

**Cours :** Introduction au Cloud Computing – L3 SI (RIST & BDGL)
**Binôme :** SORO – VICTOIRE
**Date :** 30/11/2026

## Sommaire

- [Objectif et architecture](#objectif-et-architecture)
- [Partie 0 – Préparer la VM](#partie-0--préparer-la-vm)
- [Partie 1 – Décrire et lancer l'application](#partie-1--décrire-et-lancer-lapplication)
- [Partie 2 – Vérifier la persistance](#partie-2--vérifier-la-persistance)
- [Partie 3 – Brancher l'API sur la base et le stockage](#partie-3--brancher-lapi-sur-la-base-et-le-stockage)
- [Partie 4 – Sortir les secrets et nettoyer](#partie-4--sortir-les-secrets-et-nettoyer)
- [Difficultés rencontrées](#difficultés-rencontrées)
- [Annexe – Fichiers de l'application](#annexe--fichiers-de-lapplication)
- [Livrables du dépôt](#livrables-du-dépôt)
- [Conclusion](#conclusion)

---

## Objectif et architecture

Assembler une application de trois services (API Flask, base PostgreSQL 17, stockage objet MinIO compatible S3) décrite dans un seul fichier `docker-compose.yml`, comprendre le réseau et les volumes Compose, vérifier la persistance des données et sortir les secrets du dépôt Git.

![Architecture réelle du TP](captures/architecture-reelle.png)
*Figure 1 – Architecture réelle du TP (adresses IP et ports observés).*

| Service | Image | Rôle | Port publié |
|---|---|---|---|
| `api` | construite depuis `./api` | reçoit les requêtes, écrit en base et dans le stockage | 5000 |
| `db` | `postgres:17` | données structurées (table `fichiers`) | aucun |
| `minio` | `cgr.dev/chainguard/minio` | stockage objet compatible S3 (bucket `fichiers`) | 9001 (console) |

---

## Partie 0 – Préparer la VM

### Commandes

PowerShell (hôte) :

```powershell
$env:Path += ";C:\Program Files\Oracle\VirtualBox"
VBoxManage controlvm ubuntu-srv acpipowerbutton
VBoxManage modifyvm ubuntu-srv --memory 3072
VBoxManage modifyvm ubuntu-srv --natpf1 "minio,tcp,127.0.0.1,9001,,9001"
VBoxManage modifyvm ubuntu-srv --natpf1 "api,tcp,127.0.0.1,5000,,5000"
VBoxManage startvm ubuntu-srv --type headless
ssh -p 2222 etudiant@127.0.0.1
```

VM ubuntu-srv :

```bash
docker rm -f $(docker ps -aq) 2>/dev/null
mkdir -p ~/tp3 && cp -r ~/api ~/tp3/api && cd ~/tp3
docker pull postgres:17
docker pull cgr.dev/chainguard/minio:latest
```

### Résultat

![VBoxManage et connexion SSH](captures/p0-1-vboxmanage-ssh.png)
*Capture 1 – Configuration de la VM et connexion SSH.*

Les deux messages d'erreur de la capture sont normaux : la VM était déjà éteinte (`Machine 'ubuntu-srv' is not currently running`) et la règle `api` (port 5000) existait déjà depuis le TP 2 (`A NAT rule of this name already exists`). La mémoire est passée à 3072 Mo, la règle `minio` (9001) a été ajoutée, la VM a démarré et la connexion SSH a réussi.

![Téléchargement des images](captures/p0-2-docker-pull.png)
*Capture 2 – `docker pull postgres:17` et `docker pull cgr.dev/chainguard/minio:latest`.*

![docker images](captures/p0-3-docker-images.png)
*Capture 3 – Les deux images sont présentes : `postgres:17` (671 Mo) et `cgr.dev/chainguard/minio:latest` (236 Mo).*

L'image MinIO de Chainguard est joignable : l'annexe A (SeaweedFS) n'a pas été nécessaire.

---

## Partie 1 – Décrire et lancer l'application

### 1.1 Le fichier Compose

Le fichier `docker-compose.yml` décrit trois services (`api`, `db`, `minio`) et deux volumes nommés (`db-data`, `minio-data`). Seuls l'API (5000) et la console MinIO (9001) sont publiés. Le service `db` a un `healthcheck` (`pg_isready`) et l'API dépend de `db` avec `condition: service_healthy`.

#### Contenu du fichier `docker-compose.yml` (version utilisée en parties 1 à 3)

```yaml
services:
  api:
    build: ./api
    ports: ["5000:5000"]
    environment:
      BINOME: "SORO-VICTOIRE"
      DATABASE_URL: postgresql://app:app_mdp@db:5432/app
      S3_ENDPOINT: http://minio:9000
      S3_ACCESS_KEY: tp3admin
      S3_SECRET_KEY: tp3-secret-123
      S3_BUCKET: fichiers
    depends_on:
      db:
        condition: service_healthy
      minio:
        condition: service_started

  db:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app_mdp
      POSTGRES_DB: app
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10

  minio:
    image: cgr.dev/chainguard/minio:latest
    user: "0:0"
    command: ["server", "/data", "--console-address", ":9001"]
    environment:
      MINIO_ROOT_USER: tp3admin
      MINIO_ROOT_PASSWORD: tp3-secret-123
    ports: ["9001:9001"]
    volumes:
      - minio-data:/data

volumes:
  db-data:
  minio-data:
```

Explication des éléments principaux :

| Élément | Rôle |
|---|---|
| `api.build: ./api` | construit l'image de l'API à partir du `Dockerfile` du dossier `api/` |
| `api.ports: ["5000:5000"]` | publie l'API sur le port 5000 de la VM |
| `api.environment` | configuration lue par `app.py` : adresse de la base (`db`), du stockage (`minio`), clés et nom du bucket |
| `api.depends_on` | l'API attend que `db` soit `healthy` et que `minio` soit démarré |
| `db.image: postgres:17` | base de données PostgreSQL 17 |
| `db.volumes: db-data` | volume nommé qui conserve les données de la base |
| `db.healthcheck` | `pg_isready` toutes les 5 s (10 essais) : détermine quand `db` est « healthy » |
| `db` sans `ports` | la base n'est pas publiée : accessible uniquement depuis le réseau Compose |
| `minio.command` | lance le serveur sur `/data` avec la console sur le port 9001 |
| `minio.user: "0:0"` | exécute MinIO en root pour pouvoir écrire dans le volume monté |
| `minio.ports: ["9001:9001"]` | publie uniquement la console web (l'API S3 sur 9000 reste interne) |
| `volumes:` | déclare les deux volumes nommés `db-data` et `minio-data` |

Première erreur rencontrée : `docker compose config -q` signalait
`services.api.depends_on.minio.condition value must be one of 'service_started', 'service_healthy', 'service_completed_successfully'`.

![Erreur de validation du fichier Compose](captures/p1-1-erreur-compose-config.png)
*Capture 4 – Erreur de validation de `docker compose config -q`.*

`cat -A` a révélé la cause : la valeur avait été saisie `services_started` (un « s » en trop).

![cat -A sur le fichier](captures/p1-2-cat-A-services_started.png)
*Capture 5 – `sed -n 1,20p docker-compose.yml | cat -A` : `condition: services_started`.*

Correction : `sed -i 's/services_started/service_started/' docker-compose.yml`, puis `docker compose config -q` n'affiche plus rien.

### 1.2 Lancer et observer

```bash
docker compose config -q
docker compose up -d --build
docker compose ps
docker compose logs --tail 5 minio
curl -s http://localhost:5000
```

![Construction et démarrage](captures/p1-3-up-build-ps.png)
*Capture 6 – `docker compose up -d --build` : réseau `tp3_default` et volumes créés, conteneurs démarrés, `tp3-db-1` est `Healthy`. `docker compose ps` : 3 services `Up`.*

![Logs MinIO et curl](captures/p1-4-logs-minio-curl.png)
*Capture 7 – Logs de MinIO (API sur le port 9000, WebUI sur 9001) et réponse de l'API du TP 2 :*
`{"binome":"SORO-VICTOIRE","conteneur":"c60c99c2f0b6","message":"API fil rouge"}`

À ce stade, l'API est encore celle du TP 2 : elle n'est pas reliée à la base.

### 1.3 Réseau et résolution de noms

```bash
docker network ls | grep tp3
docker network inspect tp3_default --format '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}'
docker compose exec api python -c "import socket; print(socket.gethostbyname('db'), socket.gethostbyname('minio'))"
nc -zv localhost 5432
docker compose exec db psql -U app -d app -c "SELECT version();"
```

![Réseau, DNS, nc et PostgreSQL](captures/p1-5-reseau-dns-nc-psql.png)
*Capture 8 – Réseau `tp3_default`, adresses des conteneurs, résolution des noms depuis l'API, port 5432 refusé et version de PostgreSQL (17.12).*

| Conteneur | Adresse IP sur `tp3_default` |
|---|---|
| `tp3-minio-1` | 172.18.0.2 |
| `tp3-db-1` | 172.18.0.3 |
| `tp3-api-1` | 172.18.0.4 |

Depuis l'API : `gethostbyname('db')` → `172.18.0.3`, `gethostbyname('minio')` → `172.18.0.2`.
`nc -zv localhost 5432` → `Connection refused`.

![Console MinIO](captures/p1-6-console-minio.png)
*Capture 9 – Console MinIO accessible depuis le navigateur de Windows sur http://127.0.0.1:9001.*

### Questions

**Q1. Noms des trois conteneurs et origine du préfixe `tp3` ?**
Les conteneurs s'appellent `tp3-api-1`, `tp3-db-1` et `tp3-minio-1`. Compose les nomme `<projet>-<service>-<numéro>`. Le nom du projet est par défaut celui du **dossier** contenant le `docker-compose.yml`, ici `~/tp3`. Il peut être changé avec `-p` ou avec `name:` dans le fichier. Le réseau (`tp3_default`) et les volumes (`tp3_db-data`, `tp3_minio-data`) portent le même préfixe.

**Q2. Adresses IP des services et résolution de `db` ?**
`tp3-minio-1` : 172.18.0.2, `tp3-db-1` : 172.18.0.3, `tp3-api-1` : 172.18.0.4 (sous-réseau 172.18.0.0/16). Depuis l'API, le nom `db` se résout en 172.18.0.3 (et `minio` en 172.18.0.2), c'est-à-dire l'adresse du conteneur `tp3-db-1`, grâce au serveur DNS interne de Docker qui associe chaque nom de service à l'IP de son conteneur. On n'écrit donc jamais d'adresse IP en dur : elles changent à chaque recréation, les noms restent.

**Q3. Le port 5432 est-il joignable depuis la VM ? Pourquoi ? Est-ce un bon choix ?**
Non : `nc -zv localhost 5432` échoue (*Connection refused*). Le service `db` n'a **aucune** entrée `ports:`, donc rien n'est publié sur la VM : PostgreSQL n'est joignable que depuis les autres conteneurs du réseau Compose (`docker compose ps` affiche `5432/tcp` sans flèche `->`). C'est un bon choix de sécurité : la base n'est pas exposée et la surface d'attaque se réduit à l'API. C'est le même principe qu'un **sous-réseau privé** dans le cloud (VPC / VNet) : la base de données n'a pas d'IP publique et seul le niveau applicatif peut l'atteindre.

**Q4. Rôle du healthcheck et de `service_healthy` ?**
Le healthcheck exécute `pg_isready` toutes les 5 s et marque `db` « healthy » seulement quand PostgreSQL accepte réellement des connexions. `depends_on: condition: service_healthy` retient le démarrage de l'API jusqu'à ce moment. Sans cela, Compose démarrerait l'API dès que le conteneur `db` est *lancé* (pas *prêt*) : PostgreSQL initialise encore ses fichiers, l'API tenterait de se connecter trop tôt, recevrait *connection refused* et pourrait planter ou redémarrer en boucle.

---

## Partie 2 – Vérifier la persistance

```bash
docker compose exec db psql -U app -d app -c "CREATE TABLE test (msg TEXT); INSERT INTO test VALUES ('bonjour TP3');"
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"

docker compose down
docker compose ps -a
docker volume ls | grep tp3
docker compose up -d
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
```

![Persistance avec down puis up](captures/p2-1-persistance-down-up.png)
*Capture 10 – Création de la table, `docker compose down` (conteneurs et réseau supprimés, `docker compose ps -a` vide, **volumes conservés**), puis `up -d` : la ligne `bonjour TP3` est retrouvée.*

### Où Docker range le volume

```bash
docker volume inspect tp3_db-data --format '{{.Mountpoint}}'
sudo du -sh $(docker volume inspect tp3_db-data --format '{{.Mountpoint}}')
docker system df -v | grep tp3
```

![Localisation du volume et `down -v`](captures/p2-2-volume-localisation.png)
*Capture 11 – Point de montage `/var/lib/docker/volumes/tp3_db-data/_data`, 47 Mo (`du`), `tp3_db-data` 48,42 Mo et `tp3_minio-data` 19,83 ko (`docker system df -v`).*

### `down -v`

![Après down -v](captures/p2-3-down-v-table-absente.png)
*Capture 12 – `docker compose down -v` : conteneurs, volumes `tp3_db-data` et `tp3_minio-data` et réseau supprimés. Après `up -d` : `docker volume ls | grep tp3` ne renvoie rien, et `SELECT * FROM test;` donne `ERROR: relation "test" does not exist` : les données ont été perdues.*

### Questions

**Q1. Tableau récapitulatif**

| Commande | Conteneurs | Réseau | Volumes | Ligne « bonjour TP3 » |
|---|---|---|---|---|
| `docker compose down` | supprimés | supprimé | **conservés** | **conservée** (retrouvée après `up`) |
| `docker compose down -v` | supprimés | supprimé | **supprimés** | **perdue** (la table `test` n'existe plus) |

**Q2. Où se trouvent physiquement les données de PostgreSQL ? Équivalent cloud ?**
Sur le disque de la VM, dans le volume nommé `tp3_db-data`, à l'emplacement `/var/lib/docker/volumes/tp3_db-data/_data` (47 Mo occupés), monté dans le conteneur sur `/var/lib/postgresql/data`. L'équivalent cloud d'un volume attaché à un serveur est le **stockage bloc** : Amazon EBS, Azure Managed Disks, Google Persistent Disk.

**Q3. Pourquoi ne jamais lancer `down -v` en production sans sauvegarde ?**
`-v` supprime les volumes, donc **définitivement** les données (base, fichiers) : il n'y a ni corbeille ni annulation. Sans sauvegarde, la perte est irréversible. Les conteneurs sont jetables, les données non.

---

## Partie 3 – Brancher l'API sur la base et le stockage

La version 2.0 de l'API (`api/app.py`) stocke le **fichier** dans le bucket MinIO et sa **description** (nom, clé, taille, date) dans PostgreSQL. Elle crée la table et le bucket au démarrage. Dépendances : `flask`, `psycopg[binary]`, `boto3`.

| Méthode et route | Rôle |
|---|---|
| `GET /` | informations sur l'API (version 2.0) |
| `GET /sante` | vérifie la base et le stockage |
| `POST /fichiers` | reçoit un fichier (champ `fichier`), l'écrit dans le bucket, enregistre sa clé en base |
| `GET /fichiers` | liste les fichiers déposés, depuis la base |
| `GET /fichiers/<id>` | renvoie le contenu du fichier, lu dans le bucket |

### 3.1 Reconstruire l'API

```bash
docker compose up -d --build api
docker compose logs api | head -n 5
curl -s http://localhost:5000
curl -s http://localhost:5000/sante
```

La reconstruction a d'abord échoué à cause d'un problème de DNS dans la VM (voir [Difficultés rencontrées](#difficultés-rencontrées)). Après correction :

![Build de l'API réussi](captures/p3-1-build-api-reussi.png)
*Capture 13 – `docker compose up -d --build api` réussi : l'image `tp3-api` est reconstruite avec flask, psycopg et boto3.*

![API v2.0 et santé](captures/p3-2-api-v2-sante.png)
*Capture 14 – Logs « Base et stockage prêts », `GET /` → `"version":"2.0"` et `GET /sante` → `{"base":"ok","stockage":"ok"}`.*

### 3.2 Déposer, lister, lire

```bash
echo "Relevé de notes fictif" > releve.txt
curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers
curl -s -F "fichier=@/etc/hostname" http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers/1
curl -s -F "autre=@releve.txt" http://localhost:5000/fichiers      # erreur volontaire
```

![Dépôt, liste, lecture et erreur volontaire](captures/p3-3-depot-liste-lecture.png)
*Capture 15 – Deux fichiers déposés (id 1 et 2, clés préfixées par un UUID), liste des fichiers, lecture du fichier 1 (`Relevé de notes fictif`) et erreur volontaire `{"erreur":"champ 'fichier' manquant"}`.*

### 3.3 Les deux côtés : PostgreSQL et MinIO

```bash
docker compose exec db psql -U app -d app -c "SELECT id, nom, cle, taille FROM fichiers;"
```

![SELECT dans PostgreSQL](captures/p3-4-select-postgresql.png)
*Capture 16 – Les lignes de la table `fichiers` : mêmes clés que celles renvoyées par l'API.*

<!-- Capture à ajouter : bucket « fichiers » dans la console MinIO (Object Browser), avec les 3 objets.
![Bucket fichiers dans MinIO](captures/minio-bucket.png) -->

### 3.4 Déposer une image depuis Windows

```powershell
dir $env:USERPROFILE\Pictures
curl.exe -F "fichier=@C:\Users\MY-DESKTOP\Pictures\2.jpeg" http://127.0.0.1:5000/fichiers
```

![Images disponibles sous Windows](captures/p3-5-powershell-pictures.png)
*Capture 17 – Choix de l'image `2.jpeg` dans le dossier Images de Windows.*

Un premier envoi est resté sans réponse. Un test `curl.exe -v --max-time 10 http://127.0.0.1:5000/` a confirmé que la redirection du port 5000 fonctionnait (`HTTP/1.1 200 OK`, version 2.0) :

![Test de la redirection du port 5000](captures/p3-6-port-5000-redirection.png)
*Capture 18 – `curl.exe -v` depuis Windows : l'API répond.*

![Dépôt de l'image](captures/p3-7-depot-image-id3.png)
*Capture 19 – `GET /fichiers` (2 fichiers) puis dépôt de `2.jpeg` : `{"cle":"ba63b88198b24e49a4d955a688a8c25d-2.jpeg","id":3,"nom":"2.jpeg","taille":36037}`.*

![Image affichée dans le navigateur](captures/p3-8-photo-navigateur.png)
*Capture 20 – http://127.0.0.1:5000/fichiers/3 : l'image est servie par l'API depuis le bucket MinIO.*

### Questions

**Q1. Pourquoi un `uuid4` devant le nom du fichier ?**
La clé d'un objet est son identifiant unique dans le bucket. L'UUID garantit l'unicité de la clé quel que soit le nom d'origine (par exemple `10194787a6994a9cae79bb1b1a9239d8-releve.txt`). Si deux étudiants déposaient chacun un `photo.jpg` sans préfixe, la seconde écriture **écraserait silencieusement** la première (même clé) : un des deux fichiers serait perdu, et la base aurait deux lignes pointant vers le même objet.

**Q2. Que trouve-t-on dans PostgreSQL et dans MinIO ? Pourquoi pas le fichier dans la base ?**
PostgreSQL contient les **métadonnées** : id, nom d'origine, clé de l'objet, taille, date de dépôt. MinIO contient le **contenu binaire** du fichier, retrouvé grâce à la clé. Mettre les fichiers dans la base la gonflerait (sauvegardes lentes, mémoire et cache saturés, requêtes ralenties) alors qu'elle est conçue pour des données structurées interrogeables. Le stockage objet est fait pour de gros volumes de fichiers : peu coûteux, très scalable, durable et accessible en HTTP.

**Q3. Que changer pour utiliser Amazon S3 ?**
*Dans le code* : uniquement la création du client `boto3.client("s3", ...)` : supprimer `endpoint_url` (ou le rendre optionnel avec `os.environ.get("S3_ENDPOINT")`, `None` = AWS), mettre la vraie `region_name` (ex. `eu-west-3`) et, idéalement, retirer les clés pour utiliser un rôle IAM. Le reste (`put_object`, `get_object`, `head_bucket`) est identique, car MinIO parle l'API S3.
*Dans le Compose* : supprimer le service `minio`, son volume `minio-data` et son `depends_on` ; retirer `S3_ENDPOINT`, remplacer `S3_ACCESS_KEY` et `S3_SECRET_KEY` par les identifiants AWS (ou un rôle IAM) et mettre un `S3_BUCKET` unique à l'échelle mondiale.

**Q4. Pourquoi `initialiser()` attend-elle les services malgré `depends_on` ?**
`depends_on` ne règle que l'ordre de démarrage dans Compose. Pour `minio`, la condition est seulement `service_started` : le conteneur est lancé, pas forcément prêt à répondre. Même avec `service_healthy`, un service peut redémarrer ou être indisponible plus tard, et dans le cloud (autres orchestrateurs, base managée) `depends_on` n'existe pas. Une application robuste doit donc **réessayer** elle-même ses connexions au démarrage (boucle de 30 essais espacés de 2 s).

---

## Partie 4 – Sortir les secrets et nettoyer

```bash
cat > .env <<'EOF'
POSTGRES_PASSWORD=app_mdp
MINIO_ROOT_PASSWORD=tp3-secret-123
EOF
chmod 600 .env
echo ".env" >> .gitignore

sed -i 's/app_mdp/${POSTGRES_PASSWORD}/g; s/tp3-secret-123/${MINIO_ROOT_PASSWORD}/g' docker-compose.yml
grep -n 'PASSWORD\|SECRET\|DATABASE_URL' docker-compose.yml
docker compose config | grep -n 'PASSWORD\|SECRET'
docker compose up -d && curl -s http://localhost:5000/sante

docker compose down
docker volume ls | grep tp3
```

Dans `docker-compose.yml`, `app_mdp` est remplacé par `${POSTGRES_PASSWORD}` (service `db` et `DATABASE_URL`) et `tp3-secret-123` par `${MINIO_ROOT_PASSWORD}` (service `minio` et `S3_SECRET_KEY`). Le fichier `.env` est dans `.gitignore` ; un `.env.example` sans vraies valeurs est fourni au dépôt.

Contenu final de `docker-compose.yml` après remplacement des mots de passe par des variables :

```yaml
services:
  api:
    build: ./api
    ports: ["5000:5000"]
    environment:
      BINOME: "SORO-VICTOIRE"
      DATABASE_URL: postgresql://app:${POSTGRES_PASSWORD}@db:5432/app
      S3_ENDPOINT: http://minio:9000
      S3_ACCESS_KEY: tp3admin
      S3_SECRET_KEY: ${MINIO_ROOT_PASSWORD}
      S3_BUCKET: fichiers
    depends_on:
      db:
        condition: service_healthy
      minio:
        condition: service_started

  db:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: app
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10

  minio:
    image: cgr.dev/chainguard/minio:latest
    user: "0:0"
    command: ["server", "/data", "--console-address", ":9001"]
    environment:
      MINIO_ROOT_USER: tp3admin
      MINIO_ROOT_PASSWORD: ${MINIO_ROOT_PASSWORD}
    ports: ["9001:9001"]
    volumes:
      - minio-data:/data

volumes:
  db-data:
  minio-data:
```

Contenu du fichier `.env.example` fourni au dépôt (le vrai `.env` n'est pas versionné) :

```text
POSTGRES_PASSWORD=changez_moi
MINIO_ROOT_PASSWORD=changez_moi
```

![Création de .env et remplacement dans le Compose](captures/p4-1-env-sed-config-sante.png)
*Capture 21 – `.env` créé (droits 600) et ajouté à `.gitignore` ; les 4 mots de passe du Compose sont remplacés par des références `${...}` (lignes 7, 10, 23 et 40) ; `docker compose config` affiche les valeurs réelles ; `/sante` répond `{"base":"ok","stockage":"ok"}`.*

![docker compose down](captures/p4-2-down.png)
*Capture 22 – `docker compose down` : conteneurs et réseau supprimés.*

![Volumes conservés](captures/p4-3-volumes-conserves.png)
*Capture 23 – `docker volume ls | grep tp3` : `tp3_db-data` et `tp3_minio-data` sont conservés pour la séance 6.*

### Questions

**Q1. Que montre `docker compose config` à la place de `${POSTGRES_PASSWORD}` ? Le secret a-t-il disparu de la machine ?**
Il affiche les **valeurs réelles** (`app_mdp`, `tp3-secret-123`) : Compose a lu `.env` et substitué les variables. Le secret n'a disparu que du **dépôt Git**. Il existe toujours sur la machine : dans `.env`, dans la sortie de `docker compose config` et dans les variables d'environnement des conteneurs (`docker inspect`). Le fichier `.env` doit donc être protégé (`chmod 600`) et ne jamais être versionné.

**Q2. Deux solutions plus sûres qu'un fichier `.env` ?**
1. Un **gestionnaire de secrets managé** : AWS Secrets Manager (ou SSM Parameter Store), Azure Key Vault, Google Secret Manager. Secrets chiffrés, accès journalisés, rotation automatique.
2. Une **identité managée / un rôle IAM** (rôle d'instance AWS, managed identity Azure) : l'application obtient des identifiants temporaires sans qu'aucun mot de passe ne soit stocké.

---

## Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| `condition value must be one of 'service_started'...` | faute de frappe (`services_started`) | correction avec `sed`, puis `docker compose config -q` |
| `app.py` collé dans la console VirtualBox corrompu (101 lignes au lieu de 109, `(ident)` sans virgule) | la console perd ou déforme des caractères sur un long collage | fichier recréé, puis vérifié avec `wc -l`, `py_compile` et `grep` |
| `no configuration file provided: not found` | commande lancée hors de `~/tp3` après une reconnexion SSH | `cd ~/tp3` |
| `failed to resolve source metadata ... lookup registry-1.docker.io ... i/o timeout` | DNS de la VM (192.168.100.1) en panne alors que le ping vers 8.8.8.8 fonctionnait | `sudo resolvectl dns enp0s3 8.8.8.8 1.1.1.1`, puis nouvelle construction |
| `curl.exe: command not found` | commande Windows tapée dans la VM | exécutée dans un PowerShell Windows |

### Panne de DNS (détail)

![Échec du build : DNS](captures/d-1-erreur-dns-build.png)
*Capture 24 – Le build échoue : `lookup registry-1.docker.io on 127.0.0.53:53: i/o timeout`.*

![getent vide et ping](captures/d-2-getent-vide-ping.png)
*Capture 25 – `getent hosts registry-1.docker.io` ne renvoie rien. `ping 8.8.8.8` répond : la VM a Internet, seul le DNS est en cause.*

![resolvectl status](captures/d-3-resolvectl.png)
*Capture 26 – `resolvectl status` : la VM utilise le serveur DNS `192.168.100.1`.*

![DNS réparé](captures/d-4-dns-repare.png)
*Capture 27 – Après `sudo resolvectl dns enp0s3 8.8.8.8 1.1.1.1`, `registry-1.docker.io` et `google.com` se résolvent.*

---

## Annexe – Fichiers de l'application

### `api/Dockerfile`

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

### `api/requirements.txt`

```text
flask>=3,<4
psycopg[binary]>=3.2,<4
boto3>=1.34,<2
```

### `api/app.py` (version 2.0)

```python
import os
import time
import uuid

import boto3
import psycopg
from botocore.exceptions import ClientError
from flask import Flask, Response, jsonify, request

DATABASE_URL = os.environ["DATABASE_URL"]
BUCKET = os.environ.get("S3_BUCKET", "fichiers")

s3 = boto3.client(
    "s3",
    endpoint_url=os.environ["S3_ENDPOINT"],
    aws_access_key_id=os.environ["S3_ACCESS_KEY"],
    aws_secret_access_key=os.environ["S3_SECRET_KEY"],
    region_name="us-east-1",
)
app = Flask(__name__)


def connexion():
    return psycopg.connect(DATABASE_URL, autocommit=True)


def initialiser():
    """Crée la table et le bucket, en attendant que la base et le stockage répondent."""
    for _ in range(30):
        try:
            with connexion() as c:
                c.execute(
                    """CREATE TABLE IF NOT EXISTS fichiers (
                           id SERIAL PRIMARY KEY,
                           nom TEXT NOT NULL,
                           cle TEXT NOT NULL,
                           taille INTEGER NOT NULL,
                           depose_le TIMESTAMP DEFAULT now())"""
                )
            try:
                s3.head_bucket(Bucket=BUCKET)
            except ClientError:
                s3.create_bucket(Bucket=BUCKET)
            print("Base et stockage prêts", flush=True)
            return
        except Exception as erreur:
            print(f"En attente des services : {erreur}", flush=True)
            time.sleep(2)
    raise RuntimeError("Base ou stockage injoignable")


@app.get("/")
def accueil():
    return jsonify(message="API fil rouge", version="2.0",
                   binome=os.environ.get("BINOME", "inconnu"))


@app.get("/sante")
def sante():
    with connexion() as c:
        c.execute("SELECT 1")
    s3.head_bucket(Bucket=BUCKET)
    return jsonify(base="ok", stockage="ok")


@app.post("/fichiers")
def deposer():
    fichier = request.files.get("fichier")
    if fichier is None or fichier.filename == "":
        return jsonify(erreur="champ 'fichier' manquant"), 400
    donnees = fichier.read()
    cle = f"{uuid.uuid4().hex}-{fichier.filename}"
    s3.put_object(Bucket=BUCKET, Key=cle, Body=donnees,
                  ContentType=fichier.mimetype or "application/octet-stream")
    with connexion() as c:
        ligne = c.execute(
            "INSERT INTO fichiers (nom, cle, taille) VALUES (%s, %s, %s) RETURNING id",
            (fichier.filename, cle, len(donnees)),
        ).fetchone()
    return jsonify(id=ligne[0], nom=fichier.filename, cle=cle, taille=len(donnees)), 201


@app.get("/fichiers")
def lister():
    with connexion() as c:
        lignes = c.execute(
            "SELECT id, nom, cle, taille, depose_le FROM fichiers ORDER BY id"
        ).fetchall()
    return jsonify([
        {"id": l[0], "nom": l[1], "cle": l[2], "taille": l[3],
         "depose_le": l[4].isoformat()}
        for l in lignes
    ])


@app.get("/fichiers/<int:ident>")
def telecharger(ident):
    with connexion() as c:
        ligne = c.execute("SELECT cle FROM fichiers WHERE id = %s", (ident,)).fetchone()
    if ligne is None:
        return jsonify(erreur="fichier introuvable"), 404
    objet = s3.get_object(Bucket=BUCKET, Key=ligne[0])
    return Response(objet["Body"].read(), mimetype=objet["ContentType"])


initialiser()

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

---

## Livrables du dépôt

```text
.
├── README.md
├── TP3.md                 # ce compte rendu
├── docker-compose.yml
├── .gitignore             # contient .env
├── .env.example           # modèle sans vraies valeurs
├── captures/              # captures d'écran du compte rendu
└── api/
    ├── Dockerfile
    ├── app.py
    ├── requirements.txt
    └── .dockerignore
```

Le fichier `.env` n'est **pas** versionné.

## Conclusion

Compose permet de décrire et de lancer en une commande une application de trois services reliés par un réseau privé avec résolution de noms. Les volumes nommés assurent la persistance au-delà du cycle de vie des conteneurs : `down` conserve les données, `down -v` les détruit. Le stockage objet sépare les fichiers (MinIO) de leurs métadonnées (PostgreSQL), et les secrets sortent du dépôt grâce à `.env`. Les mêmes principes se transposent au cloud : sous-réseau privé, stockage bloc (EBS), stockage objet (S3), base managée et gestionnaire de secrets.
