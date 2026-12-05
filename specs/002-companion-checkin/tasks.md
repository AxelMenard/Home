# Tâches 002 — Companion

Format : voir `specs/001-socle-vpn/tasks.md`. TDD : écrire le test avant le code pour toute tâche du domaine.

## Phase 0 — Squelette
- T001 [agent] `companion/pyproject.toml` (uv), ruff, mypy strict, pytest. CI locale `make check` ou script équivalent — Done quand `uv run pytest` passe sur un test vide et que lint et types sont verts.
- T002 [agent] `config.py` avec toutes les variables de la spec (FR-003) et des valeurs par défaut, plus `companion/.env.example` — Done quand un test vérifie les défauts.
- T003 [agent] `domain/ports.py` : Protocols `PeerStatsSource`, `Notifier`, `Store`, `Clock`, `PublicIpSource`, `DnsResolver` — Done quand mypy est vert.

## Phase 1 — Domaine (pur, TDD, 100 % de couverture)
- T010 [P] [agent] `domain/checkin.py` + tests (fenêtre, seuil, reset de compteur, multi-appareils) — Done quand US1 est couverte.
- T011 [P] [agent] `domain/deadlines.py` + tests (J+20/25/28, idempotence par cycle, nouveau cycle après check-in) — Done quand US2 et US3 (volet check-in) sont couvertes.
- T012 [P] [agent] `domain/health.py` + tests (tunnel down > 15 min, DNS ≠ IP > 30 min, alertes « résolu ») — Done quand US3 (volet santé) est couverte.

## Phase 2 — Adaptateurs
- T020 [agent] Capturer des fixtures `wg show dump` réelles et anonymisées sur l'hôte (dépend de 001-T013) — Done quand au moins 3 fixtures existent : idle, streaming, après reset.
- T021 [P] [agent] `adapters/wg_dump.py` + tests sur fixtures. Vérifier et documenter le sens rx/tx — Done quand le parsing est testé.
- T022 [P] [agent] `adapters/ntfy.py` (httpx, retry avec backoff, timeout) + tests avec un faux serveur — Done quand FR-006 est couverte.
- T023 [P] [agent] `adapters/sqlite_store.py` (migrations simples versionnées) + tests — Done quand FR-004 est couverte.
- T024 [P] [agent] `adapters/public_ip.py`, `adapters/dns.py` avec sources de repli + tests — Done.
- T025 [P] [agent] `adapters/tailscale_status.py` : stub qui lève `NotImplementedError`, avec docstring renvoyant à ADR-0005 — Done.

## Phase 3 — Application
- T030 [agent] `app/loop.py` : tick (collecte → domaine → envoi → persistance), test d'intégration avec horloge simulée sur 31 jours — Done quand la séquence de notifications est exactement celle attendue.
- T031 [agent] `app/main.py` : FastAPI `/`, `/api/status`, `/healthz`, plus le heartbeat quotidien (US4) — Done quand les tests d'API sont verts.
- T032 [agent] `Dockerfile` multi-stage non-root avec `wireguard-tools`. Ajout du service `companion` dans `infra/compose.yaml` (`network_mode: service:wg-easy`, `cap_add: NET_ADMIN`, version d'image locale) — Done quand `docker compose up` démarre le companion et que `/healthz` répond depuis le LAN.

## Phase 4 — Validation réelle
- T040 [HUMAIN] La fille installe l'app ntfy et s'abonne à son topic. Le parent s'abonne au sien — Done quand une notification de test est reçue sur les deux.
- T041 [HUMAIN+agent] Recette : streaming 2 min via le tunnel → check-in visible sur la page d'état. Arrêt de wg-easy → alerte parent en moins de 20 min. Résultats dans `specs/002-companion-checkin/acceptance.md` — Done quand c'est validé.
- T042 [agent] Mettre à jour `docs/guide-fille.md` (section « notifications ») — Done.
