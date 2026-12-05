# CLAUDE.md — Projet « Home » : streaming depuis l'extérieur via le réseau familial

Lire ce fichier **en entier** avant toute tâche. Il fait foi sur l'architecture et les principes.
Détails : `docs/architecture.md`, décisions : `docs/adr/`, specs : `specs/`, principes SDD : `.specify/memory/constitution.md`.

## 1. Objectif

Permettre à **une personne du foyer** (la fille, souvent en déplacement, surtout en France et en Europe) d'utiliser
**YouTube Premium Famille (priorité 1)** et **Netflix (priorité 2)** depuis son téléphone (iPhone),
en sortant sur Internet **par la connexion fibre de la maison**. Ainsi les contrôles « même foyer » des services la voient à la maison.

Règles connues des services (à revalider, elles changent) :
- YouTube Premium Famille : membres à la même adresse, **check-in électronique tous les 30 jours**. En cas d'échec : mail, puis pause des avantages ~14 jours après. Détection via IP, appareil, activité, possiblement GPS.
- Netflix : depuis le lieu principal, ouvrir l'app et **lancer un contenu quelques secondes une fois par mois**.

→ Le besoin n'est **pas** un VPN permanent. Il faut un **check-in régulier fiable** et un tunnel disponible à la demande.

## 2. Contraintes (validées avec le demandeur)

| Contrainte | Valeur |
|---|---|
| Box | SFR Box 8, fibre. **IPv4 en CGNAT** (WAN `10.x.x.x`) → **aucune redirection de port possible**. IPv6 publique /56 |
| Hôte maison | **PC Alpine Linux** (OpenRC, pas de systemd) allumé en permanence, Docker installé |
| Clients | **iPhone** uniquement (tablette hors périmètre). iOS = pas de filtrage par app : tunnel on/off manuel |
| Réseaux côté fille | Surtout des box Orange (Wi-Fi stable), en France et en Europe |
| Coût | **100 % gratuit, aucune carte bancaire**, pas d'abonnement caché |
| Périmètre trafic | **Streaming uniquement** (YouTube, Netflix), pas tout le trafic |
| Autonomie | La fille active/désactive le tunnel seule. Aucune autre action technique |

## 3. Architecture cible

Décision en vigueur : **ADR-0006** (Tailscale exit node, imposé par le CGNAT et l'iPhone).

```
 iPhone (fille)                           Coordination Tailscale          Maison (fibre SFR, CGNAT)
 ┌──────────────────────┐                 (tiers, gratuit)               ┌───────────────────────────────┐
 │ App Tailscale        │◄──── clés ────►┌──────────────┐◄──── clés ────►│ PC Linux                      │
 │  exit node "maison"  │                └──────────────┘                │  ├ tailscaled (exit node)     │──► Internet
 │  ON pour regarder,   │══ tunnel WireGuard chiffré (direct, ═══════════►│  │   sort comme la maison      │   (IPv4 CGNAT SFR
 │  OFF après           │   sinon relais DERP en HTTPS) ════════════════►│  └ companion (Docker,         │    + IPv6 du foyer)
 └──────────────────────┘                                                │      seul code maison)        │──► ntfy.sh
 ┌──────────────────────┐                                                └───────────────────────────────┘
 │ App ntfy (fille)     │◄── rappels J+20 / J+25 ── companion
 └──────────────────────┘    alertes parent ──► App ntfy (parent)
```

| Composant | Rôle | Origine |
|---|---|---|
| `tailscaled` | Exit node : fait sortir le trafic de la fille par la connexion de la maison. Traverse le CGNAT, aucun port ouvert | Paquet `tailscale` Alpine community (natif, pas Docker, service OpenRC), plan Personal gratuit |
| Policy Tailscale (grants) | La fille n'a accès qu'à `autogroup:internet` (pas au LAN ni aux autres nœuds) | Fichier versionné `infra/tailscale/policy.hujson`, appliqué dans la console |
| `companion` | **Seul code maison.** Détecte les check-ins (octets par pair via l'API locale de tailscaled), rappelle la fille avant J+30, alerte le parent si quelque chose casse | Ce dépôt, `companion/` (Docker) |
| ntfy.sh | Notifications push gratuites, sans compte | Service public (auto-hébergeable plus tard) |

Plan B (si Tailscale exige une CB, disparaît ou ne convient plus) : demander une IPv4 full-stack à SFR, puis WireGuard + wg-easy + DuckDNS (ADR-0001/0002).

## 4. Principes directeurs (non négociables)

1. **Assembler avant de coder.** Pas de réimplémentation de VPN, de DDNS ni de push. Le code maison se limite au `companion`.
2. **Gratuit, sans CB.** Toute dépendance qui demande un moyen de paiement est refusée, même en « free tier ».
3. **Surface d'attaque minimale.** **Aucun** port ouvert sur la box. Le companion n'écoute que sur le LAN. Les appareils de la fille n'ont accès qu'à Internet via l'exit node (grant `autogroup:internet`), jamais au LAN.
4. **Aucun secret dans git.** Clés d'auth Tailscale, topics ntfy, tout token : dans `.env` / volumes ignorés. Les topics ntfy sont longs et aléatoires : un topic ntfy public est lisible par quiconque le devine.
5. **Streaming seulement, à la demande.** Sur iOS, pas de filtrage par app : la fille active l'exit node pour regarder et le coupe après. Le tunnel ne doit jamais devenir obligatoire pour le reste de son usage.
6. **Zéro charge mentale pour la fille.** Une connexion unique, un interrupteur, des rappels clairs. Elle ne doit jamais avoir à débugger.
7. **Le parent sait avant elle.** Toute panne (tailscaled down, exit node hors ligne, pas de check-in depuis X jours) produit une alerte ntfy au parent.
8. **Reproductible.** Runbook d'installation Tailscale + `docker compose up -d` + `.env` = réinstallation complète en moins de 30 min sur un hôte neuf.
9. **Versions épinglées.** Images Docker sans tag `latest`, pas de Watchtower. Exception documentée : `tailscaled` suit les mises à jour du dépôt Alpine (`apk upgrade`, runbook mensuel).
10. **Simple > élégant.** Un hôte, un compose, SQLite. Pas de Kubernetes, pas de microservices, pas de cloud payant.
11. **Honnêteté du produit.** On n'aide pas à tromper au-delà du foyer réel : pas de spoofing GPS, pas de partage du tunnel hors foyer, pas d'usage pour contourner un géoblocage étranger. Les CGU des services restent la responsabilité du foyer.

## 5. Règles de code (companion)

- Python 3.12, FastAPI, SQLite (stdlib `sqlite3`), `uv` pour les dépendances, `pytest`, `ruff` (lint + format), typage strict (`mypy --strict` sur `companion/src`).
- Architecture hexagonale légère : `domain/` (règles pures : calcul des échéances, détection check-in), `adapters/` (API locale tailscaled, ntfy, sqlite ; `wg show dump` en plan B), `app/` (API + scheduler). Le domaine n'importe **aucun** adaptateur.
- Toute règle métier (seuils, J+20, J+25, J+30) est **configurable** par variables d'environnement, avec des valeurs par défaut dans `companion/src/config.py`.
- Tests : le domaine est couvert à 100 % par des tests unitaires sans I/O. Les adaptateurs ont des tests avec des faux (fixtures de sortie `wg show dump`).
- Le temps est injecté (`Clock`) : aucun `datetime.now()` dans le domaine.
- Logs JSON sur stdout, sans secrets ni clés publiques complètes (tronquer).
- Pas de nouvelle dépendance sans justification dans le `plan.md` de la feature.

## 6. Workflow (Spec-Driven Development)

Inspiré de GitHub Spec Kit : `constitution → spec → plan → tasks → implement`.
- Constitution : `.specify/memory/constitution.md`
- Une feature = un dossier `specs/NNN-nom/` avec `spec.md` (quoi/pourquoi), `plan.md` (comment), `tasks.md` (découpage).
- Un agent n'implémente **que** des tâches de `tasks.md`. Si une tâche contredit la spec ou ce fichier, il s'arrête et le signale. Il ne tranche pas seul.
- Une tâche est terminée quand ses critères d'acceptation sont vérifiés (test ou procédure manuelle décrite), pas quand le code compile.
- Toute décision d'architecture nouvelle → nouvel ADR dans `docs/adr/`.

Features :
- `specs/001-socle-vpn` : exit node Tailscale sur le PC Linux + policy + appareils de la fille (infra, peu de code).
- `specs/002-companion-checkin` : détection des check-ins, rappels, supervision (code).

## 7. Commandes

```bash
# exit node (sur le PC Linux, voir infra/runbooks/01-installation-exit-node.md)
tailscale status
tailscale status --json | jq '.Peer[] | {HostName, Online, RxBytes, TxBytes, LastHandshake}'

# companion (sur le PC Linux)
cd infra && cp .env.example .env   # puis remplir
docker compose up -d
docker compose ps

# companion (dev)
cd companion && uv sync && uv run pytest && uv run ruff check . && uv run mypy --strict src
```

## 8. Questions ouvertes (bloquantes pour certaines tâches)

Voir `docs/questions-ouvertes.md`. Ne pas supposer de réponse : les tâches concernées sont marquées `[BLOQUÉ:Qn]`.
