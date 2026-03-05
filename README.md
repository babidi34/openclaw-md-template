# OpenClaw Markdown Baseline Template

Template public de fichiers `.md` pour piloter OpenClaw avec une approche **sobre en quota** et pragmatique.

## Origine

Ce repo est basé sur ce guide de référence :
- https://docs.google.com/document/u/0/d/1ffmZEfT7aenfAz2lkjyHsQIlYRWFpGcM/mobilebasic

Ce template implémente les principes du guide d’optimisation token OpenClaw:
- contexte initial minimal
- routage de modèles (léger par défaut, escalade ciblée)
- heartbeat local (optionnel)
- garde-fous anti-boucles
- prompt caching sur blocs stables
- mémoire quotidienne ciblée

## Contenu du repo

- `SOUL.md` — ton, style de réponse
- `USER.md` — profil utilisateur et préférences
- `IDENTITY.md` — mission de l’agent
- `AGENTS.md` — règles opérationnelles + quotas + rate limits + budgets
- `BOOTSTRAP.md` — démarrage de session minimal + checklist
- `TOOLS.md` — cache, heartbeat, hygiène contexte
- `openclaw.example.json` — exemple config (routing modèle + heartbeat + cache)
- `memory/YYYY-MM-DD.template.md` — template mémoire quotidienne
- `profiles/profile-low-cost.md` — preset ultra économe
- `profiles/profile-balanced.md` — preset équilibré coût/qualité

## Démarrage rapide avec profils prêts à l'emploi

- **Low Cost** (maximum économie): `profiles/profile-low-cost.md`
- **Balanced** (recommandé par défaut): `profiles/profile-balanced.md`

Copie les règles du profil choisi dans ton contexte (`AGENTS.md`/`TOOLS.md`) puis adapte les montants à ton quota.

## Ce que tu dois adapter (obligatoire)

### 1) Ton contexte
- `USER.md` → nom, rôle, timezone, préférences
- `IDENTITY.md` → mission réelle de l’agent
- `SOUL.md` → ton de communication

### 2) Tes modèles
Dans `openclaw.example.json`:
- `model.primary` = ton modèle léger par défaut
- alias `sonnet`/`haiku` à adapter à tes providers

### 3) Si tu **n’as pas de modèle local** (Ollama)
Tu as 2 options:

**Option A (recommandée): désactiver heartbeat local**
- Supprimer le bloc `heartbeat` de la config
- Ou mettre `heartbeat` à faible fréquence côté cloud (ex: toutes les 6h)

**Option B: garder heartbeat cloud minimal**
- réduire fréquence
- réduire prompt heartbeat

### 4) Budgets et limites
Dans `AGENTS.md`:
- adapte budget journalier/mensuel
- adapte les délais de rate-limit si besoin

## Si tu n'as pas X, fais Y

| Si tu n'as pas… | Fais ça |
|---|---|
| Modèle local (Ollama) | Désactive le heartbeat local et passe à un heartbeat cloud peu fréquent (3h à 6h) |
| Prompt caching provider | Garde un contexte initial ultra-court + évite le contenu volatile dans les fichiers stables |
| Gros quota mensuel | Utilise le profil **Low Cost** + rate limits plus strictes |
| Temps pour tuner les règles | Pars sur le profil **Balanced** sans custom lourd |
| Besoin de qualité sur tâches complexes | Escalade ponctuelle vers modèle fort, puis retour au modèle léger |

## Exemple config

Copie `openclaw.example.json` vers ton fichier de config réel OpenClaw, puis adapte:

```bash
cp openclaw.example.json ~/.openclaw/openclaw.json
```

> Chemin exact à ajuster selon ton installation OpenClaw.

## Validation rapide

1. `openclaw status`
2. Vérifier modèle par défaut = léger
3. Vérifier règles session initialization appliquées
4. Vérifier mémoire quotidienne append-only
5. Vérifier heartbeat (local ou cloud) selon ton setup

## Avantages

- Réduit la consommation de quota grâce à un contexte initial minimal
- Améliore la stabilité (anti-boucles, gestion 429)
- Rend le comportement reproductible entre sessions
- Facilite le transfert à d'autres équipes/projets

## Limites

- Demande une discipline documentaire (fichiers stables courts)
- Le modèle léger par défaut nécessite parfois escalade explicite
- Le heartbeat local nécessite une brique locale (si utilisée)
- Le prompt caching dépend du provider

---

Si tu veux, je peux te fournir une variante “team” (multi-agents + conventions PR + budget centralisé).