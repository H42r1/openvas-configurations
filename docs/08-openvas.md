# 08. Scanner de vulnérabilités SRV-OPENVAS

Le présent fichier décrit l'installation de SRV-OPENVAS, qui héberge Greenbone Community Edition (OpenVAS) dans la zone de sécurité, puis la préparation des scans. L'interface web de Greenbone se consulte depuis CLIENT-DEBIAN.

## Caractéristiques

| Élément         | Valeur                  |
| --------------- | ----------------------- |
| Système         | Ubuntu Server 22.04 LTS |
| Mémoire         | 4 096 Mo                |
| Processeurs     | 3                       |
| Disque          | 90 Go                   |
| Réseau          | `VLAN-Securite`         |
| Adresse IP      | 192.168.4.10/24         |
| Passerelle, DNS | 192.168.4.1 (pfSense)   |

La documentation de Greenbone demande au minimum 2 processeurs, 4 Go de mémoire et 20 Go de disque libre, et recommande 4 processeurs, 8 Go et 60 Go. La configuration du laboratoire respecte le minimum.

## Installation d'Ubuntu Server

Installer Ubuntu Server 22.04 LTS avec les options par défaut. À l'écran *SSH Setup*, cocher *Install OpenSSH server*.

## Configuration réseau

Désactiver d'abord la configuration réseau de cloud-init, qui active le DHCP dans `/etc/netplan/50-cloud-init.yaml`.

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
        - 192.168.4.10/24
      routes:
        - to: default
          via: 192.168.4.1
      nameservers:
        addresses:
          - 192.168.4.1
```

Le nom `enp0s3` correspond à une carte branchée sur l'adaptateur 1, comme décrit dans [01-virtualbox.md](01-virtualbox.md). Dans le laboratoire, SRV-OPENVAS utilise l'adaptateur 2, d'où le nom `enp0s8` et le fichier `60-enp0s8.yaml`. La commande `ip link` affiche le nom réel de l'interface.

Le serveur DNS est pfSense, seule destination DNS autorisée pour la zone de sécurité (règle 2 de `LANSecurite` dans [03-pfsense.md](03-pfsense.md)).

```bash
sudo chmod 600 /etc/netplan/60-enp0s3.yaml
sudo netplan try
sudo netplan apply
```

## Installation de Greenbone Community Edition

L'installation suit le guide officiel *Greenbone Community Containers* (https://greenbone.github.io/docs/latest/22.4/container/). Les services de Greenbone y tournent chacun dans un conteneur Docker, orchestrés par un fichier `compose.yaml`. Le guide cite Ubuntu 24.04 LTS parmi les distributions prises en charge. Le laboratoire fonctionne néanmoins sous Ubuntu 22.04 LTS.

Toutes les commandes de cette section se lancent en root, et le dossier d'installation est donc `/root/greenbone-community-container`.

```bash
sudo -i
```

### Prérequis

Installer les dépendances, puis Docker Engine et le greffon Compose en suivant la documentation officielle de Docker, méthode du dépôt `apt` (https://docs.docker.com/engine/install/ubuntu/).

```bash
apt install ca-certificates curl gnupg
```

### Script d'installation

Greenbone fournit un script qui télécharge le fichier `compose.yaml`, récupère les images et démarre les conteneurs.

```bash
curl -f -O https://greenbone.github.io/docs/latest/_static/setup-and-start-greenbone-community-edition.sh
chmod u+x setup-and-start-greenbone-community-edition.sh
./setup-and-start-greenbone-community-edition.sh
```

Le premier démarrage télécharge les images et charge les flux de données (*feeds*), ce qui prend du temps.

### Mot de passe de l'administrateur

Greenbone crée un utilisateur `admin` avec un mot de passe par défaut. Le remplacer immédiatement.

```bash
cd /root/greenbone-community-container
docker compose -f compose.yaml exec -u gvmd gvmd gvmd --user=admin --new-password='<mot_de_passe>'
```

Remplacer `<mot_de_passe>` par un mot de passe de son choix.

### Exposition de l'interface web

Par défaut, l'interface web n'écoute que sur la machine elle-même (`127.0.0.1`). Pour la rendre accessible depuis CLIENT-DEBIAN, modifier les ports du service `nginx` dans `compose.yaml`.

```bash
cd /root/greenbone-community-container
nano compose.yaml
```

```yaml
  nginx:
    ports:
      - 0.0.0.0:443:443
      - 0.0.0.0:9392:9392
```

Appliquer la modification.

```bash
docker compose -f compose.yaml up -d
```

L'interface web s'ouvre alors depuis CLIENT-DEBIAN, à l'adresse https://192.168.4.10. Le certificat est autosigné, et le navigateur affiche un avertissement à accepter.

### Suivi de la synchronisation des flux

Les scans ne donnent de résultats complets qu'une fois tous les flux chargés. Les journaux de `gvmd` permettent de suivre leur chargement.

```bash
cd /root/greenbone-community-container
docker compose -f compose.yaml logs -f gvmd
docker compose -f compose.yaml logs gvmd | grep -iE "succeeded|done|finished|updated [0-9]"
```

L'état des flux s'affiche aussi dans l'interface web, dans *Administration > Feed Status*.

### Démarrage automatique

Un service systemd démarre les conteneurs de Greenbone au démarrage de la machine, une fois Docker et le réseau prêts.

```bash
which docker
nano /etc/systemd/system/greenbone.service
```

Le chemin donné par `which docker` doit correspondre à celui des lignes `ExecStart` et `ExecStop`.

```ini
[Unit]
Description=Greenbone Community Edition (OpenVAS)
Requires=docker.service
After=docker.service network-online.target
Wants=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/root/greenbone-community-container
ExecStart=/usr/bin/docker compose -f compose.yaml up -d
ExecStop=/usr/bin/docker compose -f compose.yaml stop
TimeoutStartSec=0

[Install]
WantedBy=multi-user.target
```

```bash
systemctl enable docker
systemctl daemon-reload
systemctl enable --now greenbone.service
```

## Préparation des scans

Les éléments suivants se créent dans l'interface web de Greenbone, depuis CLIENT-DEBIAN.

### Identifiants

Les scans sont authentifiés. Chaque cible reçoit un identifiant, qui permet à OpenVAS de se connecter à la machine et d'en lire la configuration. Les identifiants se créent dans *Configuration > Credentials*, avec le type *Username + Password*.

| Nom            | Compte utilisé | Machine                                           |
| -------------- | -------------- | ------------------------------------------------- |
| `FW_PFSENSE`   | `svc-openvas`  | pfSense, compte décrit dans [03-pfsense.md](03-pfsense.md)     |
| `SRV_FICHIERS` | `fichiers`     | SRV-FICHIERS                                      |
| `SRV_MAIL`     | `srvmail`      | SRV-MAIL                                          |
| `SRV_OPENVAS`  | `openvas`      | SRV-OPENVAS                                       |
| `SRV_WEB`      | `web`          | SRV-WEB                                           |
| `WS-Agent`     | `svc-openvas`  | WS-AGENT, compte décrit dans [07-ws-agent.md](07-ws-agent.md)   |

Les comptes des serveurs Ubuntu sont ceux créés à l'installation de chaque système.

![01-credentials](../images/08-openvas/01-credentials.png)

### Cibles

Les cibles se créent dans *Configuration > Targets*. Toutes utilisent la liste de ports *All IANA assigned TCP*.

| Nom               | Hôtes          | Identifiant                 |
| ----------------- | -------------- | --------------------------- |
| `FW_PFSENSE`      | 192.168.4.1    | SSH, `FW_PFSENSE`           |
| `LAN_UTILISATEUR` | 192.168.2.0/24 | SMB (NTLM), `WS-Agent`      |
| `SRV_FICHIERS`    | 192.168.1.30   | SSH, `SRV_FICHIERS`         |
| `SRV_MAIL`        | 192.168.1.20   | SSH, `SRV_MAIL`             |
| `SRV_OPENVAS`     | 192.168.4.10   | SSH, `SRV_OPENVAS`          |
| `SRV_WEB`         | 192.168.3.10   | SSH, `SRV_WEB`              |

La cible `LAN_UTILISATEUR` couvre tout le sous-réseau des utilisateurs. WS-AGENT y est donc analysé quelle que soit l'adresse que lui attribue le serveur DHCP.

![02-targets](../images/08-openvas/02-targets.png)

### Tâches

Les tâches se créent dans *Scans > Tasks*, une par cible, avec les paramètres suivants.

| Paramètre     | Valeur             |
| ------------- | ------------------ |
| Scan Config   | *Full and fast*    |
| Min QoD       | 70 %               |

Le seuil de qualité de détection (QoD) de 70 % écarte des rapports les résultats les moins fiables, notamment ceux fondés sur la seule bannière d'un service.

## Suite

Le dépôt [openvas-priorisation](https://github.com/H42r1/openvas-priorisation) contient le script qui priorise les vulnérabilités relevées par ces scans.
