# elthar

KABBLER — applicazione Single Page Application per la lettura, il mapping, la modifica e il salvataggio di file JSON nel formato tipico dell'applicazione.

## Caratteristiche
- Legge un file JSON e ne mappa i campi in un layout coerente.
- Permette la modifica dei campi tramite interfaccia.
- Salva in un file JSON nel formato relativo.
- Non memorizza dati lato server.
- Usa lo storage temporaneo del browser (svuotato ad ogni riapertura).
- Colori del layout definiti nel JSON, con colori di default come fallback.
- Storage temporaneo criptato con salt presente nel file JSON.
- Campo versione aggiornato ad ogni salvataggio.

## Struttura
- `index.html` — pagina unica con sezioni CSS e Javascript.
- `dati.json` — file di dati dell'applicazione (esempio).
- `INSTALLATION.md`, `CHANGELOG.md`, `DOCUMENTATION.md`, `PROMPT.md`.
