# Architecture — vue détaillée

Résumé et principes : `CLAUDE.md`. Ce document décrit les flux et les modes de panne.

## Flux 1 — Regarder YouTube depuis l'extérieur

```mermaid
sequenceDiagram
    participant F as Téléphone fille (WireGuard)
    participant D as DuckDNS
    participant B as Box 8 SFR
    participant W as wg-easy (hôte maison)
    participant Y as YouTube / Netflix
    F->>D: résout maison.duckdns.org
    D-->>F: IP publique SFR actuelle
    F->>B: handshake WireGuard UDP 51820
    B->>W: NAT → hôte:51820
    W-->>F: tunnel établi
    F->>W: trafic de l'app YouTube (Include only)
    W->>Y: requêtes sortant avec l'IP résidentielle SFR
    Y-->>F: vidéo (via la maison)
```

## Flux 2 — Cycle de check-in

```mermaid
stateDiagram-v2
    [*] --> AJour: check-in détecté
    AJour --> RappelDoux: J+20 sans check-in (ntfy fille)
    RappelDoux --> RappelFort: J+25 (ntfy fille)
    RappelFort --> Alerte: J+28 (ntfy parent)
    RappelDoux --> AJour: check-in détecté
    RappelFort --> AJour: check-in détecté
    Alerte --> AJour: check-in détecté
```

## Flux 3 — IP publique qui change
1. SFR attribue une nouvelle IP.
2. ddns-updater détecte et met à jour DuckDNS (en quelques minutes).
3. Les clients WireGuard re-résolvent le nom à la reconnexion. Si le tunnel était actif, la fille le désactive puis le réactive (documenté dans son guide).
4. Le companion vérifie la cohérence DNS ↔ IP et alerte le parent si l'écart dure plus de 30 min.

## Modes de panne

| Panne | Détection | Réaction |
|---|---|---|
| Hôte éteint ou crash | Plus de heartbeat : le companion envoie un ping quotidien au topic parent, absence remarquée. Optionnel : service externe gratuit de type « dead man's switch », à évaluer sans CB | Redémarrage auto (`restart: unless-stopped`, BIOS « power on after AC loss ») |
| Conteneur wg-easy down | companion : `wg show` échoue | Alerte parent |
| DNS désynchronisé | companion : comparaison DNS/IP | Alerte parent |
| Port non redirigé (box réinitialisée) | Non détectable de l'intérieur (pas de hairpin fiable) → test manuel depuis la 4G dans le runbook mensuel | Runbook box |
| Check-in oublié | companion : échéances | Rappels fille puis alerte parent |
| YouTube signale quand même (GPS ?) | La fille reçoit un mail de YouTube | Check-in physique au prochain retour. Retour d'expérience à consigner dans Q5 |
| UDP bloqué sur un réseau | La fille ne se connecte pas | Utiliser la 4G pour le check-in, sinon plan B (ADR-0005) |

## Sécurité
- Une clé par appareil. Révocation = suppression du pair dans wg-easy.
- Le pair de la fille ne doit **pas** accéder au LAN familial. Restriction par règles de pare-feu sur l'hôte (seul le forward vers Internet est autorisé, pas vers 192.168.x.x), sauf l'hôte lui-même si nécessaire au DNS.
- UI wg-easy : mot de passe fort, LAN seulement.
- Mises à jour : runbook mensuel (OS de l'hôte, images épinglées après lecture des notes de version).
