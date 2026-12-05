# Questions ouvertes

| # | Question | Impact | Comment vérifier |
|---|---|---|---|
| Q1 | OS du téléphone et de la tablette : iOS/iPadOS ou Android ? | Android : tunnel limité à YouTube/Netflix (« Include only »). iOS : interrupteur manuel, tout le trafic passe pendant que c'est activé | Regarder les appareils |
| Q2 | OS du PC allumé en permanence ? | Linux : on l'utilise. Windows/macOS : Raspberry Pi dédié recommandé (ADR-0001) | — |
| Q3 | La Box 8 a-t-elle une IPv4 publique dédiée (pas de CGNAT) ? | Si CGNAT : demander l'IPv4 « full-stack » au service client SFR, ou plan B Tailscale (ADR-0005) | Comparer l'IP WAN affichée dans l'interface de la box avec celle de https://ifconfig.me. Identiques → OK |
| Q4 | Qui est « gestionnaire » de YouTube Premium Famille et de Netflix ? Le compte de la fille est-il membre de la famille YouTube ? | Le check-in doit être fait par **son** compte, sur **ses** appareils | Paramètres YouTube > Famille |
| Q5 | YouTube utilise-t-il le GPS du téléphone pour le check-in ? | Si oui, le tunnel peut ne pas suffire. On ne falsifie pas le GPS (constitution IX). Solution de repli : check-in physique lors des retours à la maison | Test réel (tâche T015 de 001) |
