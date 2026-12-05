# Questions ouvertes

| # | Question | Réponse / statut | Impact |
|---|---|---|---|
| Q1 | OS des appareils de la fille ? | **iPhone** (2026-12-05). Tablette hors périmètre | Pas de filtrage par app → exit node on/off manuel (ADR-0006) |
| Q2 | OS du PC allumé en permanence ? | **Alpine Linux**, Docker installé (2026-12-05). Init = OpenRC, pas de systemd → cron pour l'instantané (002-T019). Architecture CPU/RAM non relevées (vérif en runbook 01 §0) | Hôte = ce PC, pas d'achat |
| Q3 | IPv4 publique dédiée ? | **Non : CGNAT** (IPv4 WAN `10.x.x.x`, IPv6 publique /56) (2026-12-05) | Pivot Tailscale (ADR-0006) |
| Q4 | Qui gère YouTube Premium Famille et Netflix ? Le compte de la fille est-il membre de la famille YouTube ? | Ouvert | Le check-in doit être fait par **son** compte, sur **ses** appareils |
| Q5 | YouTube utilise-t-il la localisation de l'iPhone pour le check-in ? | Ouvert, à observer (001-T015) | Si oui, le tunnel peut ne pas suffire. On ne falsifie pas la localisation (constitution IX). Repli : check-in physique au retour |
| Q6 | La fille aura-t-elle son propre compte Tailscale (Apple/Google), ou sera-t-elle invitée dans le tailnet du parent ? | **Invitée** dans le tailnet du parent (2026-12-05), connexion avec son identifiant Apple ou Google | Policy et révocation gérées par le parent |
