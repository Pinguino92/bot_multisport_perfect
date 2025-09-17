# Multisport Bot (Perfect) — con fix Tennis + Soccer e auto-CSV da Google Drive

## Cosa fa
- Scarica i CSV da una cartella Google Drive (configurata in `download_csv.py`)
- Legge TUTTI i CSV presenti in:
  - `data/tennis/`
  - `data/soccer/`
  - `data/basketball/`
- Calcola statistiche (tennis: winrate 12 mesi; calcio: BTTS & Over2.5 dai CSV; basket: rating base)
- Recupera quote da The Odds API **solo per mercati supportati** (`h2h`, `totals`)
- Filtra SOLO eventi futuri (≥ 1h dall’inizio) e con **EDGE > 0**
- Invia i pronostici su Telegram
- Gira in loop ogni 30 minuti, 08:00–23:00 (Europe/Rome)

## Deploy rapido (GitHub + Render)
1) Carica questa cartella su GitHub (senza CSV).
2) Su Render crea un **Background Worker** collegato al repo.
3) Build: `pip install -r requirements.txt`
4) Start: lascia vuoto (usa Procfile) oppure `python download_csv.py && python bot.py`
5) Variables su Render: `ODDS_API_KEY`, `TELEGRAM_TOKEN`, `TELEGRAM_CHAT_ID`

