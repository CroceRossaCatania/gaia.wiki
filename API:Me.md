# Richiesta

## Azione: `me`

## Parametri POST
 * `sid`: codice della sessione di un utente loggato, ottenuto da **session.id** della richiesta precedente;


# Risposta

## Esempio risposta

```javascript
{
    "request": {
        "action": "me",
        "parameters": {
            "sid": "99c1465d84f1835af22b32d11c01a22dbcf7bb32217",
            "a": "me"
        },
        "time": {
            "date": "2013-03-18 15:41:44",
            "timezone_type": 3,
            "timezone": "Europe\/Rome"
        }
    },
    "session": {
        "id": "99c1465d84f1835af22b32d11c01a22dbcf7bb32217",
        "status": "logged",
        "user": {
            "id": "218",
            "nome": "Alfio Emanuele",
            "cognome": "Fresta"
        },
        "expires": {
            "date": "2013-03-18 14:41:44",
            "timezone_type": 1,
            "timezone": "+00:00"
        }
    },
    "response": {
        "anagrafica": {
            "nome": "Alfio Emanuele",
            "cognome": "Fresta",
            "codiceFiscale": "FRSLM...M19F158W",
            "email": "alfioemanuele.fresta@cricatania.it"
        },
        "appartenenze": [
            {
                "id": "48",
                "comitato": {
                    "id": "10",
                    "nome": "Comitato Locale Jonico-Giarre ~ Giarre"
                },
                "inizio": "Sat, 01 Jan 2011 00:00:00 +0000",
                "fine": "Thu, 01 Jan 1970 00:00:00 +0000",
                "stato": {
                    "id": "40",
                    "nome": null
                },
                "attuale": true
            }
        ]
    }
}
```
