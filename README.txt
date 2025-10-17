# Gaia e Fede Birthday Ride - CCM (Deploy rapido su Vercel)

**Obiettivo**: avere un link pubblico (ma *non indicizzato*) da aprire su smartphone.

## Passi
1. Vai su https://vercel.com (login con Google/email).
2. In alto a destra: **Add New → Project → Import** → quando chiede i file, **trascina l'intera cartella** o lo ZIP.
3. Framework: **Other**. Output directory: **public** (se appare il campo).
4. **Deploy**.

Vercel genererà un link tipo:
https://gaia-fede-birthday-ride.vercel.app

### File contenuti
- `public/index.html` → pagina dell'app + `<meta name="robots" content="noindex, nofollow">`
- `public/app.js` → logica dell'app (React da CDN, niente build)
- `public/style.css` → stile
- `vercel.json` → header HTTP `X-Robots-Tag: noindex, nofollow`

### Uso
- Condividi l'URL nel gruppo.
- Ogni squadra apre `?team=A` (o B/C/D/E), es.: `https://tuo-url.vercel.app/?team=A`

### Personalizzazioni veloci
- Cambia le tappe nella costante `STOPS` dentro `public/app.js`.
- Cambia durata gara in `DEFAULT_RULES.timerMinutes`.

Buon divertimento! 🍷🚲
