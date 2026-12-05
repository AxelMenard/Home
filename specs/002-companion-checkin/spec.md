# Spec 002 — Companion : check-ins, rappels, supervision

**Statut** : Prêt pour implémentation — **Priorité** : P1 — **Dépend de** : 001 (exit node opérationnel) — **Décision** : ADR-0004 amendé par ADR-0006

## Pourquoi
Le tunnel ne sert à rien si la fille oublie de l'utiliser pendant 30 jours. Et si le tunnel tombe, il faut que le parent le sache avant que YouTube ne coupe l'accès. Le companion transforme « penser à se connecter » en « recevoir un rappel quand il le faut ».

## User stories

**US1 (P1) — Check-in détecté sans rien faire**
En tant que fille, quand je regarde YouTube ou Netflix via le tunnel, le système considère le check-in comme fait, sans que je déclare quoi que ce soit.
- *Acceptation* : 20 Mo (seuil configurable) échangés avec un de mes appareils dans une fenêtre d'1 h → `dernier_checkin` mis à jour à l'heure de détection.
- *Acceptation* : un handshake sans trafic significatif ne compte **pas** comme check-in.

**US2 (P1) — Rappels avant l'échéance**
En tant que fille, je reçois une notification si je n'ai pas fait de check-in depuis 20 jours, puis 25 jours.
- *Acceptation* : `maintenant - dernier_checkin ≥ 20 j` → une seule notification « rappel doux ». `≥ 25 j` → une seule « rappel fort ». Pas de doublon le même jour, même après un redémarrage du service.
- *Acceptation* : le message dit quoi faire en une phrase : « Active le tunnel et lance 1 min de YouTube et de Netflix ».

**US3 (P1) — Le parent est alerté**
En tant que parent, je reçois une alerte si : la fille n'a pas fait de check-in depuis 28 j ; `tailscaled` n'est pas opérationnel (état ≠ « Running », hors ligne, ou statut non rafraîchi) depuis plus de 15 min ; l'exit node n'est plus annoncé.
- *Acceptation* : chaque condition simulée en test produit exactement une alerte, puis une alerte « résolu » quand la condition disparaît.

**US4 (P2) — Heartbeat quotidien**
En tant que parent, je reçois chaque jour à heure fixe un résumé (par appareil : dernier check-in, jours restants ; état tunnel ; IP). Son absence signale que l'hôte est mort.
- *Acceptation* : un message par jour à l'heure configurée.

**US5 (P2) — Page d'état (LAN uniquement)**
En tant que parent, sur le LAN, je vois une page d'état : appareils, dernier check-in, échéances, santé.
- *Acceptation* : `GET /` renvoie la page. `GET /api/status` renvoie le JSON. Le service n'écoute pas sur une interface exposée à Internet.

## Exigences fonctionnelles
- FR-001 : plusieurs pairs, rattachés à une personne (mapping pair → personne → topic ntfy en config).
- FR-002 : un check-in de **n'importe quel** appareil d'une personne compte pour cette personne. L'échéance est suivie par personne, et aussi par appareil pour info : YouTube suit le compte, Netflix plutôt l'appareil.
- FR-003 : seuils et échéances configurables (env) : `CHECKIN_MIN_BYTES`, `CHECKIN_WINDOW`, `REMIND_SOFT_DAYS=20`, `REMIND_HARD_DAYS=25`, `ALERT_PARENT_DAYS=28`, `DEADLINE_DAYS=30`.
- FR-004 : l'état persiste aux redémarrages (SQLite) et les notifications sont idempotentes.
- FR-005 : la gestion des compteurs d'octets est correcte quand ils repartent à zéro (redémarrage de tailscaled, reconnexion du pair) : pas de faux check-in ni de valeur négative.
- FR-008 : la source de stats est interchangeable (Tailscale aujourd'hui, `wg show dump` en plan B) sans toucher au domaine.
- FR-009 : le companion n'a **aucun** droit de contrôle sur tailscaled (lecture seule d'un instantané de statut).
- FR-006 : l'envoi ntfy réessaie (backoff) en cas d'échec réseau et logge l'échec définitif. Aucun crash.
- FR-007 : aucun secret ni clé complète dans les logs.

## Hors périmètre
- Vérifier l'état du foyer auprès de YouTube ou Netflix (pas d'API, ADR-0004).
- Notifications par e-mail ou SMS.
- Application mobile dédiée (on utilise l'app ntfy).

## Critères de succès
- SC-1 : en 2 mois d'usage réel, aucune perte d'accès YouTube due à un oubli.
- SC-2 : toute panne simulée (arrêt de tailscaled, exit node désannoncé) est signalée au parent en moins de 20 min.

## Écarts
_(à remplir pendant l'implémentation)_
