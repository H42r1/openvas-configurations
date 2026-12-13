# 05. Serveur de messagerie SRV-MAIL

Le présent fichier décrit l'installation de SRV-MAIL, le serveur de messagerie de la zone des serveurs. La machine héberge une chaîne de messagerie complète, répartie en conteneurs Docker. Exim assure l'envoi des messages (SMTP), Dovecot leur consultation (IMAP), et Roundcube fournit le webmail, avec sa base de données MariaDB.

> [!WARNING]
> Les versions installées comportent des vulnérabilités connues, et le serveur SMTP accepte de relayer les messages de n'importe quelle adresse. La machine ne doit jamais être exposée en dehors du laboratoire.

## Caractéristiques

| Élément         | Valeur                  |
| --------------- | ----------------------- |
| Système         | Ubuntu Server 22.04 LTS |
| Mémoire         | 600 Mo                  |
| Processeurs     | 1                       |
| Disque          | 25 Go                   |
| Réseau          | `LAN-Serveurs`          |
| Adresse IP      | 192.168.1.20/24         |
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
        - 192.168.1.20/24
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

Le laboratoire utilise Docker 29.7.2 et Docker Compose 5.4.0.

## Services de messagerie

| Conteneur            | Image                                  | Rôle                                   | Port exposé |
| -------------------- | -------------------------------------- | -------------------------------------- | ----------- |
| `srv_mail_postfix`   | `bytemark/smtp`                        | serveur SMTP Exim 4.89                 | 25          |
| `srv_mail_dovecot`   | `dovecot/dovecot:2.3.21`               | serveur IMAP Dovecot 2.3.21            | 143         |
| `srv_mail_roundcube` | `roundcube/roundcubemail:1.4.3-apache` | webmail Roundcube 1.4.3                | 80          |
| `srv_mail_db`        | `mariadb:10.5`                         | base de données de Roundcube           | aucun       |
| `srv_mail_fixperms`  | `busybox`                              | droits du volume des boîtes aux lettres | aucun      |

Malgré son nom, le conteneur `srv_mail_postfix` exécute Exim, sur lequel repose l'image `bytemark/smtp`.

Le conteneur `srv_mail_fixperms` s'exécute une seule fois au démarrage, pour donner au volume des boîtes aux lettres les droits attendus par Dovecot. Il s'arrête ensuite, et l'état `Exited (0)` est normal.

### Arborescence du projet

```text
~/mail-lab/
├── docker-compose.yml
└── dovecot/
    ├── 10-auth-local.conf
    └── users.conf
```

```bash
mkdir -p ~/mail-lab/dovecot
cd ~/mail-lab
```

### Fichier `docker-compose.yml`

```yaml
services:
  smtp_legacy:
    image: bytemark/smtp
    container_name: srv_mail_postfix
    ports:
      - "25:25"
    restart: always
    environment:
      - RELAY_HOST_NAME=interne.local
      - RELAY_NETWORKS=0.0.0.0/0
    networks:
      - labo_vuln

  fix_mail_perms:
    image: busybox
    container_name: srv_mail_fixperms
    command: sh -c "chown 1000:1000 /var/mail && chmod 0755 /var/mail"
    volumes:
      - mail_data:/var/mail
    networks:
      - labo_vuln

  imap_legacy:
    image: dovecot/dovecot:2.3.21
    container_name: srv_mail_dovecot
    ports:
      - "143:143"
    restart: always
    depends_on:
      fix_mail_perms:
        condition: service_completed_successfully
    volumes:
      - ./dovecot/users.conf:/etc/dovecot/users:ro
      - ./dovecot/10-auth-local.conf:/etc/dovecot/conf.d/10-auth-local.conf:ro
      - mail_data:/var/mail
    networks:
      - labo_vuln

  db_legacy:
    image: mariadb:10.5
    container_name: srv_mail_db
    restart: always
    environment:
      - MYSQL_ROOT_PASSWORD=<mot_de_passe_root_mariadb>
      - MYSQL_DATABASE=roundcubemail
      - MYSQL_USER=roundcube
      - MYSQL_PASSWORD=<mot_de_passe_roundcube>
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - labo_vuln

  webmail_legacy:
    image: roundcube/roundcubemail:1.4.3-apache
    container_name: srv_mail_roundcube
    ports:
      - "80:80"
    restart: always
    depends_on:
      - db_legacy
      - smtp_legacy
      - imap_legacy
    environment:
      - ROUNDCUBEMAIL_DEFAULT_HOST=imap_legacy
      - ROUNDCUBEMAIL_SMTP_SERVER=smtp_legacy
      - ROUNDCUBEMAIL_SMTP_PORT=25
      - ROUNDCUBEMAIL_SMTP_USER=
      - ROUNDCUBEMAIL_SMTP_PASSWORD=
      - ROUNDCUBEMAIL_DB_TYPE=mysql
      - ROUNDCUBEMAIL_DB_HOST=db_legacy
      - ROUNDCUBEMAIL_DB_USER=roundcube
      - ROUNDCUBEMAIL_DB_PASSWORD=<mot_de_passe_roundcube>
      - ROUNDCUBEMAIL_DB_NAME=roundcubemail
    networks:
      - labo_vuln

networks:
  labo_vuln:
    driver: bridge

volumes:
  db_data:
  mail_data:
```

Remplacer les valeurs entre chevrons par des mots de passe de son choix. `<mot_de_passe_roundcube>` doit avoir la même valeur dans `db_legacy` et dans `webmail_legacy`.

Plusieurs réglages affaiblissent volontairement la messagerie.

- `RELAY_NETWORKS=0.0.0.0/0` fait d'Exim un relais ouvert, qui accepte de transmettre les messages de n'importe quelle adresse.
- `ROUNDCUBEMAIL_SMTP_USER` et `ROUNDCUBEMAIL_SMTP_PASSWORD` vides désactivent l'authentification SMTP de Roundcube.
- Seuls les ports 25, 143 et 80 sont publiés. La base de données reste accessible uniquement depuis le réseau Docker `labo_vuln`.

### Configuration de Dovecot

Créer le fichier `dovecot/10-auth-local.conf`.

```text
mail_location = maildir:/var/mail/%u
mail_home = /var/mail/%u

ssl = no

passdb {
  driver = passwd-file
  args = scheme=PLAIN /etc/dovecot/users
}
userdb {
  driver = passwd-file
  args = /etc/dovecot/users
}

protocols = imap
disable_plaintext_auth = no
```

Avec `ssl = no` et `disable_plaintext_auth = no`, Dovecot accepte les identifiants en clair, sans chiffrement.

Créer ensuite le fichier `dovecot/users.conf`, qui contient les comptes de messagerie.

```text
victime@interne.local:{PLAIN}<mot_de_passe_victime>::::::
admin@interne.local:{PLAIN}<mot_de_passe_admin>::::::
```

Le schéma `{PLAIN}` stocke les mots de passe en clair dans le fichier.

### Démarrage

```bash
sudo docker compose up -d
sudo docker ps -a
```

## Vérification

```bash
sudo docker exec srv_mail_postfix exim -bV | head -1
sudo docker exec srv_mail_dovecot dovecot --version
sudo docker exec srv_mail_db mysqld --version
curl -sI http://localhost | head -1
timeout 3 bash -c 'exec 3<>/dev/tcp/127.0.0.1/25; head -1 <&3'
```

| Service          | Résultat obtenu dans le laboratoire                    |
| ---------------- | ------------------------------------------------------ |
| Exim             | `Exim version 4.89 #2 built 10-Feb-2018 08:26:05`      |
| Dovecot          | `2.3.21 (47349e2482)`                                  |
| MariaDB          | `mysqld  Ver 10.5.29-MariaDB-ubu2004`                  |
| Roundcube        | `HTTP/1.1 200 OK`                                      |
| Bannière SMTP    | `220 <identifiant> ESMTP Exim 4.89 <date>`             |

La bannière SMTP annonce la version d'Exim à tout client qui se connecte au port 25. L'identifiant qui la précède est celui du conteneur et change à chaque création.

Le webmail s'ouvre depuis un poste de LANUtilisateurs, à l'adresse http://192.168.1.20, avec l'un des comptes de `users.conf`.

Depuis le reste du laboratoire, pfSense limite l'accès à ces services. Les postes de LANUtilisateurs atteignent les ports 25, 143, 80 et 443 de SRV-MAIL. SRV-OPENVAS atteint tous les ports.

## Suite

[06-srv-fichiers.md](06-srv-fichiers.md) - installation de SRV-FICHIERS et du partage Samba.
