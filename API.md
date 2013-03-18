### Perché le API

Il progetto Gaia vuole unire Croce Rossa e renderla cooperante ed efficiente.

Al fine di ottenerne utilità, il software possiede un endpoint `REST` (delle API).

Questo permette di **creare applicazioni che si integrano completamente con Gaia**, sia per quanto riguarda l'autenticazione (**single sign-on**/login centralizzato) in Croce Rossa, sia per quanto riguarda **l'accesso in lettura e scrittura alla totalità dei dati caricati sullo stesso sistema**.

Accedere in modo automatizzato al progetto ed alla banca dati di Gaia permetterà lo **scambio di dati tra varie applicazioni**.

## Accesso alle API

Non vi è attualmente alcuna necessità di registrare delle API key, in quanto l'accesso è libero. 

Si richiede però un contatto ad **informatica@cricatania.it**.

**È importante capire** che la politica delle API key potrebbe variare da un momento all'altro. Se siamo a conoscenza del vostro progetto, è nostra premura contattarvi prima di qualsiasi cambiamento.

## Comunicare con Gaia

Per comunicare con Gaia, è necessario inviare richieste HTTP di tipo **POST**.

L'endpoint è: `http://gaia.cricatania.it/api.php?a=<AZIONE>`

Dove `<AZIONE>` è il nome del comando da invocare.

**NOTA BENE**: L'indirizzo potrebbe cambiare. Contattateci a informatica@cricatania.it ed informateci del vostro progetto - teniamoci in contatto. Al contempo sarà nostra premura avvisarvi di eventuali cambiamenti o sviluppi.

_Momentaneamente, per motivi di priorità, le API sono in via di sviluppo in sola lettura._


## Struttura di una richiesta

La richiesta viene effettuata come una chiamata POST all'URL, ad es.:

`http://gaia.cricatania.it/api.php?a=welcome`

Come parametri, per tutte le chiamate, è opportuno **TRASMETTERE VIA POST IL PARAMETRO `sid`** che contiene il codice della sessione. Questo viene preso a catena dal parametro `session.id` e posto come parametro `sid` della richiesta successiva. Ovvia eccezione è la prima richiesta (`welcome`) che fornirà il primo codice di sessione.

Questa - ovvero `welcome` - dovrebbe essere effettuata **preliminarmente alle operazioni da parte ogni applicativo**, in quanto permette di determinare lo stato di funzionamento o, ad esempio, manutenzione di Gaia.

## Struttura di una risposta

```javascript
{
    "request": {
        "action": "welcome",
        "parameters": {
            "a": "welcome"
        },
        "time": {
            "date": "2013-03-18 15:05:33",
            "timezone_type": 3,
            "timezone": "Europe\/Rome"
        }
    },
    "session": {
        "id": "ef92acf2e8b6085672e39b4e84df897a7d0b625c779",
        "status": "anonymous",
        "user": false,
        "expires": {
            "date": "2013-03-18 14:05:33",
            "timezone_type": 1,
            "timezone": "+00:00"
        }
    },
    "response": {
        "version": 1,
        "name": "Diefenbaker",
        "vendor": "Croce Rossa Italiana",
        "copyright": "\u00a92012 Croce Rossa Italiana",
        "status": "Online and working",
        "docs": "No publicy available docs yet."
    }
}
```

Come si può notare, la risposta è **sempre** formata dai tre oggetti seguenti:

1. **request** : Questo contiene l'azione richiamata e conferma la ricezione dei parametri POST inviati.
 * **request.parameters** elenca i parametri POST ricevuti correttamente.
 * **request.time** contiene informazioni sull'orario del server, che dovrebbe essere usato come punto di riferimento per tutte le operazioni che riguardano le marche temporali.


2. **session** : Contiene informazioni sulla sessione. 
 * **session.id** contiene il codice della sessione. **IMPORTANTE**: Questo dovrà essere inviato come parametro `sid` ad **OGNI** richiesta successiva, al fine di mantenere la sessione attiva (anche se non si ha intenzione di effettuare il login).
 * **session.status** contiene `anonymous` o `logged`, a seconda dello stato dell'utente;
 * **session.user** contiene `false` oppure un oggetto che rappresenta il volontario identificato;
 * **session.expires** contiene l'informazione temporale sulla scadenza della sessione. Notasi che questa viene post posta ad ogni richiesta e dovrebbe quindi essere aggiornata internamente al software ad ogni nuova richiesta.


3. **response** : Contiene la risposta del server.

 ** IN CASO DI ERRORE **, sarà sempre presente:
 * **response.error**, contenente
 * * **response.error.code** ovvero il codice dell'errore;
 * * **response.error.message** ovvero un messaggio sintetico sull'errore;


# Elenco operazioni API

* [API:Login](https://github.com/CroceRossaCatania/gaia/wiki/API:Login) login utente
* [API:Me](https://github.com/CroceRossaCatania/gaia/wiki/API:Me) dettagli sull'utente attualmente loggato


### Necessità particolari?

Se doveste avere urgenza o priorità per determinate funzioni o accesso a certi dati, contattateci ad informatica@cricatania.it e cercheremo di accontentarvi.