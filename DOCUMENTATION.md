# Documentazione — elthar (KABBLER)

## Panoramica
elthar è una SPA che consente di leggere un file JSON, mappare i suoi campi in un layout coerente, modificarli e salvarli in un file JSON. Non memorizza dati lato server.

## Flusso dell'applicazione
1. L'utente carica un file JSON.
2. L'applicazione legge i campi e li mostra in un layout leggibile.
3. L'utente modifica i campi desiderati.
4. L'applicazione salva il risultato in un file JSON, incrementando il campo versione.

## Storage temporaneo
Durante la sessione i dati possono essere memorizzati nello storage del browser. Alla riapertura l'eventuale storage precedente viene svuotato. Lo storage è criptato con la salt definita nel file JSON.

## Colori
I colori del layout sono definiti in una sezione dedicata del file JSON. Se assenti, si usano i colori di default dell'applicazione.

## File JSON
Il file di dati contiene sempre un campo `versione`, aggiornato ad ogni salvataggio.
