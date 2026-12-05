# Tâches 001 — Socle VPN

Format : `Txxx [P?] [Owner] Description — Done quand…`. `[P]` = parallélisable. `[HUMAIN]` = geste physique ou compte à créer par le parent (l'agent prépare la procédure). `[BLOQUÉ:Qn]` = attendre la réponse.

## Phase 0 — Prérequis
- T001 [HUMAIN] Répondre à Q1, Q2, Q3 dans `docs/questions-ouvertes.md` — Done quand les 3 réponses sont écrites.
- T002 [P] [agent] Écrire `infra/runbooks/02-config-box8.md` : vérification CGNAT, bail DHCP réservé, NAT UDP 51820, désactivation UPnP. Marquer « à valider » chaque libellé de menu non confirmé — Done quand le parent peut suivre le runbook sans aide.
- T003 [P] [agent] Écrire `infra/runbooks/01-installation-hote.md` (Debian/Raspberry Pi OS : Docker Engine, Compose, mises à jour de sécurité auto de l'OS, démarrage auto) — Done quand le runbook est relu par le parent.
- T004 [HUMAIN] Créer le sous-domaine DuckDNS et noter le token dans `.env` (pas dans git) — Done quand `nslookup <nom>.duckdns.org` répond.

## Phase 1 — Infra as code
- T010 [agent] Écrire `infra/compose.yaml` : wg-easy + ddns-updater, versions épinglées, `restart: unless-stopped`, UI wg-easy liée à l'IP LAN uniquement, volumes dans `infra/data/` — Done quand `docker compose config` passe et que chaque variable vient de `.env`.
- T011 [agent] Écrire `infra/.env.example` exhaustif et commenté — Done quand chaque variable de `compose.yaml` y figure avec une explication.
- T012 [P] [agent] Écrire `infra/firewall/lan-isolation.sh` idempotent (interdit le trafic de l'interface tunnel vers les plages privées du LAN) + unité systemd pour le rejouer au boot — Done quand US6 passe.
- T013 [HUMAIN+agent] Déployer sur l'hôte, appliquer le runbook box — Done quand `docker compose ps` montre tout « healthy/running » et que le DNS pointe sur l'IP actuelle.

## Phase 2 — Clients
- T014 [agent] Écrire `infra/runbooks/03-ajout-appareil.md` : création du pair dans l'UI, nommage, QR code, réglage « Include only » YouTube + Netflix (Android) — [BLOQUÉ:Q1] pour la variante OS — Done quand un appareil est configuré en moins de 2 min en suivant le guide.
- T015 [HUMAIN] Tests d'acceptation US1 à US6 depuis la 4G, avec résultats dans `specs/001-socle-vpn/acceptance.md`. Inclure un test réel YouTube : observer pendant 30 j si un avertissement « foyer » arrive (Q5) — Done quand tous les tests sont verts ou que les écarts sont consignés.
- T016 [P] [agent] Écrire `docs/guide-fille.md` (1 page : installer WireGuard, scanner, activer/couper, quoi faire si ça ne marche pas → 4G puis prévenir la maison) — Done quand la fille le suit seule.

## Phase 3 — Exploitation
- T017 [P] [agent] `infra/runbooks/04-revocation.md` et `05-maintenance-mensuelle.md` (mise à jour OS et images, test 4G, vérification sauvegarde de `infra/data/`) — Done quand ils sont relus.
- T018 [P] [agent] `infra/runbooks/06-bascule-tailscale.md` (ADR-0005), non exécuté — Done quand il est relu.
- T019 [agent] Test de reconstruction : hôte vierge → service opérationnel en suivant uniquement les runbooks, chronométré — Done quand c'est fait en moins de 30 min (FR-007).
