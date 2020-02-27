### Elenco casi d'uso principali: <br>
* **Acquisisci Posizione**
* **Trova Auto**
----------------------------------------------------------------------------------------------------------------
## Caso d'uso: Acquisisci Posizione
**Scopo**: fare acquisire la posizione desiderata dall'utente(si presuppone sia quella in cui la macchina è stata parcheggiata) <br>
**Livello**: Utente <br>
**Attore Primario**: Utente <br>
**Stackeholder e Interessi**: <br>
* L'utente vuole, tramite l'app, poter acquisire precisamente la posizione di dove la macchina è stata parcheggiata <br>

**Precondizioni**: Nessuna <br>
**Successo garantito**:L'utente viene informato del successo dell'acquisizione della posizione <br><br>
**Scenario principale di successo**: <br>
1. L'utente apre l'app <br>
1. l'app gli propone la possibilità di acquisire la posizione <br>
1. L'utente decide di acquisire la posizione <br>
1. Il software, a questo punto, acquisirà e salverà la posizione dell'utente(quindi quella dell'automobile) <br>
1. Il software, inoltre, propone anche all'utente la possibilità di scattare una foto a un qualche cosa di simbolico per riconoscere esattamente il luogo del parcheggio che sarà associata alla posizione in corso di acquisizione e verrà proposta in seguito
1. Il software segnala all'utente dell'avvenuto successo <br>
1. L'utente chiude l'app <br><br>
**Scenario Alternativo**: <br>
* Il software non riesce ad acquisire la posizione <br>
1. L'utente viene segnalato dell'errore e del motivo per cui il software non sia riuscito ad acquisire la posizione
1. Una volta capito il problema, il software consiglia un'azione all'utente per risolvere l'anomalia

----------------------------------------------------------------------------------------------------------------

## Caso d'uso: Trova Auto
**Scopo**: Indicare il punto su una mappa di dove si trova la macchina dell'utente(e cioè, dell'ultima posizione acquisita dall'utente) <br>
**Livello**: Utente <br>
**Attore Primario**: Utente <br>
**Stackeholder e Interessi**: <br>
* L'utente vuole, tramite l'app, vedere precisamente la posizione di dove la macchina è stata parcheggiata <br>

**Precondizioni**: L'utente deve aver acquisito la posizione tramite l'app di quando la macchina è stata parcheggaita <br>
**Successo garantito**:All'utente viene mostrata una mappa in cui è indicato il punto di dove la macchina si trova e il punto di dove l'utente si trova <br><br>
**Scenario principale di successo**: <br>
1. L'utente apre l'app <br>
1. l'app gli propone la possibilità di trovare la sua auto <br>
1. L'utente decide di trovare la sua auto <br>
1. Il software, a questo punto, proporrà all'utente una mappa dell'ultima posizione acquisita tramite l'app e la propria in quel momento <br>
1. L'utente può avere la possibilità di impostare un percorso visibile verso la sua auto tramite l'app <br><br>
**Scenario Alternativo**: <br>
* Il software non riesce a mostrare la mappa <br>
1. L'utente viene segnalato dell'errore e del motivo per cui il software non sia riuscito a mostrare la mappa
1. Una volta capito il problema, il software consiglia un'azione all'utente per risolvere l'anomalia


