
# Schema dei dati — Festival Segnale

## Organizzazione dei dati

Il sito Festival Segnale utilizza due file JSON:

- eventi.json: contiene i sei appuntamenti del festival.
- sedi.json: contiene le tre sedi del festival.

## Struttura degli eventi

Ogni evento contiene i seguenti campi:

- id: numero identificativo univoco dell'evento.
- titolo: nome dell'appuntamento.
- data: giorno dell'evento, nel formato AAAA-MM-GG.
- orario: ora di inizio, nel formato HH:MM.
- categoria: tipologia di attività (Incontro, Laboratorio o Mostra).
- descrizione: breve presentazione dell'evento.
- immagine: percorso del file SVG associato.
- immagine_alt: descrizione alternativa dell'immagine.
- sede_id: numero che identifica la sede dell'evento.

## Struttura delle sedi

Ogni sede contiene:

- id: numero identificativo univoco della sede.
- nome: nome della sede.
- indirizzo: indirizzo della sede a Torino.

## Collegamento tra eventi e sedi

Il campo sede_id di ogni evento corrisponde al campo id di una sede.

Le tre sedi sono:

1. Officina Nord — Sede centrale
2. Spazio Forma — Sede al Valentino
3. Cortile Comune — Sede di Mirafiori

Ogni sede può ospitare più eventi, mentre ogni evento è associato a una sola sede.

## Utilizzo dei dati nel sito

I file JSON permettono di separare i contenuti dalla struttura HTML.

JavaScript può leggere i dati e utilizzarli per generare dinamicamente le schede degli eventi nella pagina Programma.

Questo rende più semplice aggiornare gli eventi e le sedi senza modificare manualmente ogni scheda HTML.

## Tipi dei dati ed esempi

### Entità Evento

| Campo | Tipo | Esempio |
|---|---|---|
| id | Numero intero | 1 |
| titolo | Testo | Lettere in movimento |
| data | Testo (AAAA-MM-GG) | 2026-06-12 |
| orario | Testo (HH:MM) | 10:00 |
| categoria | Testo | Incontro |
| descrizione | Testo | Come cambia un messaggio |
| immagine | Testo | assets/lettere-in-movimento.svg |
| immagine_alt | Testo | Lettere geometriche |
| sede_id | Numero intero | 1 |

### Entità Sede

| Campo | Tipo | Esempio |
|---|---|---|
| id | Numero intero | 1 |
| nome | Testo | Officina Nord — Sede centrale |
| indirizzo | Testo | Corso Duca degli Abruzzi 24, Torino |

## Chiavi e quantità

Ogni entità possiede una chiave primaria, chiamata id, che è numerica, univoca e stabile.

Il campo sede_id dell'entità Evento è una chiave esterna che fa riferimento a Sede.id.

Il progetto contiene 6 eventi e 3 sedi.



## Esercitazione 9 — Gestione dei dati con Google Fogli

Nell'esercitazione precedente, i dati del festival Segnale erano gestiti attraverso il documento Google Fogli "Segnale — dati", composto da due schede:

- `eventi`: conteneva i 6 appuntamenti del festival.
- `sedi`: conteneva le 3 sedi del festival.

Le due schede erano pubblicate sul web in formato CSV.

Il sito recuperava automaticamente i dati attraverso JavaScript, utilizzando `fetch` e la libreria Papa Parse.

Gli identificativi `id` e `sede_id` venivano convertiti in numeri per collegare correttamente eventi e sedi.

Le persone autorizzate potevano modificare titoli, descrizioni, orari e sedi direttamente da Google Fogli, senza intervenire nel codice HTML.

I file JSON originali sono rimasti nella repository come copia di riferimento.

Il sito prevedeva messaggi di errore quando i dati non erano disponibili, quando non esistevano eventi oppure quando una sede non veniva trovata.

Questo sistema è stato successivamente sostituito da Supabase nell'esercitazione 10.



## Diagramma Evento–Sede

```mermaid
erDiagram
    SEDE ||--o{ EVENTO : ospita

    SEDE {
        int id PK
        string nome
        string indirizzo
    }

    EVENTO {
        int id PK
        string titolo
        string data
        string orario
        string categoria
        string descrizione
        string immagine
        string immagine_alt
        int sede_id FK
    }
```

Una sede può ospitare zero o più eventi, mentre ogni evento si svolge in una sola sede.


## Esercitazione 10 — Gestione dei dati con Supabase

Il sito Festival Segnale utilizza ora Supabase come database per gestire gli eventi e le sedi del festival.

### Struttura del database

Sono presenti due tabelle:

- `eventi`: contiene i 6 appuntamenti del festival, con titolo, data, orario, categoria, descrizione, immagine e sede di riferimento.
- `sedi`: contiene le 3 sedi del festival, con nome, luogo, indirizzo, immagine, testo alternativo e coordinate geografiche.

### Relazione tra le tabelle

La colonna `id` è la chiave primaria di ciascuna tabella.

La colonna `sede_id` della tabella `eventi` è una chiave esterna che fa riferimento a `sedi.id`.

Ogni evento appartiene a una sola sede, mentre una sede può ospitare più eventi.

### Collegamento al sito

Il sito recupera automaticamente i dati da Supabase attraverso JavaScript e la libreria Supabase JS.

- `programma.html` legge le tabelle `eventi` e `sedi` per generare le schede degli appuntamenti.
- `info.html` legge la tabella `sedi` per creare dinamicamente la galleria fotografica.
- Le fotografie sono conservate nella cartella `assets/luoghi` del progetto. Supabase contiene i loro percorsi.

La gestione dei contenuti è quindi passata dai file JSON locali, poi da Google Fogli, al database Supabase.

### Aggiornamento e sicurezza

Gli eventi e le sedi possono essere aggiornati attraverso il Table Editor di Supabase, senza modificare direttamente il codice HTML.

Su entrambe le tabelle è attiva la Row Level Security (RLS).

Sono state configurate policy per consentire la lettura pubblica dei dati.

Il sito utilizza una Publishable key. Le Secret key non vengono inserite nel codice pubblico.

### Verifiche effettuate

- Importati 6 eventi e 3 sedi.
- Configurate le chiavi primarie.
- Creata la relazione tra eventi e sedi.
- Verificato il funzionamento del programma dinamico.
- Verificato il caricamento delle tre fotografie nella galleria.
- Controllato che mappa e meteo continuino a funzionare.
- Verificata l'attivazione di RLS su entrambe le tabelle.

