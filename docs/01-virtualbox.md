# 01. Machines virtuelles et réseaux VirtualBox

Le présent fichier décrit la création des machines virtuelles du laboratoire et des réseaux qui les relient. L'installation des systèmes et des services fait l'objet des fichiers suivants.

## Images d'installation

| Système                 | Machines                                     | Source                                                |
| ----------------------- | -------------------------------------------- | ----------------------------------------------------- |
| pfSense CE 2.8.1        | FW-PFSENSE                                   | https://www.pfsense.org/download/                     |
| Ubuntu Server 22.04 LTS | SRV-WEB, SRV-MAIL, SRV-FICHIERS, SRV-OPENVAS | https://releases.ubuntu.com/jammy/                    |
| Windows 10              | WS-AGENT                                     | https://www.microsoft.com/software-download/windows10 |
| Debian 12               | CLIENT-DEBIAN                                | https://www.debian.org/download                       |

## Plan d'adressage

| Réseau VirtualBox  | Type              | Sous-réseau             | Passerelle  | Machines                    |
| ------------------ | ----------------- | ----------------------- | ----------- | --------------------------- |
| NAT                | NAT               | attribué par VirtualBox | aucune      | FW-PFSENSE (WAN)            |
| `LAN-Serveurs`     | Réseau interne    | 192.168.1.0/24          | 192.168.1.1 | SRV-MAIL, SRV-FICHIERS      |
| `LAN-Utilisateurs` | Réseau interne    | 192.168.2.0/24          | 192.168.2.1 | WS-AGENT                    |
| `DMZ`              | Réseau interne    | 192.168.3.0/24          | 192.168.3.1 | SRV-WEB                     |
| `VLAN-Securite`    | Réseau interne    | 192.168.4.0/24          | 192.168.4.1 | SRV-OPENVAS, CLIENT-DEBIAN  |

Les réseaux internes n'existent qu'entre les machines virtuelles, sans accès direct à l'hôte ni à Internet. Tout trafic entre deux zones traverse donc **pfSense**, qui sert de passerelle dans chacune d'elles. VirtualBox crée un réseau interne dès qu'une carte y fait référence, sans commande préalable.

Le nom `VLAN-Securite` reprend la terminologie de l'architecture cible. Dans VirtualBox, il s'agit d'un réseau interne ordinaire, sans étiquetage 802.1Q.

## Machines virtuelles

| Machine       | Système                 | Mémoire  | Processeurs | Disque | Réseau                                        | Adresse IP                      |
| ------------- | ----------------------- | -------- | ----------- | ------ | --------------------------------------------- | ------------------------------- |
| FW-PFSENSE    | pfSense CE 2.8.1        | 1 024 Mo | 1           | 5 Go   | 5 cartes, voir [[02-pfsense.md]] | une par zone                    |
| SRV-WEB       | Ubuntu Server 22.04 LTS | 600 Mo   | 1           | 25 Go  | `DMZ`                                         | 192.168.3.10                    |
| SRV-MAIL      | Ubuntu Server 22.04 LTS | 600 Mo   | 1           | 25 Go  | `LAN-Serveurs`                                | 192.168.1.20                    |
| SRV-FICHIERS  | Ubuntu Server 22.04 LTS | 600 Mo   | 1           | 25 Go  | `LAN-Serveurs`                                | 192.168.1.30                    |
| WS-AGENT      | Windows 10              | 2 048 Mo | 1           | 60 Go  | `LAN-Utilisateurs`                            | 192.168.2.10 (réservation DHCP) |
| SRV-OPENVAS   | Ubuntu Server 22.04 LTS | 4 096 Mo | 3           | 90 Go  | `VLAN-Securite`                               | 192.168.4.10                    |
| CLIENT-DEBIAN | Debian 12               | 1 024 Mo | 1           | 20 Go  | `VLAN-Securite`                               | 192.168.4.11                    |

Toutes les machines utilisent le micrologiciel BIOS et des cartes Intel PRO/1000 MT Desktop (82540EM). La mémoire vidéo est de 16 Mo, sauf pour WS-AGENT (128 Mo). Les serveurs Ubuntu fonctionnent sans interface graphique, d'où leurs 600 Mo de mémoire. SRV-OPENVAS reçoit davantage de ressources, car le scanner en consomme bien plus que les serveurs ciblés.

![01-liste-machines](../images/01-virtualbox/01-liste-machines.png)

## Prise en main de VirtualBox

Les machines se créent à la main, depuis l'interface de VirtualBox. Les ressources suivantes expliquent la démarche générale. La section suivante précise ensuite les réglages propres au laboratoire.

### Documentation officielle

- [Creating a New Virtual Machine](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/create-vm.html), guide de l'utilisateur de VirtualBox 7.2 (Oracle). Assistant de création, choix du système, de la mémoire, des processeurs et du disque.
- [Virtual Networking](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html), même guide. Modes réseau, dont le réseau interne.

### Tutoriels écrits

- [Comprendre les différents types de réseaux VirtualBox : le guide complet](https://www.it-connect.fr/comprendre-les-differents-types-de-reseaux-virtualbox/), IT-Connect (Florian Burnel). Différences entre NAT, accès par pont, réseau interne et réseau privé hôte.
- [Comment installer Pfsense dans VirtualBox pour créer un lab virtuel ?](https://www.it-connect.fr/comment-installer-pfsense-dans-virtualbox-pour-creer-un-lab-virtuel/), IT-Connect (Florian Burnel). Création de la machine pfSense et de ses cartes WAN et LAN. Le tutoriel place le WAN en accès par pont, alors que le laboratoire utilise le mode NAT.

### Vidéos

| Vidéo                                                                                                                          | Langue   | Contenu                                                                       |
| ------------------------------------------------------------------------------------------------------------------------------ | -------- | ----------------------------------------------------------------------------- |
| [[2024] Comment Installer VirtualBox (7.0.20)](https://www.youtube.com/watch?v=nnZsSd0fnRY)                                    | français | Installation de VirtualBox sous Windows et Linux, puis création d'une machine |
| [Créer une VM VirtualBox facilement](https://www.youtube.com/watch?v=c-tR90SK_UA)                                              | français | Création d'une machine pas à pas                                              |
| [Virtualbox : 5 moyens de créer un réseau](https://www.youtube.com/watch?v=YfScamescfc)                                        | français | Modes réseau de VirtualBox                                                    |
| [Réseau virtuel sur VirtualBox avec serveur Linux, machines Ubuntu et Windows 10](https://www.youtube.com/watch?v=E8yfwGhj1mA) | français | Mise en réseau de machines Linux et Windows                                   |
| [Install pfSense Firewall and Router in VirtualBox](https://www.youtube.com/watch?v=mNtr5wAIlsk)                               | anglais  | Création et installation de la machine pfSense                                |

Certaines vidéos utilisent une version antérieure de VirtualBox. L'interface change légèrement, mais les étapes restent les mêmes.

## Réglages propres au laboratoire

### Création des machines

Pour chaque machine du tableau, l'assistant *Nouvelle* demande le nom, l'image d'installation, la mémoire, le nombre de processeurs et la taille du disque. Deux points méritent l'attention.

- **Installation automatique.** VirtualBox 7 propose d'installer le système sans intervention. Cocher l'option qui l'ignore, pour installer chaque système à la main comme décrit dans les fichiers suivants.
- **Micrologiciel.** Laisser la case *EFI* décochée.

### Cartes réseau

Après la création, ouvrir *Configuration > Réseau* et régler l'adaptateur 1 de chaque machine. Les cartes supplémentaires de FW-PFSENSE sont décrites dans [[02-pfsense.md]].

| Paramètre                | Valeur                                                      |
| ------------------------ | ----------------------------------------------------------- |
| Mode d'accès réseau      | Réseau interne                                              |
| Nom                      | celui du tableau des machines (`DMZ`, `LAN-Serveurs`, etc.) |
| Type de carte (*Avancé*) | Intel PRO/1000 MT Desktop (82540EM)                         |
| Câble branché            | coché                                                       |

Le nom du réseau interne doit être identique, à la lettre près, sur toutes les machines d'une même zone. Une faute de frappe crée un nouveau réseau isolé.

## Suite

[[02-pfsense.md]] - installation de pfSense, affectation des interfaces, alias et règles de filtrage.
