# 02. Poste d'administration CLIENT-DEBIAN

Le présent fichier décrit l'installation de CLIENT-DEBIAN, le poste d'administration de la zone de sécurité. Le poste sert à configurer pfSense, à consulter l'interface web de Greenbone et à administrer les serveurs par SSH. Il s'installe en premier, puisque le premier accès à pfSense se fait depuis lui.

## Caractéristiques

| Élément         | Valeur                    |
| --------------- | ------------------------- |
| Système         | Debian 12, bureau Xfce    |
| Mémoire         | 1 024 Mo                  |
| Processeurs     | 1                         |
| Disque          | 20 Go                     |
| Réseau          | `VLAN-Securite`           |
| Adresse IP      | 192.168.4.11/24           |
| Passerelle, DNS | 192.168.4.1 (pfSense)     |

## Installation de Debian

À ce stade, pfSense n'est pas encore installé, et les réseaux internes n'ont pas accès à Internet. Pendant l'installation, l'adaptateur 1 de la machine reste donc en mode NAT, pour que l'installateur télécharge les paquets.

1. Dans VirtualBox, régler l'adaptateur 1 de CLIENT-DEBIAN en *NAT*.
2. Installer Debian 12 avec les options par défaut. Le réseau se configure automatiquement par le DHCP de VirtualBox.
3. À l'écran *Sélection des logiciels*, cocher *environnement de bureau Debian* et *Xfce*.

## Configuration réseau

Une fois Debian installé, fixer l'adresse du poste dans `/etc/network/interfaces`.

```text
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

allow-hotplug enp0s3
iface enp0s3 inet static
    address 192.168.4.11/24
    gateway 192.168.4.1
```

Le bureau Xfce installe NetworkManager, qui réécrit `/etc/resolv.conf`. Lui interdire de gérer le DNS, puis déclarer pfSense comme serveur DNS. La zone de sécurité ne peut en effet interroger que pfSense (règle 2 de `LANSecurite`).

```bash
printf '[main]\ndns=none\n' | sudo tee /etc/NetworkManager/conf.d/90-dns-none.conf
sudo systemctl restart NetworkManager
echo 'nameserver 192.168.4.1' | sudo tee /etc/resolv.conf
```

Éteindre la machine, puis passer son adaptateur 1 en *Réseau interne* `VLAN-Securite`. Au démarrage suivant, appliquer la configuration.

```bash
sudo systemctl restart networking
ip -4 addr show enp0s3
```

> [!NOTE]
> Pour le premier accès à l'interface web de pfSense, le poste est branché provisoirement sur `LAN-Serveurs`. La démarche est décrite dans [03-pfsense.md](03-pfsense.md). Il revient ensuite sur `VLAN-Securite`.

## Vérification

Une fois pfSense configuré, le poste doit résoudre les noms et accéder au web.

```bash
getent hosts deb.debian.org
curl -sI https://deb.debian.org | head -1
```

Le ping vers pfSense ne répond pas, et c'est normal. La règle 4 de `LANSecurite` bloque tout trafic vers le pare-feu, hormis l'administration web et le DNS.

## Usages

| Usage                      | Adresse ou commande                      | Règle pfSense                      |
| -------------------------- | ---------------------------------------- | ---------------------------------- |
| Administration de pfSense  | https://192.168.4.1                      | règle 1 de `LANSecurite`           |
| Interface web de Greenbone | voir [08-openvas.md](08-openvas.md)                   | aucune, même zone que SRV-OPENVAS  |
| SSH vers les serveurs      | `ssh <utilisateur>@<adresse_du_serveur>` | règles 5 et 6 de `LANSecurite`     |

## Suite

[03-pfsense.md](03-pfsense.md) - installation de pfSense, affectation des interfaces, alias et règles de filtrage.
