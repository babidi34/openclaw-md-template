# OpenClaw Markdown Baseline Template

Template public de fichiers `.md` pour piloter OpenClaw avec une approche **sobre en quota** et pragmatique.

## Origine

Ce template implémente les principes discutés dans le document de base (contexte minimal, routage de modèles, heartbeat local, anti-boucles, prompt caching).

Référence d'implémentation initiale :
- https://gitlab.com/linux-man/lm-infra/-/merge_requests/8

## Ce que contient ce repo

- `openclaw/SOUL.md` — ton, style de réponse
- `openclaw/USER.md` — profil utilisateur et préférences
- `openclaw/IDENTITY.md` — mission de l’agent
- `openclaw/AGENTS.md` — règles opérationnelles + optimisation quota
- `openclaw/BOOTSTRAP.md` — démarrage de session minimal
- `openclaw/TOOLS.md` — outils et règles d’usage orientées quota

## Avantages

- Réduit la consommation de quota grâce à un contexte initial minimal
- Améliore la stabilité (anti-boucles, gestion des 429)
- Rend le comportement reproductible entre sessions
- Facilite le transfert à d'autres équipes/projets

## Inconvénients / limites

- Nécessite une discipline documentaire (mettre à jour sans gonfler les fichiers)
- Le modèle léger par défaut peut nécessiter des escalades ponctuelles
- Le heartbeat local demande une brique locale (ex: Ollama) à maintenir
- Le prompt caching dépend du provider

## Utilisation rapide

1. Fork/clone ce repo
2. Adapte `USER.md`, `IDENTITY.md`, `SOUL.md`
3. Garde les docs stables courtes, déporte le volatil ailleurs
4. Vérifie les règles anti-boucles et la stratégie d'escalade modèle

---

Si tu veux une variante orientée équipe (multi-agents, conventions de branch naming, SLA interne), tu peux partir de cette base et la spécialiser.
