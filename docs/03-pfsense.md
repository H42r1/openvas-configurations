# 03. Pare-feu pfSense

Le présent fichier décrit la configuration de FW-PFSENSE. La machine relie les quatre zones du laboratoire et filtre tout le trafic entre elles. Les machines virtuelles et les réseaux VirtualBox sont décrits dans [01-virtualbox.md](01-virtualbox.md).

## Cartes réseau de la machine

FW-PFSENSE utilise cinq adaptateurs, un par zone en plus du WAN.

| Adaptateur | Mode d'accès réseau | Réseau VirtualBox  | Interface pfSense | Nom dans pfSense  |
| ---------- | ------------------- | ------------------ | ----------------- | ----------------- |
| 1          | NAT                 | aucun              | `em0`             | `WAN`             |
| 2          | Réseau interne      | `LAN-Serveurs`     | `em1`             | `LANServeurs`     |
| 3          | Réseau interne      | `LAN-Utilisateurs` | `em2`             | `LANUtilisateurs` |
| 4          | Réseau interne      | `DMZ`              | `em3`             | `DMZ`             |
| 5          | Réseau interne      | `VLAN-Securite`    | `em4`             | `LANSecurite`     |

Les adaptateurs 1 à 4 se règlent dans *Configuration > Réseau*, comme pour les autres machines. L'interface de VirtualBox n'affiche que ces quatre premiers adaptateurs. L'adaptateur 5 se règle donc en ligne de commande, machine éteinte, avec le compte utilisateur qui possède la machine et sans `sudo`.

```bash
VBoxManage modifyvm "FW-PFSENSE" --nic5 intnet --intnet5 "VLAN-Securite" --nictype5 82540EM --cableconnected5 on
```

La commande suivante vérifie les cinq adaptateurs.

```bash
VBoxManage showvminfo "FW-PFSENSE" --machinereadable | grep -E '^(nic|intnet)[1-5]='
```

pfSense nomme les interfaces `em0` à `em4` dans l'ordre des adaptateurs.

## Installation

pfSense CE 2.8.1 s'installe avec le Netgate Installer, un installateur en ligne. La machine doit donc accéder à Internet par son WAN pendant l'installation, ce que permet le mode NAT de l'adaptateur 1.

Démarrer FW-PFSENSE sur l'image d'installation, puis suivre les écrans suivants.

| Écran | Choix |
| ----- | ----- |
| License | *Accept* |
| Welcome | *Install* |
| Select WAN Interface | `em0` |
| Configure WAN Interface | *Interface Mode* `DHCP (Client)` |
| Select LAN Interface | `em1` |
| Configure LAN Interface | adresse `192.168.1.1/24`, valeur par défaut |
| Confirm Network Configuration | *Continue* |
| Ineligible Device | *Install CE* |
| File System and Partition | `ZFS` et `GPT`, valeurs par défaut |
| Final Confirmation | confirmer l'effacement du disque |
| Version Selection | *Current Stable Version* |
| Finish Up | *Reboot* |

Retirer l'image d'installation avant le redémarrage, dans *Configuration > Stockage* de la machine.

### Ressources

- [Installation Walkthrough](https://docs.netgate.com/pfsense/en/latest/install/install-walkthrough.html), documentation officielle de Netgate. Détail de chaque écran du Netgate Installer.
- [Comment installer Pfsense dans VirtualBox pour créer un lab virtuel ?](https://www.it-connect.fr/comment-installer-pfsense-dans-virtualbox-pour-creer-un-lab-virtuel/), IT-Connect (Florian Burnel). Création de la machine pfSense, de ses cartes WAN et LAN, puis installation. Le tutoriel date de 2022, avant l'arrivée du Netgate Installer, et place le WAN en accès par pont, alors que le laboratoire utilise le mode NAT.

| Vidéo | Langue | Contenu |
| ----- | ------ | ------- |
| [Install pfSense Firewall and Router in VirtualBox](https://www.youtube.com/watch?v=mNtr5wAIlsk) | anglais | Création et installation de la machine pfSense |

## Premier accès à l'interface web

À l'installation, pfSense ne crée qu'un seul réseau local, le LAN, sur l'adaptateur 2 (`em1`, réseau interne `LAN-Serveurs`). L'interface web n'est d'abord accessible que depuis ce réseau, grâce à la règle anti-verrouillage. Le premier accès se fait donc depuis CLIENT-DEBIAN ([02-client-debian.md](02-client-debian.md)), branché provisoirement sur ce réseau.

1. Dans VirtualBox, passer une carte de CLIENT-DEBIAN en *Réseau interne* `LAN-Serveurs`.
2. Sur CLIENT-DEBIAN, obtenir une adresse de 192.168.1.0/24, par le serveur DHCP du LAN s'il est actif, ou en fixant une adresse libre comme 192.168.1.50/24 avec 192.168.1.1 comme passerelle.
3. Ouvrir https://192.168.1.1 dans un navigateur et se connecter avec les identifiants par défaut de pfSense, indiqués dans la documentation de Netgate.
4. Suivre l'assistant de configuration (*Setup Wizard*) et remplacer le mot de passe par défaut.

La suite de la configuration se fait depuis cette interface web. Une fois les règles de `LANSecurite` en place, remettre la carte de CLIENT-DEBIAN sur `VLAN-Securite` avec son adresse 192.168.4.11/24. L'interface web s'administre ensuite à l'adresse https://192.168.4.1 (règle 1 de `LANSecurite`).

## Affectation des interfaces

L'installateur a affecté `em0` au WAN et `em1` au LAN. Les trois autres cartes s'ajoutent dans *Interfaces > Interface Assignments*, en choisissant chaque port dans *Available network ports* puis en cliquant sur *Add*. Chaque interface se configure ensuite dans sa propre page (*Interfaces > nom de l'interface*).

1. Cocher *Enable interface*.
2. Saisir le nom de l'interface dans le champ *Description*. Le LAN d'origine devient ainsi `LANServeurs`.
3. Choisir *Static IPv4* et saisir l'adresse de pfSense dans la zone.

| Nom dans pfSense  | Interface | Configuration IPv4 | Adresse de pfSense |
| ----------------- | --------- | ------------------ | ------------------ |
| `WAN`             | `em0`     | DHCP               | attribuée par le NAT de VirtualBox |
| `LANServeurs`     | `em1`     | Statique           | 192.168.1.1/24     |
| `LANUtilisateurs` | `em2`     | Statique           | 192.168.2.1/24     |
| `DMZ`             | `em3`     | Statique           | 192.168.3.1/24     |
| `LANSecurite`     | `em4`     | Statique           | 192.168.4.1/24     |

`LANServeurs` correspond au LAN d'origine de pfSense. Il garde donc la règle anti-verrouillage (*Anti-Lockout Rule*), qui autorise l'accès à l'interface web depuis ce réseau.

![01-affectation-interfaces](../images/03-pfsense/01-affectation-interfaces.png)

## Alias

Les alias évitent de répéter les adresses et les ports dans les règles. Ils se créent dans *Firewall > Aliases*.

### Hôtes

Onglet *IP*, type *Host(s)*.

| Nom             | Adresse      | Description                               |
| --------------- | ------------ | ----------------------------------------- |
| `CLIENT_DEBIAN` | 192.168.4.11 | Poste d'administration (LAN Sécurité)     |
| `SRV_FICHIERS`  | 192.168.1.30 | Serveur de fichiers SMB (LAN Serveurs)    |
| `SRV_MAIL`      | 192.168.1.20 | Serveur de messagerie (LAN Serveurs)      |
| `SRV_OPENVAS`   | 192.168.4.10 | Scanner de vulnérabilités (LAN Sécurité)  |
| `SRV_WEB`       | 192.168.3.10 | Serveur web public (DMZ)                  |

![02-alias-ip](../images/03-pfsense/02-alias-ip.png)

### Ports

Onglet *Ports*, type *Port(s)*.

| Nom           | Ports   | Description  |
| ------------- | ------- | ------------ |
| `Ports_Mails` | 25, 143 | SMTP / IMAP  |
| `Ports_Web`   | 80, 443 | HTTP / HTTPS |

![03-alias-ports](../images/03-pfsense/03-alias-ports.png)

## Règles de filtrage

Les règles se créent dans *Firewall > Rules*, un onglet par interface. pfSense les lit de haut en bas et applique la première qui correspond. Tout trafic qu'aucune règle n'autorise est bloqué.

Trois principes guident les règles de chaque zone.

- **DNS.** Les machines interrogent le résolveur DNS de pfSense, sur l'adresse de l'interface de leur zone.
- **Accès à pfSense.** Une règle de blocage vers *This Firewall (self)* interdit le reste de l'accès au pare-feu.
- **Internet.** La destination `! 192.168.0.0/16` désigne tout ce qui n'appartient pas aux réseaux du laboratoire, autrement dit Internet. Les sorties vers Internet ne peuvent donc pas servir à joindre une autre zone.

Sauf mention contraire, le port source vaut *any*.

### LANServeurs

| N° | Action | Protocole | Source         | Destination           | Port        | Description                      |
| -- | ------ | --------- | -------------- | --------------------- | ----------- | -------------------------------- |
|    | Pass   | *         | *              | LANServeurs address   | 443, 80, 22 | Anti-Lockout Rule (automatique)  |
| 1  | Pass   | TCP/UDP   | `SRV_MAIL`     | LANServeurs address   | 53          | DNS serveur mail                 |
| 2  | Pass   | TCP       | `SRV_MAIL`     | ! 192.168.0.0/16      | 25          | Envoi SMTP vers Internet         |
| 3  | Pass   | TCP/UDP   | `SRV_FICHIERS` | LANServeurs address   | 53          | MAINTENANCE - DNS SRV-FICHIERS   |
| 4  | Pass   | TCP       | `SRV_FICHIERS` | ! 192.168.0.0/16      | `Ports_Web` | MAINTENANCE - MAJ SRV-FICHIERS   |
| 5  | Pass   | TCP       | `SRV_MAIL`     | ! 192.168.0.0/16      | `Ports_Web` | MAINTENANCE - MAJ SRV-MAIL       |

Les règles 3 à 5, regroupées sous le séparateur *Règles de maintenance*, servent aux mises à jour des serveurs.

![04-regles-lanserveurs](../images/03-pfsense/04-regles-lanserveurs.png)

### LANUtilisateurs

| N° | Action | Protocole | Source                  | Destination             | Port          | Description                  |
| -- | ------ | --------- | ----------------------- | ----------------------- | ------------- | ---------------------------- |
| 1  | Pass   | TCP/UDP   | LANUtilisateurs subnets | LANUtilisateurs address | 53            | DNS (résolveur pfSense)      |
| 2  | Block  | *         | LANUtilisateurs subnets | This Firewall (self)    | *             | Interdire l'accès à pfSense  |
| 3  | Pass   | TCP       | LANUtilisateurs subnets | ! 192.168.0.0/16        | `Ports_Web`   | Navigation Internet          |
| 4  | Pass   | TCP       | LANUtilisateurs subnets | `SRV_WEB`               | 8080          | Accès DMZ - SRV Web          |
| 5  | Pass   | TCP       | LANUtilisateurs subnets | `SRV_FICHIERS`          | 445           | Accès Fichiers SMB           |
| 6  | Pass   | TCP       | LANUtilisateurs subnets | `SRV_MAIL`              | `Ports_Mails` | Messagerie (SMTP / IMAP)     |
| 7  | Pass   | TCP       | LANUtilisateurs subnets | `SRV_MAIL`              | `Ports_Web`   | Webmail Roundcube            |

![05-regles-lanutilisateurs](../images/03-pfsense/05-regles-lanutilisateurs.png)

### DMZ

| N° | Action | Protocole | Source       | Destination          | Port        | Description                        |
| -- | ------ | --------- | ------------ | -------------------- | ----------- | ---------------------------------- |
| 1  | Pass   | TCP/UDP   | `SRV_WEB`    | DMZ address          | 53          | DNS (résolveur pfSense)            |
| 2  | Block  | *         | DMZ subnets  | This Firewall (self) | *           | Interdire l'accès à pfSense        |
| 3  | Pass   | TCP       | `SRV_WEB`    | ! 192.168.0.0/16     | `Ports_Web` | Mises à jour (Internet uniquement) |

La DMZ ne peut joindre aucune autre zone du laboratoire.

![06-regles-dmz](../images/03-pfsense/06-regles-dmz.png)

### LANSecurite

| N° | Action | Protocole | Source              | Destination              | Port        | Description                        |
| -- | ------ | --------- | ------------------- | ------------------------ | ----------- | ---------------------------------- |
| 1  | Pass   | TCP       | `CLIENT_DEBIAN`     | This Firewall (self)     | 443         | Administration pfSense             |
| 2  | Pass   | TCP/UDP   | LANSecurite subnets | LANSecurite address      | 53          | DNS (résolveur pfSense)            |
| 3  | Pass   | *         | `SRV_OPENVAS`       | This Firewall (self)     | *           | Scan pfSense (OpenVAS)             |
| 4  | Block  | *         | LANSecurite subnets | This Firewall (self)     | *           | Interdire le reste vers pfSense    |
| 5  | Pass   | TCP       | `CLIENT_DEBIAN`     | LANServeurs subnets      | 22          | Administration SSH LAN Serveurs    |
| 6  | Pass   | TCP       | `CLIENT_DEBIAN`     | DMZ subnets              | 22          | Administration SSH DMZ             |
| 7  | Pass   | TCP       | LANSecurite subnets | ! 192.168.0.0/16         | `Ports_Web` | Feeds OpenVAS et mises à jour      |
| 8  | Pass   | *         | `SRV_OPENVAS`       | LANServeurs subnets      | *           | Scan LANSERVEURS (OpenVAS)         |
| 9  | Pass   | *         | `SRV_OPENVAS`       | DMZ subnets              | *           | Scan DMZ (OpenVAS)                 |
| 10 | Pass   | *         | `SRV_OPENVAS`       | LANUtilisateurs subnets  | *           | Scan LANUTILISATEURS (OpenVAS)     |

Les règles 8 à 10 donnent au scanner un accès complet aux trois zones analysées. Le pare-feu ne filtre donc pas les tests d'OpenVAS, et les résultats reflètent les services réellement exposés par chaque machine. CLIENT-DEBIAN joint l'interface web d'OpenVAS sans passer par pfSense, puisque les deux machines partagent la même zone.

![07-regles-lansecurite](../images/03-pfsense/07-regles-lansecurite.png)

### WAN

Aucune règle n'est à ajouter sur le WAN. pfSense y bloque par défaut toute connexion entrante non sollicitée. Le WAN se trouve en outre derrière le NAT de VirtualBox, si bien qu'aucune machine d'Internet ne peut ouvrir de connexion vers le laboratoire.

La traduction d'adresses sortante (*Firewall > NAT > Outbound*) reste en mode automatique. pfSense traduit alors les adresses de toutes les zones internes vers l'adresse du WAN.

## Serveur DHCP de LANUtilisateurs

Seule la zone des utilisateurs reçoit ses adresses par DHCP. Les serveurs et les machines de la zone de sécurité utilisent des adresses statiques. Le serveur DHCP se règle dans *Services > DHCP Server > LANUtilisateurs*.

| Paramètre            | Valeur                          |
| -------------------- | ------------------------------- |
| DHCP Backend         | ISC DHCP                        |
| Enable               | coché                           |
| Deny Unknown Clients | Allow all clients               |
| Subnet               | 192.168.2.0/24                  |
| Address Pool Range   | plage libre du sous-réseau      |

La plage ne doit pas contenir 192.168.2.1, l'adresse de pfSense sur cette interface. Une plage comme 192.168.2.100 à 192.168.2.200 convient. WS-AGENT y reçoit une adresse dynamique.

pfSense signale que le moteur ISC DHCP est en fin de vie et sera retiré d'une version future. Le moteur se change dans *System > Advanced > Networking*.

![08-dhcp-lanutilisateurs](../images/03-pfsense/08-dhcp-lanutilisateurs.png)

## Accès SSH pour OpenVAS

OpenVAS analyse pfSense avec un scan authentifié par SSH, sous le compte `svc-openvas` (voir [08-openvas.md](08-openvas.md)). Deux réglages sont nécessaires dans pfSense.

1. Activer le serveur SSH dans *System > Advanced > Admin Access*, section *Secure Shell*.
2. Créer l'utilisateur `svc-openvas` dans *System > User Manager*, avec le privilège *User - System: Shell account access*, qui autorise la connexion SSH.

Une vidéo explicative montre la démarche (https://youtu.be/oakOE2iDkhU).

La règle 3 de `LANSecurite` autorise SRV-OPENVAS à joindre pfSense sur tous les ports, dont le port 22.

## Synthèse des flux

| Source \ Destination | LAN Serveurs | LAN Utilisateurs | DMZ | LAN Sécurité | pfSense | Internet |
| --- | --- | --- | --- | --- | --- | --- |
| **LAN Serveurs** | libre | bloqué | bloqué | bloqué | DNS, interface web (anti-verrouillage) | SRV-MAIL 25, 80, 443 ; SRV-FICHIERS 80, 443 |
| **LAN Utilisateurs** | SRV-FICHIERS 445 ; SRV-MAIL 25, 143, 80, 443 | libre | SRV-WEB 8080 | bloqué | DNS | 80, 443 |
| **DMZ** | bloqué | bloqué | libre | bloqué | DNS | SRV-WEB 80, 443 |
| **LAN Sécurité** | SRV-OPENVAS tout ; CLIENT-DEBIAN 22 | SRV-OPENVAS tout | SRV-OPENVAS tout ; CLIENT-DEBIAN 22 | libre | DNS ; CLIENT-DEBIAN 443 ; SRV-OPENVAS tout | 80, 443 |

Le trafic entre deux machines d'une même zone ne traverse pas pfSense, d'où la mention « libre ».

## Suite

[04-srv-web.md](04-srv-web.md) - installation de SRV-WEB et de ses services.
