# Zama AI - what it is, what it is not, where it stands

One page, checked against the running system on 28 Dec 2026. Nothing here is a plan dressed as a fact.

## The shape

One system, three parts, one key:

- **Brain** - a chain of free models with auto-switch, so a dead or rate-limited provider never
  becomes a dead end. Order: Gemini Flash, Gemma (OpenRouter), Nemotron (OpenRouter), Agnes 3.0
  Flash, Pollinations, and GLM (Bluesminds credit) only last, so a paid model is never used while a
  free one can answer. Code: `api/_chain.js`. Live proof: `GET /api/v1/health`.
- **Hands (tools)** - real, free, key-less APIs the brain can call: `web_search`, `country`
  (countriesnow), `weather` (open-meteo), `quran` (alquran.cloud). Code: `api/_gwtools.js`. Each call
  returns the exact URL it opened, the HTTP status and the data, so the proof travels with the answer.
- **Agent** - the brain picks one tool at a time (up to 3 steps), each step sees the earlier results,
  then the answer is written **from the tool data only**. Code: `api/_agent.js`, reached through the
  gateway at `POST /api/v1/agent` with `{"question": "..."}`.

Everything goes through the gateway, so his projects call one endpoint with one key
(`POST /api/v1/chat/completions` for a plain answer, `POST /api/v1/agent` for a tool-using answer).

## What is actually true today (28 Dec 2026)

| Part | State | Proof |
|---|---|---|
| Gateway, one key, rate limits, per-key admin | live | `/api/v1/health` returns 6 providers, `configured: true` |
| Brain answering a real question | live | a real keyed call answered "17 * 23" -> "391", served by Gemini Flash, 4.7 s |
| Tools returning real data | works | country -> New Delhi (200); weather -> Akbarpur 22.4 C, humidity 79% (200); quran -> Al-Baqara 2:255 translation (200); web_search -> live Bing results (200) |
| Brain choosing a tool by itself, then answering from its data | **works locally, not yet live** | question "Akbarpur UP me abhi mausam kaisa hai?" -> the model chose `weather` on its own, the tool opened `api.open-meteo.com` (HTTP 200, 22.4 C), and the answer quoted that temperature and humidity |
| Registry (every project's live state, PULL model) | live, **separate** | the Work Hub reads each site's own version/stamp; it is not yet inside this gateway |

## What is not there

- **The 100+ public-apis "hands"**: only four tools exist. Adding more is mechanical, but each one
  needs its own proof call; a route that exists and was never called is not a tool.
- **The registry is a separate service**, not part of this gateway. The instruction was one system;
  today it is two that do not talk.
- **No auth-free path for a browser**: the agent needs the gateway key, same as chat.
- **No cost guard beyond the chain**: a tool-using question costs two model calls, not one.

## Where it got stuck, and why

1. The brain was live long before the hands were: the gateway shipped, the tools did not.
2. Vercel's free cap (100 deployments/day) ran out on 28 Dec, so the new agent code is written,
   tested locally, and **not deployed**. Deploy window: after 29 Dec 15:34 IST.
3. The last free rung (Pollinations) allows one reply per 45 s per network, which the agent's
   two-call shape trips. Handled: a wait before the answer step when that rung served the plan, and
   one retry if the answer step is refused. It costs ~46 s only on that rung; with Gemini first,
   nothing changes.

## How to check it yourself

```
curl -s https://zama-assistant.vercel.app/api/v1/health          # providers and their state
curl -s -X POST https://zama-assistant.vercel.app/api/v1/agent \
  -H "Authorization: Bearer <gateway key>" -H 'content-type: application/json' \
  -d '{"question":"Akbarpur me abhi mausam kaisa hai?"}'
```

The reply carries `steps[]` with `tool`, `args`, `url`, `status`, `data` and the final `answer`.
If a step failed, it says so there; the answer must not contain a fact that is not in a step.
