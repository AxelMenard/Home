# Tâches 002 — Companion

Format : voir `specs/001-socle-vpn/tasks.md`. TDD : écrire le test avant le code pour toute tâche du domaine.

## Phase 0 — Squelette
- T001 [agent] `companion/pyproject.toml` (uv), ruff, mypy strict, pytest, et un script `check` (lint + types + tests) — Done quand `uv run pytest` passe sur un test vide et que lint et types sont verts.
- T002 [agent] `config.py` avec toutes les variables (FR-003, mapping HostName → personne, topics, chemin du snapshot) et valeurs par défaut, plus `infra/.env.example` — Done quand un test vérifie les défauts.
- T003 [agent] `domain/ports.py` : Protocols `StatsSource`, `Notifier`, `Store`, `Clock` — Done quand mypy est vert.

## Phase 1 — Domaine (pur, TDD, 100 % de couverture)
- T010 [P] [agent] `domain/checkin.py` + tests (fenêtre, seuil, reset de compteur, multi-appareils) — Done quand US1 et FR-005 sont couvertes.
- T011 [P] [agent] `domain/deadlines.py` + tests (J+20/25/28, idempotence par cycle, nouveau cycle après check-in) — Done quand US2 et US3 (volet check-in) sont couvertes.
- T012 [P] [agent] `domain/health.py` + tests (snapshot périmé > 5 min, `BackendState` ≠ Running, exit node non annoncé, durée > 15 min avant alerte, alertes « résolu ») — Done quand US3 (volet santé) est couverte.

## Phase 2 — Adaptateurs et hôte
- T019 [agent] [BLOQUÉ:Q2] Tâche périodique hôte : `infra/systemd/home-ts-status.service` + `.timer` (ou équivalent cron/OpenRC selon la distro) (écriture atomique du snapshot, dossier créé avec des droits restreints) et leur section dans `infra/runbooks/01-installation-exit-node.md` — Done quand le fichier se rafraîchit toutes les 60 s sur le PC.
- T020 [HUMAIN+agent] Capturer des snapshots réels anonymisés (`tailscale status --json`) : fille hors ligne, connectée sans trafic, en streaming, après redémarrage de tailscaled. Documenter les noms de champs réels — Done quand 4 fixtures sont dans `tests/fixtures/` et le plan est corrigé si un champ diffère.
- T021 [P] [agent] `adapters/tailscale_snapshot.py` + tests sur fixtures (absent, corrompu, périmé) — Done quand le parsing est testé.
- T022 [P] [agent] `adapters/ntfy.py` (httpx, retry avec backoff, timeout) + tests avec un faux serveur — Done quand FR-006 est couverte.
- T023 [P] [agent] `adapters/sqlite_store.py` (migrations simples versionnées) + tests — Done quand FR-004 est couverte.
- T024 [P] [agent] `adapters/wg_dump.py` : stub `NotImplementedError` avec docstring renvoyant à ADR-0001 — Done.

## Phase 3 — Application
- T030 [agent] `app/loop.py` : tick (collecte → domaine → envoi → persistance), test d'intégration avec horloge simulée sur 31 jours — Done quand la séquence de notifications est exactement celle attendue.
- T031 [agent] `app/main.py` : FastAPI `/`, `/api/status`, `/healthz`, plus le heartbeat quotidien (US4) — Done quand les tests d'API sont verts.
- T032 [agent] `Dockerfile` multi-stage non-root et `infra/compose.yaml` : service companion, port lié à l'IP LAN du PC (pas 0.0.0.0), volume snapshot en `:ro`, volume SQLite, `restart: unless-stopped`, image locale taguée par version — Done quand `docker compose up -d` démarre le companion et que `/healthz` répond depuis le LAN.

## Phase 4 — Validation réelle
- T040 [HUMAIN] La fille installe l'app ntfy (iOS) et s'abonne à son topic. Le parent s'abonne au sien — Done quand une notification de test est reçue sur les deux.
- T041 [HUMAIN+agent] Recette : 2 min de streaming via l'exit node → check-in visible sur la page d'état. `systemctl stop tailscaled` → alerte parent en moins de 20 min, puis « résolu » au redémarrage. Résultats dans `specs/002-companion-checkin/acceptance.md` — Done quand c'est validé.
- T042 [agent] Mettre à jour `docs/guide-fille.md` (section « notifications ») — Done.
