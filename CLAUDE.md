# CLAUDE.md — Projet « Home » : streaming depuis l'extérieur via le réseau familial

Lire ce fichier **en entier** avant toute tâche. Il fait foi sur l'architecture et les principes.
Détails : `docs/architecture.md`, décisions : `docs/adr/`, specs : `specs/`, principes SDD : `.specify/memory/constitution.md`.

## 1. Objectif

Permettre à **une personne du foyer** (la fille, souvent en déplacement, surtout en France et en Europe) d'utiliser
**YouTube Premium Famille (priorité 1)** et **Netflix (priorité 2)** depuis son téléphone et sa tablette,
en sortant sur Internet **par la connexion fibre de la maison**. Ainsi les contrôles « même foyer » des services la voient à la maison.

Règles connues des services (à revalider, elles changent) :
- YouTube Premium Famille : membres à la même adresse, **check-in électronique tous les 30 jours**. En cas d'échec : mail, puis pause des avantages ~14 jours après. Détection via IP, appareil, activité, possiblement GPS.
- Netflix : depuis le lieu principal, ouvrir l'app et **lancer un contenu quelques secondes une fois par mois**.

→ Le besoin n'est **pas** un VPN permanent. Il faut un **check-in régulier fiable** et un tunnel disponible à la demande.

## 2. Contraintes (validées avec le demandeur)

| Contrainte | Valeur |
|---|---|
| Box | SFR Box 8, fibre, IP publique **non fixe**, redirection IPv4 **a priori possible** (à vérifier : pas de CGNAT) |
| Hôte maison | PC allumé en permanence. OS **à confirmer**. Si Windows/macOS → Raspberry Pi dédié (voir ADR-0001) |
| Clients | Téléphone + tablette de la fille. OS **à confirmer** (iOS/Android change le split tunneling) |
| Réseaux côté fille | Surtout des box Orange (Wi-Fi stable), en France et en Europe |
| Coût | **100 % gratuit, aucune carte bancaire**, pas d'abonnement caché |
| Périmètre trafic | **Streaming uniquement** (YouTube, Netflix), pas tout le trafic |
| Autonomie | La fille active/désactive le tunnel seule. Aucune autre action technique |

## 3. Architecture cible

```
 Téléphone / tablette (fille)                        Maison (fibre SFR)
 ┌─────────────────────────┐                ┌──────────────────────────────────────────┐
 │ App WireGuard officielle│  UDP 51820     │ Box 8 ── NAT UDP 51820 ──► Hôte Linux     │
 │  - Android: "Include    │ ─────────────► │                           ┌────────────┐ │
 │    only" YouTube,Netflix│ maison.duckdns │                           │ wg-easy    │ │──► Internet
 │  - iOS: on/off manuel   │     .org       │                           │ (WireGuard)│ │   (IP résidentielle
 └─────────────────────────┘                │                           ├────────────┤ │    SFR de la maison)
            ▲                               │                           │ddns-updater│─┼──► DuckDNS
            │ rappels push                  │                           ├────────────┤ │
            │                               │                           │ companion  │─┼──► ntfy.sh
 ┌─────────────────────────┐                │                           │ (code      │ │
 │ App ntfy (fille+parent) │ ◄──────────────┼───────────────────────────│  maison)   │ │
 └─────────────────────────┘                │                           └────────────┘ │
                                            └──────────────────────────────────────────┘
```

| Composant | Rôle | Origine |
|---|---|---|
| `wg-easy` | Serveur WireGuard + UI admin (création des pairs, QR codes) | Open source, image `ghcr.io/wg-easy/wg-easy` (version **épinglée**) |
| `ddns-updater` | Met à jour `xxx.duckdns.org` quand l'IP SFR change | Open source, `ghcr.io/qdm12/ddns-updater` |
| `companion` | **Seul code maison.** Détecte les check-ins (trafic des pairs WireGuard), rappelle la fille avant J+30, alerte le parent si quelque chose casse | Ce dépôt, `companion/` |
| ntfy.sh | Notifications push gratuites, sans compte | Service public (auto-hébergeable plus tard) |

Plan B si CGNAT ou UDP bloqué : Tailscale (plan Personal gratuit) avec exit node sur l'hôte. Voir ADR-0005.

## 4. Principes directeurs (non négociables)

1. **Assembler avant de coder.** Pas de réimplémentation de VPN, de DDNS ni de push. Le code maison se limite au `companion`.
2. **Gratuit, sans CB.** Toute dépendance qui demande un moyen de paiement est refusée, même en « free tier ».
3. **Surface d'attaque minimale.** Un seul port ouvert sur la box : UDP 51820. L'UI wg-easy (TCP 51821) et le companion ne sont **jamais** exposés sur Internet (LAN ou tunnel uniquement).
4. **Aucun secret dans git.** Clés WireGuard, mot de passe UI, token DuckDNS et topics ntfy vivent dans `.env` / volumes ignorés. Les topics ntfy sont longs et aléatoires : un topic ntfy public est lisible par quiconque le devine.
5. **Streaming seulement, à la demande.** Le tunnel ne doit jamais devenir obligatoire pour le reste de l'usage de la fille.
6. **Zéro charge mentale pour la fille.** Un QR code à scanner une fois, un interrupteur, des rappels clairs. Elle ne doit jamais avoir à débugger.
7. **Le parent sait avant elle.** Toute panne (hôte down, DNS désynchronisé, pas de handshake depuis X jours) produit une alerte ntfy au parent.
8. **Reproductible.** `docker compose up -d` + `.env` + runbook de la box = réinstallation complète en moins de 30 min sur un hôte neuf.
9. **Versions épinglées.** Pas de tag `latest`, pas d'auto-update (pas de Watchtower). Mises à jour manuelles via runbook.
10. **Simple > élégant.** Un hôte, un compose, SQLite. Pas de Kubernetes, pas de microservices, pas de cloud payant.
11. **Honnêteté du produit.** On n'aide pas à tromper au-delà du foyer réel : pas de spoofing GPS, pas de partage du tunnel hors foyer, pas d'usage pour contourner un géoblocage étranger. Les CGU des services restent la responsabilité du foyer.

## 5. Règles de code (companion)

- Python 3.12, FastAPI, SQLite (stdlib `sqlite3`), `uv` pour les dépendances, `pytest`, `ruff` (lint + format), typage strict (`mypy --strict` sur `companion/src`).
- Architecture hexagonale légère : `domain/` (règles pures : calcul des échéances, détection check-in), `adapters/` (wg dump, ntfy, sqlite, dns), `app/` (API + scheduler). Le domaine n'importe **aucun** adaptateur.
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
- `specs/001-socle-vpn` : tunnel WireGuard + DDNS + config box + profils clients (infra, peu de code).
- `specs/002-companion-checkin` : détection des check-ins, rappels, supervision (code).

## 7. Commandes

```bash
# infra (sur l'hôte maison)
cd infra && cp .env.example .env   # puis remplir
docker compose up -d
docker compose ps

# companion (dev)
cd companion && uv sync && uv run pytest && uv run ruff check . && uv run mypy --strict src
```

## 8. Questions ouvertes (bloquantes pour certaines tâches)

Voir `docs/questions-ouvertes.md`. Ne pas supposer de réponse : les tâches concernées sont marquées `[BLOQUÉ:Qn]`.
