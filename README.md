# skate-around-data

Pacchetti di dati per provincia usati dall'app Skate Around (navigatore in skate, offline). Ogni pacchetto contiene il grafo stradale, l'indice degli indirizzi e le tile della mappa di una provincia, e si scarica dalla sezione **Releases**.

`catalogo.json` (nella release `dati`) elenca le province disponibili, con dimensione, versione e SHA-256 di ogni pacchetto.

## Integrità dei pacchetti
L'app confronta l'SHA-256 di ogni zip scaricato con quello scritto nel catalogo: protegge da download corrotti o incompleti. **Non protegge da un repository compromesso**: catalogo e zip stanno nella stessa release, quindi chi potesse modificare la release potrebbe cambiare entrambi, e l'hash risulterebbe comunque coerente.

## Licenza e attribuzione
I dati derivano da © OpenStreetMap contributors e sono distribuiti con licenza Open Database License (ODbL) 1.0: https://www.openstreetmap.org/copyright
Le tile vettoriali seguono lo schema © OpenMapTiles. Gli estratti di partenza vengono da Geofabrik.
