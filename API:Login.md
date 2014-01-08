Questo documento descrive la procedura di login usando le nuove API (attive da Gennaio 2014).

## Procedura di Login

1. **Opzionale**:Chiamare il metodo `ciao` con il parametro `sid` dell'ultima sessione e verificare il flag `sessione.identificato` per controllare se la sessione e' ancora valida (utente gia' identificato).
2. **Richiedere un URL di login**: Chiamando `login`, `risposta.url` conterra' un URL (es. https://gaia.cri.it/?p=login&token=CODICETOKEN).
3. **Aprire il browser del dispotivio e lasciare effettuare il login all'utente**. Non interferire con il comportamento del browser o javascript.
4. **Controllare in background lo stato del login**. Chiamando `ciao` periodicamente e controllando `sessione.identificato` sara' possibile controllare lo stato del login. Una volta effettuato, chiudere il browser e continuare.
5. **Opzionale**: Quando finito, chiamare `logout` per terminare la sessione.


# Richieste

## Metodo: `login`

### Parametri POST JSON
 * `metodo`: "login"
 * `key`: API Key dell'applicazione

### Risposta esempio
```json
{
    <...>,
    "sessione": {
        <...>,
        "identificato": false,
        "id": "f2bb4cbc25646b9f4095386bcb44167a3b7d982b873"
    },
    "risposta": {
        "url": "https://gaia.cri.it/?p=login&token=tyK8e3QGrFlVsAYx2aLpbmjRIg"
    }
}
```


## Metodo: `logout`

### Parametri POST JSON
 * `metodo`: "logout"
 * `sid`: codice sessione da `sessione.id`
 * `key`: API Key dell'applicazione

### Risposta esempio
```json
{
    <...>,
    "risposta": {
        "ok": true
    }
}
```
