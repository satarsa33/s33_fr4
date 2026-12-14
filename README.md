# S33M FR-4

Field recorder e campionatore a 4 frammenti per iPhone (linea S33M).

## Pubblicazione su GitHub Pages

1. Carica tutto il contenuto di questa cartella nella radice di un repository pubblico (es. `s33m-fr4`).
2. Settings › Pages › Deploy from a branch › `main` / `(root)`.
3. Apri `https://<utente>.github.io/s33m-fr4/` in Safari sull'iPhone › Condividi › Aggiungi alla schermata Home.

## Aggiornare l'app

Sostituisci `index.html` e aumenta il numero di versione in due punti:
- `APP_VERSION` in `index.html` (es. `'6'`): è quello che appare sotto il logo;
- `VERSION` in `sw.js` (es. `fr4-v6`): forza l'aggiornamento sul telefono.
Alla riapertura con rete l'app scarica la nuova versione; suoni e set salvati restano.

## File

- `index.html` — l'app
- `manifest.webmanifest` — nome, icone, orientamento
- `sw.js` — funzionamento offline
- `icons/` — icone per schermata Home e browser
