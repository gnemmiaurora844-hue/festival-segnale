
# Resoconto dell'utilizzo dell'AI — Esercitazione 8

## Sessione 1 — Organizzazione dei dati

- Ho utilizzato ChatGPT per comprendere la struttura dei file JSON e il collegamento tra eventi e sedi.
- Ho completato i sei eventi e le tre sedi partendo dai contenuti del sito Segnale.
- Ho verificato che ogni evento avesse un identificativo, una data, un orario, una descrizione e il riferimento alla sede corretta.
- Ho mantenuto i contenuti e le scelte grafiche del sito già realizzato.

## Sessione 2 — Programma dinamico

- Ho chiesto all'AI come sostituire le schede HTML statiche con contenuti generati automaticamente.
- Ho inserito il codice JavaScript che utilizza fetch per leggere eventi.json e sedi.json.
- Ho avuto bisogno di chiarimenti per individuare le righe da sostituire senza cancellare altre parti della pagina.
- Ho verificato il risultato con Live Preview, controllando che comparissero tutti e sei gli eventi e le relative immagini e sedi.
- Ho imparato che per leggere correttamente i file JSON serve utilizzare un server locale invece di aprire direttamente il file HTML.

## Sessione 3 — Meteo e schema dei dati

- Ho utilizzato ChatGPT per aggiungere il meteo attuale di Torino tramite l'API Open-Meteo.
- Ho inserito il codice nella pagina info.html mantenendo la galleria fotografica e la mappa.
- Ho verificato che temperatura, vento e orario del rilevamento fossero visualizzati correttamente.
- Ho completato SCHEMA.md con le informazioni sui dati e il diagramma Evento–Sede in Mermaid.
- Ho verificato che il diagramma fosse leggibile nell'anteprima Markdown di Visual Studio Code.

## Sessione 4 — Esercitazione 9: dati da Google Fogli

- Ho utilizzato ChatGPT per comprendere la nuova consegna e convertire i file JSON in due CSV contenenti sei eventi e tre sedi.
- Ho importato i CSV in Google Fogli e pubblicato separatamente le schede `eventi` e `sedi`.
- Con l'aiuto dell'AI ho modificato `programma.html` per leggere i dati da Google Fogli utilizzando `fetch` e Papa Parse.
- Ho avuto bisogno di chiarimenti per capire quali righe del JavaScript sostituire senza modificare la grafica del sito.
- Ho verificato il funzionamento attraverso Live Preview, controllando che comparissero tutti e sei gli appuntamenti.
- Ho effettuato le prove richieste: modifica del nome di una sede, `sede_id` inesistente, programma senza eventi ed errore nel caricamento del CSV.
- Durante le verifiche ho avuto alcune difficoltà a individuare le celle corrette di Google Fogli, risolte attraverso le spiegazioni dell'AI.
- Ho ripristinato i dati originali dopo ogni prova.
- Ho aggiornato `SCHEMA.md` per documentare il nuovo sistema di gestione dei dati attraverso Google Fogli.

### Considerazioni

L'AI mi ha aiutata a comprendere il collegamento tra Google Fogli e il sito web, a modificare il codice JavaScript e a verificare il corretto funzionamento delle modifiche.

Ho imparato che è possibile aggiornare i contenuti di un sito direttamente da un foglio di calcolo pubblicato, senza modificare ogni volta il codice o effettuare nuovi commit su GitHub.