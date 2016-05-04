# Apilogility REST/Full API man page

## Formato generale:
```
Http [GET|PUT|POST|DELETE] api.log-energy.com/rest/v1.0/<api_name>[/<plant_name>[/<api_param>,...]]/<sign>
```

Il server controlla che sia usato il metodo Http atteso dall'API richiesta. In caso di difformità ritorna ```response = 501```.

**api_name** il server valida l'```api_name``` passato per tutte le chiamate e ritorna ```response = 502``` nel caso l'API non esista.

**plant_name** il server valida il ```plant_name``` passato per tutte le chiamate e ritorna ```response = 503``` nel caso l'impianto non appartenga alla lista di quelli configurati.

**sign** è il campo validatore dell'autenticità dell'apparecchiatura che ha chiamato l'API e dell'integrità dell'URL. Corrisponde all'MD5 della stringa API (URL completo escluso il nome di dominio) con la salt string ```MRDP```. Es.: ```md5("/rest/v1.0/get_string_config/Test(1)/MRDP")```. Nel caso in cui il server non riscontri un **sign** corretto ritorna ```response = 500```.

**Attenzione**  
Tutti i campi in POST devono essere stringhe JSON **base64 encoded**

---

## API per il caricamento dadi da un datalogger

### POST

```
Http POST /rest/v1.0/datalog/<serial_ID>/<sign>
```

**serial_ID** = Identificativo del datalogger. Es. `GrimmyZero:0001230123`

I campi di riferimento sono:

* ```data``` : stringa JSON con tutti i dati da caricare, nella forma Chiave/Valore. es: 

```
{"Energia importata": 1004.05, "Energia esportata": 845.09, "Temperatura esterna": 25.10 }
```
Equivalente **base64 encoded**:
```
eyJFbmVyZ2lhIGltcG9ydGF0YSI6IDEwMDQuMDUsICJFbmVyZ2lhIGVzcG9ydGF0YSI6IDg0NS4wOSwgIlRlbXBlcmF0dXJhIGVzdGVybmEiOiAyNS4xMCB9
```