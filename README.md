# Zama AI / Zama Assistant

Free-model gateway wala AI page — sawal poocho, jawab aata hai. Static site + chhote server functions.

- Live: https://mohammadzama111.github.io/zama-ai/
- `index.html` — page. `jarvis.js` — UI ka kaam.
- `api/` — gateway chain (`_chain.js`, `_gwtools.js`, `_tools.js`): model down ho to agla try karta hai; tools se jawab.
- `docs/` — notes. `404.html`, `contact.html` — chhote pages.

## Chalana
Static page hai: folder ko kisi bhi static host par daal do. `api/` wale functions Vercel par chalte hain (`package.json` me `google-auth-library` chahiye).

Koi key repo me nahi hai — keys hosting ke env me rehti hain.
