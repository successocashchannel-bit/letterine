# 🌈 Letterine e Colori / Letters & Colors

App per bambini (italiano + inglese), offline e installabile (PWA).

**Schede:** Lettere (A-Z, numeri 0-100, pronuncia e "Ripeti" con il microfono) · Traccia (con verifica reale, maiuscolo/minuscolo) · Gioca (trova la lettera/numero, conta) · Disegna (secchiello, annulla, salva PNG) · Colora (5 scene). Stelle salvate sul dispositivo.

## Pubblicare su GitHub Pages
1. Crea un repository (es. `letterine`) e carica tutti i file nella radice.
2. **Settings → Pages → Deploy from a branch**, branch `main`, cartella `/ (root)`.
3. Online su `https://TUO-UTENTE.github.io/letterine/` (HTTPS: necessario per il microfono).

## Microfono
Usa il riconoscimento vocale del browser: funziona bene con **Chrome su Android** (serve connessione) e Chrome/Edge su computer. Su iPhone/Safari è limitato o assente: l'app lo segnala e il resto funziona.

## Aggiornare
Se cambi i file, incrementa `V` in `sw.js` (es. `letterine-v3`).
