# Profile: Balanced (cost + quality)

Use this profile if you want strong quality while keeping costs controlled.

## Model strategy
- Default model: lightweight (haiku/mini)
- Escalate to strong model for medium+ complexity tasks

## Rate limits
- 5s between API calls
- 10s between web searches
- Max 5 searches per batch, then 2 min break

## Budget targets
- Daily budget: 5€
- Monthly budget: 200€
- Alert threshold: 75%

## Heartbeat
- Prefer local model (Ollama)
- If no local model: heartbeat every 3h on cloud model

## Notes
- Best default for most users.
