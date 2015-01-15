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


```json
{
  "risposta": {
    "anagrafica": {
      "avatar": {
        "10": "https://gaia.cri.it/upload/avatar/10/22.jpg?t=1421335171",
        "20": "https://gaia.cri.it/upload/avatar/20/22.jpg?t=1421335171",
        "80": "https://gaia.cri.it/upload/avatar/80/22.jpg?t=1421335171"
      },
      "cellulare": "3892434826",
      "cellulareServizio": "",
      "codiceFiscale": "FRSLMN94M19XXXXW",
      "cognome": "Fresta",
      "dataNascita": "10/10/1974",
      "email": "alfio.emanuele.f@gmail.com",
      "emailServizio": null,
      "nome": "Alfio Emanuele",
      "sesso": "Maschio",
      "appartenenze": [
        {
          "comitato": {"id": "24", "nome": "Catania"},
          id: "5181"
          "inizio": "2013-09-30T20:11:50+02:00"
          stato: {"id": 40, "nome": "Volontario"}
        }
      ],
      "delegazioni": []
```