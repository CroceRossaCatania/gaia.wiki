Questo documento descrive la procedura di login usando le nuove API (attive da Gennaio 2014).

# Richieste

## Metodo: `attivita`
Ottiene l'elenco dei turni tra `inizio` e `fine` a cui l'utente identificato puo' partecipare.

### Parametri POST JSON
 * `metodo`: "attivita"
 * `inizio`: **String** Data di inizio range in formato ISO 8601
 * `fine`: **String** Data di fube range in formato ISO 8601
 * `key`: API Key dell'applicazione

### Risposta esempio
```json
{
    "risposta": {
        "turni": [
            {
              "turno": {"id": "25266", "nome": "Mattina"},
              "attivita": {"id": "185", "nome": "Catania - Centrale Operativa e Eccedenza 118 -"},
              "colore": "#14CC00",
              "fine": "2015-01-12T14:00:00+01:00",
              "inizio": "2015-01-12T07:00:00+01:00",
              "organizzatore": {
                "coordinate": ["37.5142589", "15.0844381"],
                "email": "cp.catania@cri.it",
                "id": "24",
                "indirizzo": "Via Etnea, 353, 95125 Catania CT, Italia",
                "nome": "Catania",
                "telefono": "095434129",
                "volontari": 632
              },
              "url": "https://gaia.cri.it/?p=attivita.scheda&id=185#25266"
            },
            <...>
    }
}
```

