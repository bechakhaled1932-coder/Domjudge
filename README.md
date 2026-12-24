# Code Clash – Plateforme DOMjudge
 
Déploiement de [DOMjudge](https://www.domjudge.org/) avec Docker Compose pour **Code Clash**, la compétition de programmation du club ACM ENISo (École Nationale d'Ingénieurs de Sousse). La plateforme a tourné sur une VM Ubuntu Server et a accueilli environ 100 participants en 2026.
 
## Architecture
 
```mermaid
flowchart LR
    P[Participants et jury] -->|HTTP, port 8080| D
    subgraph VM[VM Ubuntu Server - VMware, réseau en mode pont]
        D[domserver<br/>interface web et API]
        J[judgehost<br/>compile et exécute les soumissions]
        M[(MariaDB<br/>volume mariadb_data)]
        J -->|API| D
        D --> M
    end
```
 
| Service | Image | Rôle |
| --- | --- | --- |
| `mariadb` | `mariadb` | Base de données, stockée dans un volume persistant |
| `domserver` | `domjudge/domserver:latest` | Interface web et API, exposées sur le port `8080` |
| `judgehost` | `domjudge/judgehost:latest` | Compile, exécute et évalue les soumissions |
 
## Choix de configuration
 
- **VM en mode pont** : la VM a sa propre adresse sur le réseau local, donc les participants y accèdent directement depuis leur machine.
- **`restart: always`** : les services redémarrent automatiquement après un arrêt imprévu ou un redémarrage de la VM.
- **Volume `mariadb_data`** : les données sont conservées quand les conteneurs sont recréés.
- **MariaDB** : `max-connections` à 1000 pour les connexions simultanées, et `max-allowed-packet` à 512 Mo pour les fichiers volumineux.
- **Base non exposée** : seul le port web `8080` est publié.
 
## Prérequis
 
- Une machine ou une VM Linux (ici Ubuntu Server)
- Docker et Docker Compose v2
- Le port `8080` disponible
 
## Installation
 
### 1. Cloner le dépôt et préparer les secrets
 
```bash
git clone https://github.com/bechakhaled1932-coder/Domjudge.git
cd Domjudge
cp .env.example .env
```
 
Remplacer `MYSQL_ROOT_PASSWORD` et `MYSQL_PASSWORD` dans `.env` par des mots de passe forts. Le fichier `.env` ne doit jamais être versionné.
 
### 2. Démarrer la base et le serveur web
 
```bash
docker compose up -d mariadb domserver
docker compose logs -f domserver
```
 
Le premier démarrage prend un peu de temps, car le domserver crée la base de données.
 
### 3. Récupérer les mots de passe générés
 
```bash
# Compte admin de l'interface web
docker exec domjudge-domserver cat /opt/domjudge/domserver/etc/initial_admin_password.secret
 
# Compte du judgehost : le mot de passe est le dernier champ de la ligne
docker exec domjudge-domserver cat /opt/domjudge/domserver/etc/restapi.secret
```
 
Reporter le second mot de passe dans `JUDGEDAEMON_PASSWORD`, dans `.env`.
 
### 4. Démarrer le judgehost
 
```bash
docker compose up -d
docker compose logs -f judgehost
```
 
### 5. Se connecter
 
- Depuis la VM : <http://localhost:8080>
- Depuis le réseau local : `http://<IP-de-la-VM>:8080` (adresse affichée par `ip -4 addr`)
 
Si le pare-feu ufw est actif sur la VM :
 
```bash
sudo ufw allow 8080/tcp
```
 
## Commandes utiles
 
```bash
docker compose ps                   # état des services
docker compose logs -f judgehost    # suivre les évaluations
docker compose restart judgehost    # redémarrer un service
docker compose down                 # arrêter, en gardant les données
docker compose down -v              # ATTENTION : supprime aussi la base
```
 
## Dépannage
 
| Symptôme | Piste |
| --- | --- |
| Le judgehost redémarre en boucle avec une erreur de cgroups | Ajouter `cgroup: host` au service `judgehost`, puis relancer `docker compose up -d` |
| Le judgehost reçoit une erreur `401` | `JUDGEDAEMON_PASSWORD` ne correspond pas au contenu de `restapi.secret` |
| Le domserver n'accède plus à la base après un changement de `.env` | MariaDB garde les mots de passe définis à la création du volume : les changer aussi dans la base |
 
## Sécurité
 
- Aucun mot de passe ne doit être versionné : ils restent dans `.env`.
- Le judgehost tourne en mode `privileged`, nécessaire pour isoler les soumissions. À réserver à une machine dédiée, sur un réseau de confiance.
- L'accès se fait en HTTP. Pour une ouverture sur Internet, placer un reverse proxy HTTPS devant le port `8080`.
 
## Auteur
 
**Khaled Becha**, élève ingénieur à l'ENISo – [GitHub](https://github.com/bechakhaled1932-coder)
 
## Ressources
 
- [Documentation DOMjudge](https://www.domjudge.org/docs/manual/)
- [Images Docker officielles](https://github.com/DOMjudge/domjudge-packaging/tree/main/docker)
 
