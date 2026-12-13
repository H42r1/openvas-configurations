# 06. Serveur de fichiers SRV-FICHIERS

Le présent fichier décrit l'installation de SRV-FICHIERS, le serveur de fichiers de la zone des serveurs. La machine héberge un partage Samba 4.6.3 dans un conteneur Docker, fourni par le projet vulhub.

> [!WARNING]
> Samba 4.6.3 est vulnérable à SambaCry (CVE-2017-7494), une exécution de code à distance. La machine ne doit jamais être exposée en dehors du laboratoire.

## Caractéristiques

| Élément         | Valeur                  |
| --------------- | ----------------------- |
| Système         | Ubuntu Server 22.04 LTS |
| Mémoire         | 600 Mo                  |
| Processeurs     | 1                       |
| Disque          | 25 Go                   |
| Réseau          | `LAN-Serveurs`          |
| Adresse IP      | 192.168.1.30/24         |
| Passerelle, DNS | 192.168.1.1 (pfSense)   |

## Installation d'Ubuntu Server

Installer Ubuntu Server 22.04 LTS avec les options par défaut. À l'écran *SSH Setup*, cocher *Install OpenSSH server*, pour administrer la machine depuis CLIENT-DEBIAN (règle 5 de `LANSecurite` dans [03-pfsense.md](03-pfsense.md)).

## Configuration réseau

La zone des serveurs n'a pas de serveur DHCP. L'adresse se fixe donc avec Netplan.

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
        - 192.168.1.30/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 192.168.1.1
```

```bash
sudo chmod 600 /etc/netplan/60-enp0s3.yaml
sudo netplan try
sudo netplan apply
```

## Installation de Docker

Installer Docker Engine et le greffon Compose en suivant la documentation officielle de Docker, méthode du dépôt `apt` (https://docs.docker.com/engine/install/ubuntu/).

## Service Samba

Le dépôt vulhub (https://github.com/vulhub/vulhub) rassemble des environnements Docker vulnérables, prêts à l'emploi. Son dossier `samba/CVE-2017-7494` contient le fichier compose et la configuration de Samba utilisés ici.

```bash
cd ~
git clone https://github.com/vulhub/vulhub.git
cd vulhub/samba/CVE-2017-7494
```

### Fichier `docker-compose.yml`

Ajouter la ligne `restart: unless-stopped` sous la ligne `tty: true`, pour relancer le conteneur au démarrage de la machine. Le fichier devient le suivant.

```yaml
version: '2'
services:
 samba:
   image: vulhub/samba:4.6.3
   tty: true
   restart: unless-stopped
   volumes:
    - ./smb.conf:/usr/local/samba/etc/smb.conf
   ports:
    - "445:445"
    - "6699:6699"
```

| Élément        | Valeur                |
| -------------- | --------------------- |
| Image          | `vulhub/samba:4.6.3`  |
| Version        | Samba 4.6.3           |
| Ports publiés  | 445 (SMB) et 6699     |

### Fichier `smb.conf`

Le fichier fourni par vulhub reste inchangé.

```ini
[global]
    map to guest = Bad User
    server string = Samba Server Version %v
    guest account = nobody

[myshare]
    path = /home/share
    read only = no
    guest ok = yes
    guest only = yes
```

Le partage `myshare` est accessible en écriture, sans authentification. La vulnérabilité SambaCry suppose justement un partage accessible en écriture, dans lequel un attaquant dépose une bibliothèque partagée avant de la faire charger par le serveur.

### Démarrage

```bash
sudo docker compose up -d
sudo docker ps
```

Compose peut signaler que l'attribut `version` est obsolète. L'avertissement est sans conséquence.

## Vérification

```bash
sudo docker exec $(sudo docker ps -q --filter ancestor=vulhub/samba:4.6.3) smbd -V
```

Le résultat attendu est `Version 4.6.3`.

Depuis le reste du laboratoire, pfSense limite l'accès au partage. Les postes de LANUtilisateurs atteignent le port 445 de SRV-FICHIERS. SRV-OPENVAS atteint tous les ports.

## Suite

[07-ws-agent.md](07-ws-agent.md) - installation et préparation du poste Windows WS-AGENT.
