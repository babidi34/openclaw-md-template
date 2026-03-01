# Outils & bonnes pratiques

## Objectif

Réduire la consommation de quota sans dégrader la qualité.

## Heartbeats

- Exécuter les heartbeats sur un modèle local (ex: Ollama)
- Réserver le cloud aux tâches à forte valeur

## Prompt caching

Activer si le provider le permet, surtout pour les blocs stables:
- system prompt
- `SOUL.md`
- `USER.md`
- `IDENTITY.md`
- directives stables

## Hygiène de contexte

- Fichiers stables: courts, versionnés
- Contenu volatile (logs, sorties): séparé
