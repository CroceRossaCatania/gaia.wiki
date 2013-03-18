# Richiesta

## Azione: `login`

## Parametri POST
 * `email`: l'email dell'utente
 * `password`: password dell'utente

# Risposta

## Campo mancante

```javascript
{
    [...],
    "response": {
        "error": {
            "code": 1011,
            "message": "Field missing",
            "timestamp": 1363616751,
            "log": "20130318152551 [ERR #1011]: Field missing\temail\n",
            "extra": "email"
        }
    }
}
```

## Email errata

```javascript
{
    [...],
    "response": {
        "email": "wroing",
        "password": "wrong",
        "login": false
    }
}
```

## Password errata

```javascript
{
    [...],
    "response": {
        "email": "correct",
        "password": "wrong",
        "login": false
    }
}
```


## Login effettuato
```javascript
{
    [...],
     "session": {
        "id": "2ba8e393f7d53bd9ab69e1a7bf02662dc45ab7be212",
        "status": "logged",
        "user": {
            "id": "218",
            "nome": "Alfio Emanuele",
            "cognome": "Fresta"
        },
        "expires": {
            "date": "2013-03-18 14:29:26",
            "timezone_type": 1,
            "timezone": "+00:00"
        }
    },
    "response": {
        "email": "correct",
        "password": "correct",
        "login": true
    }
}
```
