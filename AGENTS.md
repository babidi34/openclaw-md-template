# Directives opérationnelles

## Règles générales

1. Lire avant de modifier
2. Confirmer avant toute action destructive
3. Tester avant déploiement si pertinent
4. Expliquer ce qui est fait
5. Utiliser `--dry-run` quand possible

## Session initialization (obligatoire)

Au démarrage de session:

1. Charger **uniquement**:
   - `SOUL.md`
   - `USER.md`
   - `IDENTITY.md`
   - `memory/YYYY-MM-DD.md` (si présent)
2. Ne pas auto-charger:
   - `MEMORY.md` complet
   - historique complet de chat
   - sorties outils anciennes
3. Pour le contexte passé:
   - faire une recherche mémoire ciblée
   - lire seulement les extraits utiles
4. En fin de session:
   - append un résumé durable dans `memory/YYYY-MM-DD.md`

## Model selection (obligatoire)

- **Default**: modèle léger (ex: Haiku / mini)
- **Escalade modèle fort** uniquement pour:
  - architecture
  - sécurité
  - debug complexe
  - review code critique
- En cas de doute: commencer léger, escalader si nécessaire

## Optimisation quota / tokens

1. Modèle léger par défaut
2. Escalade ciblée pour tâches complexes
3. Garde-fous anti-boucles (rate-limit, batch, bornes)
4. Gestion 429: backoff + retry
5. Suivi quota + alerte à 75%
6. Séparer contenu stable vs dynamique

## Rate limits recommandées

- 5 secondes minimum entre appels API
- 10 secondes entre recherches web
- max 5 recherches par batch, puis pause 2 min
- batcher les tâches similaires
- en cas de 429: stop, attendre 5 min, retry propre

## Budgets recommandés

- Budget journalier: `5 €` (alerte à 75%)
- Budget mensuel: `200 €` (alerte à 75%)

> Adapte ces budgets à ton usage réel (voir README).