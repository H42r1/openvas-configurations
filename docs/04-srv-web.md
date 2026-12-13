# 04. Serveur web SRV-WEB

Le présent fichier décrit l'installation de SRV-WEB, le serveur web de la DMZ. La machine héberge trois services volontairement anciens, chacun dans un conteneur Docker. Il s'agit d'un serveur HTTP Apache, d'un serveur d'applications Tomcat et d'une base de données MySQL.

> [!WARNING]
> Les versions installées comportent des vulnérabilités connues. La machine ne doit jamais être exposée en dehors du laboratoire.

## Caractéristiques

| Élément         | Valeur                  |
| --------------- | ----------------------- |
| Système         | Ubuntu Server 22.04 LTS |
| Mémoire         | 600 Mo                  |
| Processeurs     | 1                       |
| Disque          | 25 Go                   |
| Réseau          | `DMZ`                   |
| Adresse IP      | 192.168.3.10/24         |
| Passerelle, DNS | 192.168.3.1 (pfSense)   |

## Installation d'Ubuntu Server

Installer Ubuntu Server 22.04 LTS avec les options par défaut. À l'écran *SSH Setup*, cocher *Install OpenSSH server*, pour administrer la machine depuis CLIENT-DEBIAN (règle 6 de `LANSecurite` dans [03-pfsense.md](03-pfsense.md)).

## Configuration réseau

La DMZ n'a pas de serveur DHCP. L'adresse se fixe donc avec Netplan.

Le fichier `/etc/netplan/50-cloud-init.yaml`, créé à l'installation, active le DHCP sur l'interface. Désactiver d'abord la configuration réseau de cloud-init, comme l'indique le commentaire de ce fichier, pour qu'elle ne soit pas régénérée.

```bash
echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

Créer ensuite le fichier `/etc/netplan/60-enp0s3.yaml`.

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.3.10/24
      routes:
        - to: default
          via: 192.168.3.1
      nameservers:
        addresses:
          - 192.168.3.1
```

Le serveur DNS est pfSense, seule destination DNS autorisée pour la DMZ (règle 1 de `DMZ`). Netplan exige que le fichier ne soit lisible que par root.

```bash
sudo chmod 600 /etc/netplan/60-enp0s3.yaml
sudo netplan try
sudo netplan apply
```

L'avertissement `Cannot call Open vSwitch` qui peut s'afficher est sans conséquence.

## Installation de Docker

Installer Docker Engine et le greffon Compose en suivant la documentation officielle de Docker, méthode du dépôt `apt` (https://docs.docker.com/engine/install/ubuntu/).

Le laboratoire utilise Docker 29.6.2 et Docker Compose 5.3.1.

## Services vulnérables

| Conteneur     | Image                | Version  | Port |
| ------------- | -------------------- | -------- | ---- |
| `vuln-apache` | `httpd:2.2.34`       | 2.2.34   | 80   |
| `vuln-tomcat` | `tomcat:8.5.20-jre8` | 8.5.20   | 8080 |
| `vuln-mysql`  | `mysql:5.5`          | 5.5.62   | 3306 |

Créer le dossier du projet et son fichier `docker-compose.yml`.

```bash
mkdir -p ~/openvas-lab
cd ~/openvas-lab
nano docker-compose.yml
```

```yaml
services:
  apache-vuln:
    image: httpd:2.2.34
    container_name: vuln-apache
    ports:
      - "80:80"
    restart: unless-stopped

  tomcat-vuln:
    image: tomcat:8.5.20-jre8
    container_name: vuln-tomcat
    ports:
      - "8080:8080"
    restart: unless-stopped

  mysql-vuln:
    image: mysql:5.5
    container_name: vuln-mysql
    environment:
      - MYSQL_ALLOW_EMPTY_PASSWORD=yes
      - MYSQL_ROOT_PASSWORD=<mot_de_passe_root>
    ports:
      - "3306:3306"
    restart: unless-stopped
```

Remplacer `<mot_de_passe_root>` par un mot de passe de son choix. L'option `restart: unless-stopped` relance les conteneurs au démarrage de la machine.

```bash
sudo docker compose up -d
sudo docker ps
```

## Vérification

Chaque service doit répondre avec sa version.

```bash
curl -sI http://localhost | grep Server
curl -s http://localhost:8080 | grep -o 'Apache Tomcat/[0-9.]*' | head -1
sudo docker exec vuln-mysql mysqld --version
```

| Service | Résultat attendu              |
| ------- | ----------------------------- |
| Apache  | `Server: Apache/2.2.34 (Unix)` |
| Tomcat  | `Apache Tomcat/8.5.20`        |
| MySQL   | version `5.5.62`              |

Depuis le reste du laboratoire, pfSense limite l'accès à ces services. Les postes de LANUtilisateurs n'atteignent que Tomcat, sur le port 8080. SRV-OPENVAS atteint les trois ports.

## Suite

[05-srv-mail.md](05-srv-mail.md) - installation de SRV-MAIL et de ses services.
