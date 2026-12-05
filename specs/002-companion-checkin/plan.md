# Plan 002 — Companion

Réfs : ADR-0004, 0005. Constitution I, V, VI, VII. Règles de code : `CLAUDE.md` §5.

## Stack
| Élément | Choix | Justification |
|---|---|---|
| Langage | Python 3.12 | Lisible, écosystème suffisant, un seul petit service |
| Web | FastAPI + Uvicorn | Page d'état + JSON, minimal |
| Planif | Boucle asyncio interne (tick toutes les 60 s) | Évite une dépendance (APScheduler non nécessaire) |
| Stockage | SQLite (`sqlite3` stdlib) | CLAUDE.md §4 principe 10 (simple) |
| HTTP sortant | `httpx` | ntfy |
| DNS | `socket.getaddrinfo` / `dnspython` si nécessaire | Comparaison DNS/IP |
| IP publique | Requête HTTPS vers un service « what is my IP » configurable (défaut `https://ifconfig.me`), 2 sources de repli | Pas d'API box fiable |
| Qualité | uv, pytest, ruff, mypy --strict | CLAUDE.md §5 |

## Arborescence
```
companion/
  pyproject.toml
  Dockerfile               # image non-root, multi-stage
  src/companion/
    config.py              # pydantic-settings, toutes les variables, valeurs par défaut
    domain/
      models.py            # Person, Peer, PeerSample, CheckIn, Alert
      checkin.py           # detect_checkins(samples, window, min_bytes) -> list[CheckIn]
      deadlines.py         # evaluate(person, now) -> list[Notification]   (pur)
      health.py            # evaluate_health(state, now) -> list[Alert]    (pur)
      ports.py             # Protocols : PeerStatsSource, Notifier, Store, Clock, PublicIpSource, DnsResolver
    adapters/
      wg_dump.py           # PeerStatsSource via `wg show <iface> dump`
      tailscale_status.py  # PeerStatsSource plan B (stub, ADR-0005)
      ntfy.py              # Notifier
      sqlite_store.py      # Store
      public_ip.py, dns.py
    app/
      main.py              # FastAPI + lancement de la boucle
      loop.py              # tick : collecte → domaine → notifications → persistance
      templates/status.html
  tests/
    fixtures/wg_dump_*.txt
    unit/ (domaine, 100 %)
    adapters/
```

## Accès aux stats WireGuard
Le conteneur companion tourne avec `network_mode: "service:wg-easy"` et `cap_add: [NET_ADMIN]`, et embarque `wireguard-tools` pour exécuter `wg show <iface> dump`, en lecture seule. Le nom d'interface est configurable (`WG_INTERFACE`). Conséquence : la page d'état est servie sur un port du namespace wg-easy, lié à l'IP LAN de l'hôte dans le compose (pas 0.0.0.0 public : la box n'expose que l'UDP 51820).
Alternative si ça pose problème : lire l'API HTTP de wg-easy. À éviter, elle dépend de la version.

## Algorithme de check-in (domaine)
- Chaque tick : un échantillon `(peer_pubkey, ts, rx_bytes_total, tx_bytes_total, latest_handshake)`. Ici `rx/tx` = compteurs côté serveur. Le trafic descendant vers la fille correspond à **tx côté serveur** ; vérifier le sens et le documenter dans le test.
- Delta = `max(0, total_t - total_t-1)`. Si le compteur diminue (reset), le delta repart de `total_t` (FR-005).
- Check-in si la somme des deltas sur `CHECKIN_WINDOW` ≥ `CHECKIN_MIN_BYTES`. Un check-in par personne et par fenêtre au maximum.
- Rétention des échantillons : 48 h (purge).

## Notifications
- Clé d'idempotence `(person, kind, cycle_id)`, avec `cycle_id` = timestamp du dernier check-in. Stockée avant l'envoi et marquée envoyée après succès. Réessai au tick suivant tant que ce n'est pas marqué.
- Topics : `NTFY_TOPIC_<PERSON>` et `NTFY_TOPIC_PARENT`, en secrets `.env`.
- Messages en français, courts, avec une action claire.

## Tests clés
- Domaine : seuils exacts (J+19 23:59 → rien ; J+20 → doux), passage de cycle après check-in, compteurs reset, plusieurs appareils pour une personne, fenêtre glissante.
- Adaptateur wg : parsing des fixtures réelles (à capturer en 001 avec les clés anonymisées).
- Intégration : boucle avec horloge simulée sur 31 jours → séquence exacte de notifications.
