# Outils & bonnes pratiques

## Objectif

Réduire la consommation de quota sans dégrader la qualité.

## Heartbeats

- Exécuter les heartbeats sur un modèle local (ex: Ollama)
- Réserver le cloud aux tâches à forte valeur
- Si tu n'as **pas** de modèle local: désactiver heartbeat local et garder une fréquence faible côté cloud

## Prompt caching

Activer si le provider le permet, surtout pour les blocs stables:
- system prompt
- `SOUL.md`
- `USER.md`
- `IDENTITY.md`
- directives stables

### Règles de cache conseillées

- TTL: `5m` (session active) ou `30m` (session longue)
- Conserver les prompts stables entre requêtes pour maximiser le hit-rate
- Éviter de mélanger du contenu volatil dans les blocs cachés
- Cibler un hit-rate > 80%

## Quand ne PAS insister sur le caching

- prompts très courts
- contenu qui change à chaque requête
- tâches ultra-légères déjà sur modèle économique

## Hygiène de contexte

- Fichiers stables: courts, versionnés
- Contenu volatile (logs, sorties): séparé
- Mémoire quotidienne append-only dans `memory/YYYY-MM-DD.md`