# TP 3 – Application multi-services avec Docker Compose

**Cours :** Introduction au Cloud Computing – L3 SI (RIST & BDGL) – Séance 4
**Binôme :** SORO – VICTOIRE

Application de trois services décrite dans un seul fichier `docker-compose.yml` :

| Service | Image | Rôle | Port publié |
|---|---|---|---|
| `api` | construite depuis `./api` (Flask) | reçoit les requêtes, écrit en base et dans le stockage | 5000 |
| `db` | `postgres:17` | métadonnées des fichiers (table `fichiers`) | aucun (réseau interne) |
| `minio` | `cgr.dev/chainguard/minio` | stockage objet compatible S3 (bucket `fichiers`) | 9001 (console) |

![Architecture](captures/architecture-reelle.png)

Les trois services partagent un réseau privé créé par Compose. Les données sont conservées dans deux volumes nommés (`db-data`, `minio-data`).

## Contenu du dépôt

```text
.
├── README.md             # ce fichier
├── TP3.md                # compte rendu complet (commandes, sorties, réponses)
├── docker-compose.yml    # description des 3 services
├── .env.example          # modèle des variables secrètes (sans vraies valeurs)
├── .gitignore            # exclut .env
├── captures/             # captures d'écran du compte rendu
└── api/
    ├── Dockerfile
    ├── app.py            # API Flask v2.0
    ├── requirements.txt  # flask, psycopg, boto3
    └── .dockerignore
```

Le fichier `.env` contenant les mots de passe n'est **pas** versionné.

## Lancer l'application

Prérequis : Docker et Docker Compose.

```bash
cp .env.example .env        # puis choisir vos mots de passe
docker compose config -q    # vérifier le fichier
docker compose up -d --build
docker compose ps
```

Arrêter en conservant les données : `docker compose down`.
Tout supprimer, **y compris les volumes** : `docker compose down -v` (jamais en production sans sauvegarde).

## API (version 2.0)

| Méthode et route | Rôle |
|---|---|
| `GET /` | informations sur l'API |
| `GET /sante` | vérifie la base et le stockage |
| `POST /fichiers` | dépose un fichier (champ `fichier`) : contenu dans MinIO, description dans PostgreSQL |
| `GET /fichiers` | liste les fichiers déposés |
| `GET /fichiers/<id>` | renvoie le contenu du fichier |

Exemple :

```bash
curl -s http://localhost:5000/sante
curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers/1
```

Console MinIO : http://127.0.0.1:9001 (identifiants définis dans `.env`).

## Notions illustrées

- réseau Compose et résolution de noms par nom de service (`db`, `minio`) ;
- healthcheck et `depends_on: condition: service_healthy` ;
- persistance avec les volumes (`down` contre `down -v`) ;
- séparation fichiers (stockage objet) et métadonnées (base de données) ;
- secrets sortis du dépôt avec un fichier `.env` ;
- équivalents cloud : sous-réseau privé, stockage bloc (EBS), Amazon S3, base managée, gestionnaire de secrets.

Le compte rendu détaillé, avec les commandes lancées, les sorties obtenues et les réponses aux questions, est dans [TP3.md](TP3.md).
