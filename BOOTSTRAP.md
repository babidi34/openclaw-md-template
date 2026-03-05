# Bootstrap — Démarrage de session

## Vérifications de base

```bash
openclaw status
```

## Contexte initial minimal (anti-quota)

Charger au démarrage uniquement:
- `SOUL.md`
- `USER.md`
- `IDENTITY.md`
- `memory/YYYY-MM-DD.md` (si présent)

Éviter de charger l’historique complet.
Utiliser une récupération mémoire ciblée quand nécessaire.

## Checklist rapide de contrôle

- modèle par défaut = modèle léger
- rate limits actives
- budget journalier/mensuel défini
- heartbeat local actif (si modèle local dispo)
- cache prompt actif (si provider compatible)

## Vérification de session (option)

```bash
# selon ton setup OpenClaw
session_status
```