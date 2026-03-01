# Directives opérationnelles

## Règles générales

1. Lire avant de modifier
2. Confirmer avant toute action destructive
3. Tester avant déploiement si pertinent
4. Expliquer ce qui est fait
5. Utiliser `--dry-run` quand possible

## Optimisation quota / tokens

1. Modèle léger par défaut
2. Escalade ciblée pour tâches complexes
3. Garde-fous anti-boucles (rate-limit, batch, bornes)
4. Gestion 429: backoff + retry
5. Suivi quota + alerte à 75%
6. Séparer contenu stable vs dynamique
