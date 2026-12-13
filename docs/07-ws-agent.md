# 07. Poste de travail WS-AGENT

Le présent fichier décrit l'installation de WS-AGENT, le poste Windows de la zone des utilisateurs, et sa préparation pour un scan authentifié. Avec un compte local dédié, OpenVAS lit la configuration du poste de l'intérieur, et détecte ainsi les correctifs manquants et les logiciels vulnérables.

## Caractéristiques

| Élément         | Valeur                                    |
| --------------- | ----------------------------------------- |
| Système         | Windows 10 Pro 22H2 (build 19045), 64 bits |
| Mémoire         | 2 048 Mo                                  |
| Processeurs     | 1                                         |
| Disque          | 60 Go                                     |
| Réseau          | `LAN-Utilisateurs`                        |
| Adresse IP      | attribuée par DHCP (192.168.2.0/24)       |
| Passerelle, DNS | 192.168.2.1 (pfSense)                     |

## Installation de Windows

Installer Windows 10 avec un compte local. Aucune configuration réseau n'est nécessaire, puisque le poste reçoit son adresse du serveur DHCP de pfSense, décrit dans [03-pfsense.md](03-pfsense.md).

L'adresse n'étant pas réservée, elle peut changer. OpenVAS analyse donc tout le sous-réseau 192.168.2.0/24, comme décrit dans [08-openvas.md](08-openvas.md). La commande suivante affiche l'adresse obtenue.

```powershell
ipconfig
```

## Préparation du scan authentifié

Toutes les commandes suivantes se lancent dans PowerShell, ouvert en tant qu'administrateur.

### Compte dédié au scan

Le compte `svc-openvas` sert uniquement aux scans. Il doit appartenir au groupe des administrateurs locaux pour lire le registre et les informations système à distance.

```powershell
net user svc-openvas "<mot_de_passe>" /add
net localgroup Administrateurs svc-openvas /add
```

Remplacer `<mot_de_passe>` par un mot de passe de son choix. Sur une version anglaise de Windows, le groupe s'appelle `Administrators`.

### Service Registre à distance

OpenVAS lit le registre de Windows à distance pour identifier les logiciels installés et les correctifs appliqués. Le service *Registre à distance* (`RemoteRegistry`) doit donc démarrer automatiquement.

```powershell
Set-Service RemoteRegistry -StartupType Automatic
Start-Service RemoteRegistry
```

### Groupes de règles du pare-feu Windows

Activer les règles prédéfinies du partage de fichiers et d'imprimantes, et celles de WMI.

```powershell
Enable-NetFirewallRule -Group "@FirewallAPI.dll,-28502"   # Partage de fichiers et d'imprimantes
Enable-NetFirewallRule -Group "@FirewallAPI.dll,-34251"   # WMI
```

Les groupes sont désignés par leur identifiant interne plutôt que par leur nom affiché. Dans le laboratoire, l'option `-DisplayGroup` avait échoué à cause de l'apostrophe de « Partage de fichiers et d'imprimantes ». L'identifiant a aussi l'avantage de ne pas dépendre de la langue de Windows.

### Restriction UAC des comptes locaux

Par défaut, le contrôle de compte d'utilisateur (UAC) retire les droits d'administration à un compte local qui se connecte à distance. Le scan authentifié échouerait alors, faute de droits. La valeur `LocalAccountTokenFilterPolicy` lève cette restriction.

```powershell
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
  -Name LocalAccountTokenFilterPolicy -Value 1 -PropertyType DWord -Force
```

### Règles de pare-feu limitées au scanner

Les règles suivantes n'ouvrent les ports nécessaires au scan qu'à SRV-OPENVAS.

```powershell
$scanner = "192.168.4.10"

New-NetFirewallRule -DisplayName "OpenVAS - ICMP Echo" -Direction Inbound -Protocol ICMPv4 `
  -IcmpType 8 -RemoteAddress $scanner -Action Allow -Profile Any
New-NetFirewallRule -DisplayName "OpenVAS - SMB (445)" -Direction Inbound -Protocol TCP `
  -LocalPort 445 -RemoteAddress $scanner -Action Allow -Profile Any
New-NetFirewallRule -DisplayName "OpenVAS - RPC EPMAP (135)" -Direction Inbound -Protocol TCP `
  -LocalPort RPCEPMap -RemoteAddress $scanner -Action Allow -Profile Any
New-NetFirewallRule -DisplayName "OpenVAS - RPC dynamique" -Direction Inbound -Protocol TCP `
  -LocalPort RPC -RemoteAddress $scanner -Action Allow -Profile Any
```

| Règle                     | Protocole et port         | Usage                                 |
| ------------------------- | ------------------------- | ------------------------------------- |
| OpenVAS - ICMP Echo       | ICMPv4, type 8            | détection du poste par ping           |
| OpenVAS - SMB (445)       | TCP 445                   | connexion authentifiée SMB            |
| OpenVAS - RPC EPMAP (135) | TCP 135                   | mappeur de points de terminaison RPC  |
| OpenVAS - RPC dynamique   | TCP, ports RPC dynamiques | appels RPC et WMI                     |

## Vérification

```powershell
Get-Service RemoteRegistry
Get-NetFirewallRule -DisplayName "OpenVAS*" |
  Select-Object DisplayName, Enabled, Profile,
    @{n='RemoteAddress';e={($_ | Get-NetFirewallAddressFilter).RemoteAddress}}
```

Le service doit être à l'état `Running`. Les quatre règles doivent être actives (`Enabled` à `True`), avec 192.168.4.10 comme adresse distante.

Les identifiants du compte `svc-openvas` se déclarent ensuite dans OpenVAS, comme décrit dans [08-openvas.md](08-openvas.md).

## Suite

[08-openvas.md](08-openvas.md) - installation de Greenbone Community Edition sur SRV-OPENVAS.
