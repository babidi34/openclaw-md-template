# Profile: Low Cost (maximum savings)

Use this profile if your priority is minimizing token usage.

## Model strategy
- Default model: lightweight (haiku/mini)
- Escalate to strong model only for architecture/security/complex debug

## Rate limits
- 7s between API calls
- 12s between web searches
- Max 4 searches per batch, then 2 min break

## Budget targets
- Daily budget: 3€
- Monthly budget: 100€
- Alert threshold: 75%

## Heartbeat
- Prefer local model (Ollama)
- If no local model: heartbeat every 6h on cloud model

## Notes
- Highest savings, but can reduce response depth on complex tasks.
