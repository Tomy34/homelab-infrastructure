# Homelab · Architecture de l'infrastructure

**Documentation publique de référence** · 3 hôtes Linux · Docker · réseau privé chiffré · DNS · multimédia · sauvegardes

> Ce dépôt présente une **vue logique et volontairement simplifiée** de l'infrastructure. Il ne contient ni adresses, ni domaines, ni règles de pare-feu, ni configuration opérationnelle, ni secrets. Les connexions pointillées représentent des intégrations dont les paramètres précis ne sont pas documentés publiquement.

## Vue d'ensemble

```mermaid
flowchart TB
    USERS(["Clients / Internet"])
    CLOUD[("Google Drive<br/>Sauvegardes")]
    MEDIA[("Stockage NAS<br/>Bibliothèque multimédia")]

    subgraph EDGE["01 · VPS — Point d'entrée"]
      direction TB
      EHOST["Hôte Linux<br/>Pare-feu · CrowdSec · WireGuard · HAProxy"]
      subgraph EAPP["Conteneurs Docker · VPS"]
        direction LR
        ENPM["Nginx Proxy Manager"]
        GAME["Game Hub"]
        DASH["Dash"]
        STICK["Stick Fight"]
        ROGUE["Rogue"]
        EPA["Portainer Agent"]
      end
      EHOST --> ENPM
      ENPM --> GAME & DASH & STICK & ROGUE
    end

    subgraph PRIVATE["02 · Réseau privé"]
      direction LR
      subgraph MASTER["MASTER · Raspberry Pi 5"]
        direction TB
        MH["Hôte Linux<br/>WireGuard · CrowdSec agent<br/>Orchestration des sauvegardes"]
        subgraph MAPP["Conteneurs Docker · Master"]
          direction TB
          MWEB["Web & identité<br/>Nginx Proxy Manager · Vaultwarden"]
          MDNS["DNS<br/>AdGuard Home · Technitium"]
          MOPS["Administration & supervision<br/>Portainer CE · Uptime Kuma<br/>Homepage · WUD"]
          MBOT["Automatisation<br/>Publications Discord"]
        end
        MH --- MWEB
        MH --- MDNS
        MH --- MOPS
        MH --- MBOT
      end

      subgraph SLAVE["SLAVE · Raspberry Pi 4"]
        direction TB
        SH["Hôte Linux<br/>WireGuard · Stockage réseau"]
        subgraph SAPP["Conteneurs Docker · Slave"]
          direction TB
          SEMBY["Streaming<br/>Emby"]
          SPRO["Indexation<br/>Prowlarr"]
          SARR["Gestion de bibliothèque<br/>Radarr · Sonarr"]
          STOR["Téléchargements<br/>qBittorrent · Gluetun"]
          SCROSS["Cross-seed"]
          SDNS["DNS<br/>AdGuard Home · Technitium"]
          SPA["Portainer Agent"]
        end
        SH --- SEMBY
        SH --- SPRO
        SH --- SARR
        SH --- STOR
        SH --- SCROSS
        SH --- SDNS
        SH --- SPA
        SPRO --> SARR
        SARR --> STOR
      end
    end

    USERS -->|"HTTPS"| EHOST
    EHOST <-->|"Tunnel chiffré"| MH
    EHOST <-->|"Tunnel chiffré"| SH
    MH -->|"Sauvegardes"| CLOUD
    SH -->|"Accès aux médias"| MEDIA
    SEMBY --> MEDIA
    STOR --> MEDIA
    ENPM -. "Publication de services privés" .-> MWEB
    ENPM -. "Publication de services privés" .-> SEMBY

    classDef host fill:#e7edf7,stroke:#55749e,color:#203451,stroke-width:1.5px
    classDef app fill:#edf7f0,stroke:#4c946b,color:#235638
    classDef data fill:#fff4df,stroke:#b38a43,color:#64491d
    class EHOST,MH,SH host
    class ENPM,GAME,DASH,STICK,ROGUE,EPA,MWEB,MDNS,MOPS,MBOT,SEMBY,SPRO,SARR,STOR,SCROSS,SDNS,SPA app
    class CLOUD,MEDIA data
```

**Légende :** bleu = hôte et infrastructure · vert = applications Docker · jaune = stockage externe · pointillés = publication logique non détaillée. Les applications sont regroupées **dans le bloc de la machine sur laquelle elles s'exécutent**. Les traits internes reliant un hôte à ses conteneurs représentent l'hébergement, pas une connexion réseau dédiée.

## Les trois machines

| Rôle | Infrastructure | Conteneurs et services |
|:--|:--|:--|
| **VPS** | Linux, filtrage réseau, détection d'intrusion, reverse proxy, tunnel privé | Nginx Proxy Manager, Game Hub, Dash, Stick Fight, Rogue, Portainer Agent |
| **Master** · Raspberry Pi 5 | Linux, tunnel privé, agent de sécurité, sauvegardes Google Drive | Nginx Proxy Manager, Vaultwarden, AdGuard Home, Technitium DNS, Portainer CE, Uptime Kuma, Homepage, WUD, publications Discord |
| **Slave** · Raspberry Pi 4 | Linux, tunnel privé, accès au NAS multimédia | Emby, Prowlarr, Radarr, Sonarr, qBittorrent, Gluetun, Cross-seed, AdGuard Home, Technitium DNS, Portainer Agent |

## Parcours des données

### Accès externe
Le **VPS** sert de point d'entrée public. Il assure le filtrage, le reverse proxy et le lien chiffré avec les machines privées. Les applications de jeux indiquées sur le VPS sont hébergées **directement sur celui-ci**. Certaines applications du réseau privé peuvent être publiées via le proxy ; les correspondances exactes sont volontairement omises.

### DNS local
**Master et Slave** exécutent chacun AdGuard Home et Technitium DNS. Ces services assurent le filtrage et la résolution de noms. La priorité DNS et la configuration des clients ne sont pas décrites publiquement.

### Bibliothèque multimédia
**Prowlarr** centralise les indexeurs ; **Radarr** et **Sonarr** gèrent les contenus ; **qBittorrent** effectue les téléchargements avec **Gluetun** comme composant VPN ; **Cross-seed** intervient dans le rapprochement des torrents. **Emby** diffuse les médias hébergés sur le **NAS**. L'association réseau exacte de chaque conteneur au VPN doit être vérifiée séparément.

### Sauvegardes
Les **sauvegardes sont effectuées par Master vers Google Drive**. Le NAS multimédia n'est pas présenté comme destination de ces sauvegardes. La planification, le chiffrement, la rétention et les procédures de restauration ne sont pas publiés.

## Exploitation et principes de sécurité

- Les applications sont isolées dans des conteneurs Docker, administrés avec Portainer.
- Les communications entre le VPS et les machines privées passent par un tunnel chiffré.
- Le filtrage et la détection d'intrusion sont déployés sur les composants concernés.
- Les données persistantes et les médias sont stockés sur des volumes dédiés ou un stockage réseau.
- Les informations sensibles (topologie d'adressage, domaines réels, ports d'administration, règles précises, identifiants, fichiers de configuration et journaux) restent **hors de ce dépôt**.

## Limites de cette documentation

Ce document est un **schéma d'architecture logique**, pas un audit de sécurité ni une garantie d'absence de vulnérabilités. Certains liens de proxy et l'association VPN des téléchargements nécessitent encore une validation technique. Les détails d'implémentation, les procédures de reprise et les inventaires complets sont à conserver dans une documentation privée distincte.

---

*Diagramme Mermaid modifiable directement depuis GitHub. Mise à jour : décembre 2026.*
