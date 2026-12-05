# Plan 002 — Companion

Réfs : ADR-0004, ADR-0006. Constitution I, III, V, VI, VII. Règles de code : `CLAUDE.md` §5.

## Stack
| Élément | Choix | Justification |
|---|---|---|
| Langage | Python 3.12 | Lisible, écosystème suffisant, un seul petit service |
| Web | FastAPI + Uvicorn | Page d'état + JSON, minimal |
| Planif | Boucle asyncio interne (tick toutes les 60 s) | Évite une dépendance (APScheduler non nécessaire) |
| Stockage | SQLite (`sqlite3` stdlib) | CLAUDE.md §4 principe 10 (simple) |
| HTTP sortant | `httpx` | ntfy |
| Config | `pydantic-settings` | Validation des variables d'env |
| Qualité | uv, pytest, ruff, mypy --strict | CLAUDE.md §5 |

## Accès aux stats Tailscale (moindre privilège, FR-009)
Monter le socket de `tailscaled` dans le conteneur donnerait au companion le **contrôle** de tailscaled. On fait autrement :
- Côté hôte, une tâche périodique (toutes les 60 s ; **timer systemd**, ou cron/OpenRC si la distro n'a pas systemd, cf. Q2) exécute `tailscale status --json > /var/lib/home-companion/ts-status.json.tmp && mv …` (écriture atomique). Fichiers versionnés : `infra/systemd/home-ts-status.service` et `.timer`.
- Le companion monte ce dossier en **lecture seule** et lit l'instantané.
- Fraîcheur : `mtime` du fichier > 5 min → considéré comme panne (tailscaled ou timer KO).
- Champs utilisés (**noms à vérifier sur la version installée**, fixtures réelles en T020) : `BackendState`, `Self.Online`, `Self.ExitNodeOption` ou équivalent, et par pair (`Peer{}`) : `HostName`, `DNSName`, `Online`, `RxBytes`, `TxBytes`, `LastHandshake`.
- Rattachement pair → personne : par `HostName` (convention `fille-iphone`), mapping en config.

## Arborescence
```
companion/
  pyproject.toml
  Dockerfile               # image non-root, multi-stage
  src/companion/
    config.py
    domain/
      models.py            # Person, Device, StatsSample, CheckIn, Notification, Alert
      checkin.py           # detect_checkins(samples, window, min_bytes) -> list[CheckIn]
      deadlines.py         # evaluate(person, now) -> list[Notification]   (pur)
      health.py            # evaluate_health(snapshot_meta, now) -> list[Alert]  (pur)
      ports.py             # Protocols : StatsSource, Notifier, Store, Clock
    adapters/
      tailscale_snapshot.py  # StatsSource : lit ts-status.json (principal)
      wg_dump.py             # StatsSource plan B : stub NotImplementedError → ADR-0001
      ntfy.py
      sqlite_store.py
    app/
      main.py              # FastAPI : /, /api/status, /healthz
      loop.py              # tick : collecte → domaine → notifications → persistance
      templates/status.html
  tests/
    fixtures/ts_status_*.json   # réels, anonymisés
    unit/ (domaine, 100 %)
    adapters/
infra/
  compose.yaml             # service companion, port lié à l'IP LAN, volume ro du snapshot
  systemd/home-ts-status.{service,timer}
```

## Algorithme de check-in (domaine)
- Chaque tick : un `StatsSample(device, ts, rx_total, tx_total, last_handshake)`.
- Volume = delta de `rx + tx` (côté exit node, les deux sens comptent ; la vidéo vers la fille domine). Delta = `max(0, total_t - total_t-1)`. Si le total diminue (reset), le delta vaut `total_t` (FR-005).
- Check-in si la somme des deltas sur `CHECKIN_WINDOW` ≥ `CHECKIN_MIN_BYTES`. Un check-in par personne et par fenêtre au maximum.
- **Limite connue** : `RxBytes`/`TxBytes` comptent tout le trafic avec ce pair, pas seulement l'exit node. En pratique la fille n'utilise pas d'autre service du PC (policy : Internet seulement), donc c'est acceptable.
- Rétention des échantillons : 48 h.

## Notifications
- Clé d'idempotence `(person, kind, cycle_id)`, avec `cycle_id` = timestamp du dernier check-in. Stockée avant l'envoi, marquée envoyée après succès, réessai au tick suivant.
- Topics : `NTFY_TOPIC_<PERSON>` et `NTFY_TOPIC_PARENT` (secrets `.env`). `NTFY_BASE_URL` configurable (défaut `https://ntfy.sh`).
- Messages en français, courts, avec une action : « Active "maison" dans Tailscale et lance 1 min de YouTube puis de Netflix ».

## Tests clés
- Domaine : seuils exacts (J+19 23:59 → rien ; J+20 → doux), nouveau cycle après check-in, reset des compteurs, multi-appareils, fenêtre glissante.
- Adaptateur : parsing des fixtures réelles, fichier absent, JSON corrompu, fichier périmé.
- Intégration : boucle avec horloge simulée sur 31 jours → séquence exacte de notifications.
