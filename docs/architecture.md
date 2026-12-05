# Architecture — vue détaillée

Résumé et principes : `CLAUDE.md`. Décision en vigueur : ADR-0006. Ce document décrit les flux et les modes de panne.

## Flux 1 — Regarder YouTube depuis l'extérieur

```mermaid
sequenceDiagram
    participant F as iPhone fille (Tailscale)
    participant C as Coordination Tailscale
    participant H as PC Linux maison (exit node)
    participant Y as YouTube / Netflix
    F->>C: active l'exit node "maison"
    C-->>F: clés et adresses du PC (aucun port ouvert, CGNAT traversé)
    F->>H: tunnel WireGuard (direct, sinon relais DERP en HTTPS)
    F->>H: tout le trafic de l'iPhone (iOS : pas de filtrage par app)
    H->>Y: requêtes sortant comme la maison (IPv4 CGNAT SFR / IPv6 du foyer)
    Y-->>F: vidéo (via la maison)
    Note over F: fin du visionnage → la fille coupe l'exit node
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

Check-in présumé = assez d'octets échangés avec un appareil de la fille via l'exit node sur une fenêtre courte. Sur iOS, tout son trafic passe pendant ce temps. Le message de rappel demande donc explicitement de lancer YouTube **et** Netflix une minute.

## Flux 3 — Changement d'IP ou de réseau
Aucune action : Tailscale renégocie le chemin tout seul. Il n'y a pas de DNS dynamique à maintenir.

## Modes de panne

| Panne | Détection | Réaction |
|---|---|---|
| PC éteint ou crash | Heartbeat quotidien du companion absent (le parent le remarque). Option : alerte e-mail native de Tailscale si disponible gratuitement, à évaluer | BIOS « power on after AC loss », services OpenRC au runlevel `default` |
| `tailscaled` arrêté ou déconnecté | companion : API locale en erreur ou `Self.Online=false` | Alerte parent |
| Exit node non approuvé ou désactivé | companion : statut local (champ à identifier) | Alerte parent |
| Clé expirée | Prévenu : expiration désactivée sur l'exit node et les appareils de la fille. Contrôle mensuel dans la console | Runbook |
| Check-in oublié | companion : échéances | Rappels fille puis alerte parent |
| YouTube signale quand même (localisation ?) | La fille reçoit un mail de YouTube | Check-in physique au prochain retour, consigné dans Q5 |
| Tailscale demande une CB ou change d'offre | Veille manuelle (runbook mensuel) | Plan B : IPv4 full-stack SFR + WireGuard (ADR-0001/0002) |

## Sécurité
- Policy en grants : la fille → `autogroup:internet` uniquement. Le parent → tout.
- Révocation d'un appareil perdu : « Remove » dans la console d'admin.
- Pas de port ouvert. Le companion écoute sur l'IP LAN du PC seulement.
- Mises à jour : OS et tailscaled via `apk upgrade` (runbook mensuel). Images Docker épinglées, mises à jour par runbook mensuel.
