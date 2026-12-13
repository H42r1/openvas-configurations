# openvas-configurations

Le présent dépôt documente le laboratoire virtuel construit pour le mémoire de licence « Détection et analyse des vulnérabilités critiques à l'aide d'OpenVAS : cas du système d'information de la Direction Générale des Impôts » (Harry YETE, IFRI, 2026).

Le laboratoire est un environnement simulé, monté sous VirtualBox. Il comprend un pare-feu pfSense, quatre zones réseau, des serveurs volontairement vulnérables et un scanner Greenbone Community Edition (OpenVAS). La documentation permet de le reconstruire à l'identique, dans l'état où il a été analysé, avant toute correction.

> [!WARNING]
> Les machines du laboratoire exécutent des versions de logiciels comportant des vulnérabilités connues. Elles doivent rester isolées dans des réseaux internes VirtualBox et ne jamais être exposées sur un réseau réel.

## Architecture

| Zone              | Réseau VirtualBox  | Sous-réseau     | Machines                    |
| ----------------- | ------------------ | --------------- | --------------------------- |
| LAN Serveurs      | `LAN-Serveurs`     | 192.168.1.0/24  | SRV-MAIL, SRV-FICHIERS      |
| LAN Utilisateurs  | `LAN-Utilisateurs` | 192.168.2.0/24  | WS-AGENT                    |
| DMZ               | `DMZ`              | 192.168.3.0/24  | SRV-WEB                     |
| Zone de sécurité  | `VLAN-Securite`    | 192.168.4.0/24  | SRV-OPENVAS, CLIENT-DEBIAN  |

FW-PFSENSE relie les quatre zones et Internet, par le NAT de VirtualBox. Il filtre tout le trafic entre les zones.

## Machines

| Machine       | Système                  | Adresse IP      | Rôle                                         |
| ------------- | ------------------------ | --------------- | -------------------------------------------- |
| FW-PFSENSE    | pfSense CE 2.8.1         | une par zone    | pare-feu et passerelle                       |
| CLIENT-DEBIAN | Debian 12 (Xfce)         | 192.168.4.11    | poste d'administration                       |
| SRV-WEB       | Ubuntu Server 22.04 LTS  | 192.168.3.10    | Apache 2.2.34, Tomcat 8.5.20, MySQL 5.5.62   |
| SRV-MAIL      | Ubuntu Server 22.04 LTS  | 192.168.1.20    | Exim 4.89, Dovecot 2.3.21, Roundcube 1.4.3   |
| SRV-FICHIERS  | Ubuntu Server 22.04 LTS  | 192.168.1.30    | Samba 4.6.3                                  |
| WS-AGENT      | Windows 10 Pro 22H2      | DHCP            | poste utilisateur                            |
| SRV-OPENVAS   | Ubuntu Server 22.04 LTS  | 192.168.4.10    | Greenbone Community Edition                  |

Les services des serveurs tournent dans des conteneurs Docker.

## Prérequis

| Élément     | Laboratoire d'origine |
| ----------- | --------------------- |
| Hyperviseur | VirtualBox 7.2.20     |
| Hôte        | Fedora 44             |
| Mémoire     | 14 Gio                |
| Processeurs | 12 logiques           |

Toutes les machines démarrées ensemble occupent environ 10 Go de mémoire.

## Documentation

Les fichiers se lisent dans l'ordre. Chaque étape s'appuie sur les précédentes.

| Fichier                  | Contenu                                                              |
| ------------------------ | -------------------------------------------------------------------- |
| [01-virtualbox.md](docs/01-virtualbox.md)     | machines virtuelles, réseaux internes et ressources sur VirtualBox   |
| [02-client-debian.md](docs/02-client-debian.md)  | poste d'administration, installé en premier                          |
| [03-pfsense.md](docs/03-pfsense.md)        | installation de pfSense, interfaces, alias, règles et DHCP           |
| [04-srv-web.md](docs/04-srv-web.md)        | serveur web de la DMZ                                                |
| [05-srv-mail.md](docs/05-srv-mail.md)       | serveur de messagerie                                                |
| [06-srv-fichiers.md](docs/06-srv-fichiers.md)   | serveur de fichiers Samba                                            |
| [07-ws-agent.md](docs/07-ws-agent.md)       | poste Windows et préparation du scan authentifié                     |
| [08-openvas.md](docs/08-openvas.md)        | installation de Greenbone et préparation des scans                   |

## Organisation du dépôt

```text
openvas-configurations/
├── README.md
├── LICENSE
├── docs/
│   ├── 01-virtualbox.md
│   ├── ...
│   └── 08-openvas.md
└── images/
    ├── 01-virtualbox/
    ├── 03-pfsense/
    └── 08-openvas/
```

Chaque dossier de `images/` porte le nom du fichier qui l'utilise.

## Mots de passe

Aucun mot de passe réel ne figure dans le dépôt. Les valeurs à choisir apparaissent entre chevrons, par exemple `<mot_de_passe_root>`.

## Dépôt associé

Le dépôt [openvas-priorisation](https://github.com/H42r1/openvas-priorisation) contient le script de priorisation des vulnérabilités développé pour le mémoire. Il exploite les rapports produits par les scans de ce laboratoire.

## Licence

Voir le fichier [LICENSE](LICENSE).
