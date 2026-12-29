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

## What is actually true today (checked 29 Dec 2026, 11:40 IST)

| Part | State | Proof |
|---|---|---|
| Gateway | **live** at https://zama-assistant.vercel.app | `GET /api/v1/health` -> 200, `service: zama-ai-gateway`, `auto_switch: true`, 6 providers, every one `configured: true`. Deployed build after 29 Dec 2026: `version.txt` = `zama-assistant 2026-12-29T06:13:53Z 8380b2e`. |
| Brain answering a real question | **live and proven** | `GET /api/v1/lastselftest` runs one fixed question through the chain server-side at most once an hour and returns the saved result. 29 Dec: asked "ZAMA OK 391", answered "ZAMA OK 391" by **Agnes 3.0 Flash in 11.6 s**, `matched: true`; a second call returned the same result `cached` in 0.54 s. |
| Tools returning real data | 4 of 4 work, checked 29 Dec | country: `GET countriesnow .../capital/q?country=India` -> 200 in 278 ms, New Delhi (the old POST route had started answering 301, which is fixed). weather: open-meteo -> 200 in 1.19 s, Akbarpur 22.4 C, fog, humidity 75%, wind 6.8 km/h. quran: 200, real 2:255 text (Asad). web_search: live results. |
| Brain choosing a tool by itself, then answering from its data | route live, behaviour **proven only in a local run** (28 Dec) | "Akbarpur UP me abhi mausam kaisa hai?" -> the model chose `weather` itself, the tool opened api.open-meteo.com (HTTP 200, 22.4 C), and the answer quoted that temperature. The same path is live at `POST /api/v1/agent` behind the gateway key (401 without one), but the tool choice has **not** been proven live yet - that needs a saved `/api/v1/lastagenttest` run. |
| Registry (every project's live state, PULL model) | separate service, **not connected** | the Work Hub reads each site's own version/stamp. Nothing in this repo reads or writes it. |


## Where the live code actually comes from

The Vercel project `zama-assistant` deploys the **private** repo `mohammadzama111/zama-assistant-app`
(root directory `site/`), not this one. This public repo is the readable copy of the same code, and
the 28 Dec agent work sat here for a day without ever reaching the live site - it was ported into
`zama-assistant-app` on 29 Dec and deployed from there.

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
