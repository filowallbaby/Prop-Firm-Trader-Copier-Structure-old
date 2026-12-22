# PropTrade: un master MT5, due conti per coppia

Ho scritto PropTrade per copiare le operazioni del mio conto master. Un esempio con i valori della [configurazione di prova](child/receiver/config.sample.yaml): se il master apre **1 lotto long**, il conto prop apre **1 lotto long** e il broker **0,1 lotti short**. Quando il master chiude la posizione, il programma prova a chiuderle entrambe. Nei log e nella dashboard trovi il nome PropTrade.

Sulla VPS del master gira la [madre](mother/orchestrator). Controlla un solo simbolo e manda alle [figlie](child/receiver) un messaggio quando vede un'apertura, una chiusura totale o un cambio di take profit o stop loss. Ogni figlia gestisce le coppie prop/broker della sua VPS. Ogni conto ha un terminale MT5 e un processo propri: la libreria Python può lavorare con un solo terminale per processo.

## Da dove vengono gli 0,1 lotti

Per ogni coppia, il volume del broker è quello del master moltiplicato per `(recovery_amount * 10) / challenge_amount`. Nell'esempio, `1000 * 10 / 100000 = 0,1` (nel file YAML i decimali si scrivono col punto). A parità di dimensione del contratto, a una perdita del 10% sul capitale della challenge corrisponderebbe sul broker un guadagno di circa `recovery_amount`, prima di spread, commissioni e swap.

Il conto prop copia il take profit e lo stop loss del master. Sul broker sono scambiati perché il verso è opposto: se il master imposta solo il take profit, il broker riceve solo lo stop loss. Vale anche per le modifiche successive.

Prima di inviare un ordine, ogni conto adatta i lotti al minimo, al massimo e al passo consentiti dal proprio broker, arrotondando per difetto al passo. Se il minimo è 0,01 lotti, con un ordine molto piccolo il rapporto effettivo può quindi essere diverso da quello configurato.

Imposta `prop_symbol` e `broker_symbol` sullo stesso strumento di `master.symbol`: la figlia usa i nomi della coppia, non quello che arriva nel segnale. Se il broker chiama l'oro `XAUUSD.a`, `XAUUSDm` o `GOLD`, il worker prova alcune varianti. Al primo avvio controlla il nome scelto nel log o nella dashboard.

## Requisiti

- Windows su ogni VPS: il pacchetto `MetaTrader5` esiste solo per Windows.
- Python 3.10 o successivo.
- Un'installazione separata di MetaTrader 5 per ogni conto: una per il master sulla madre e due per ogni coppia sulle figlie. Nel config va il percorso del `terminal64.exe` di ciascuna, e la figlia non parte se due conti usano lo stesso percorso.
- Algo Trading attivo nei terminali di prop e broker, altrimenti gli ordini vengono rifiutati.

Apri PowerShell nella cartella del progetto, su ogni VPS:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## Configurazione

### Token

```
python generate_tokens.py
```

Lo script chiede quante figlie ci sono e stampa la lista `auth_tokens` per la madre e la coppia `vps_id` / `auth_token` per ogni figlia. I token non vengono salvati, quindi vanno copiati subito nei config.

### Madre

```
cd mother\orchestrator
copy config.sample.yaml config.yaml
```

| Chiave | Significato |
|---|---|
| `vps_id` | nome della madre nei log, facoltativo (default `mother`) |
| `master.login`, `master.password`, `master.server` | credenziali del conto master |
| `master.path` | percorso del `terminal64.exe` del master |
| `master.symbol` | simbolo da copiare, scritto esattamente come lo chiama il broker del master |
| `websocket_port` | porta a cui si collegano le figlie (8765 nel sample) |
| `api_port` | porta di REST API e dashboard (8080 nel sample) |
| `check_interval` | secondi tra due controlli delle posizioni, facoltativo (default 0.5) |
| `auth_tokens` | lista con un token per ogni figlia, anche quando la figlia è una sola; con la lista vuota l'autenticazione è disattivata |

Le due porte devono essere diverse e comprese tra 1024 e 65535.

### Figlia

Su ogni VPS figlia:

```
cd child\receiver
copy config.sample.yaml config.yaml
```

| Chiave | Significato |
|---|---|
| `vps_id` | nome della figlia, diverso per ogni VPS |
| `mother_url` | indirizzo della madre, per esempio `ws://IP_MADRE:8765` |
| `auth_token` | uno dei token in `auth_tokens` della madre |
| `status_interval` | secondi tra due invii di stato alla madre, facoltativo (default 5) |
| `pairs` | lista delle coppie prop/broker |

Ogni coppia ha un `pair_id` univoco, `recovery_amount` e `challenge_amount` per il ratio, e i dati dei due conti: `prop_login`, `prop_password`, `prop_server`, `prop_path`, `prop_symbol` e gli stessi campi con prefisso `broker_`.

All'avvio entrambi i programmi controllano il config e, se manca un campo o un valore non va bene, si fermano elencando gli errori. Un percorso di MT5 inesistente produce solo un avviso nel log.

### Config criptato (facoltativo)

Per non lasciare le password in chiaro sul disco, dalla cartella principale:

```
python encrypt_config.py mother\orchestrator\config.yaml
python encrypt_config.py child\receiver\config.yaml
```

Lo script scrive `config.enc` nella stessa cartella del file YAML e, se non esiste già, crea lì anche `config.key`. Quando trova `config.enc` il programma legge quello, quindi `config.yaml` si può cancellare. Per cambiare configurazione si ricrea `config.yaml` e si rilancia lo script con `--force`.

`config.key` deve restare solo su quella macchina: senza chiave `config.enc` non si legge, ma chi ha anche la chiave può decriptarlo. Quando crea una chiave nuova, lo script ne restringe i permessi all'utente corrente.

## Avvio

Per la prima prova usa conti demo, con il master senza posizioni aperte sul simbolo. I ticket sono tenuti in memoria: prima di riavviare un processo con operazioni in corso, leggi i [limiti sui riavvii](#limiti-noti). Tieni la [dashboard sulla rete privata](#sicurezza).

Lancia prima la madre sulla sua VPS e poi la figlia sulla propria, partendo in entrambi i casi dalla cartella del progetto. Ciascun programma scrive in `logs` e cerca `config.yaml` nella cartella da cui lo avvii. Per indicargli un altro file puoi impostare `CONFIG_PATH`.

```
cd mother\orchestrator
python main.py
```

```
cd child\receiver
python main.py
```

La figlia collega prima tutti i conti, poi si connette alla madre e le manda lo stato delle coppie ogni `status_interval` secondi. Se la madre non risponde o chiude la connessione, la figlia riprova da sola con un'attesa che parte da 5 secondi e raddoppia fino a 60.

I log vanno a console e in `logs\mother_AAAAMMGG.log` o `logs\child_AAAAMMGG.log`, con la data di avvio. I processi MT5 della figlia scrivono solo in console.

Per fermare un programma basta Ctrl+C. La figlia aspetta che l'eventuale segnale in corso sia completato su prop e broker, poi chiude la connessione e scollega i conti.

## Dashboard e REST API

Apri `http://IP_MADRE:8080/dashboard` dalla rete privata (se hai cambiato `api_port`, usa quella porta). Vedrai quali figlie sono collegate e quali posizioni sono aperte sui conti prop e broker. **Il totale è il profitto flottante**: quando chiudi una posizione, il suo risultato scompare dal totale. Non è lo storico dei guadagni.

La pagina riceve gli aggiornamenti da `/ws/dashboard`: uno ogni `status_interval` secondi da ciascuna figlia e uno dopo ogni trade. Le aperture, le chiusure e le modifiche di TP/SL sul master generano anche una notifica.

| Endpoint (GET) | Contenuto |
|---|---|
| `/` | stato del servizio |
| `/api/summary` | riepilogo: figlie online e totali, segnali attivi, numero di posizioni di master, prop e broker, profitto flottante di prop e broker e la loro somma |
| `/api/vps` | stato di tutte le figlie, anche offline, con le loro coppie |
| `/api/vps/{vps_id}` | stato di una figlia, 404 se non si è ancora collegata |
| `/api/signals` | segnali di apertura delle posizioni del master non ancora chiuse, con TP e SL com'erano all'apertura |
| `/api/master/positions` | posizioni del master su `master.symbol` all'ultimo controllo, con prezzo corrente e profitto |
| `/api/history?limit=100` | ultimi risultati dei trade inviati dalle figlie (ne restano in memoria al massimo 1000) |
| `/api/connected` | `vps_id` delle figlie connesse in questo momento |

FastAPI genera anche la documentazione su `/docs`. Lo stato è solo in memoria: al riavvio della madre riparte da zero.

## Protocollo

Madre e figlie si scambiano messaggi JSON nella forma `{"type": ..., "payload": ..., "timestamp": ...}`. La figlia apre la connessione con un messaggio `auth` (`vps_id` e `token`) e la madre risponde con `auth_ok`, oppure con `auth_failed` e chiude.

Poi la madre manda i `trade_signal`, con `signal_id`, `action` (open, close o modify), `master_ticket`, `symbol`, `direction`, `volume`, `tp` e `sl`, e ogni 30 secondi un `ping`. La figlia manda lo `status_update` periodico, un `trade_result` dopo ogni segnale con l'esito su ogni coppia, il `pong` in risposta al ping e un `error` quando un segnale non è valido o la sua esecuzione si interrompe.

## Sicurezza

REST API e dashboard non hanno autenticazione, accettano richieste da qualunque origine e ascoltano su tutte le interfacce. Mostrano login, saldi, posizioni e profitti dei conti, quindi la `api_port` va tenuta chiusa nel firewall e raggiunta solo tramite VPN o tunnel SSH.

Le figlie si autenticano con i token di `auth_tokens`. Con la lista vuota chiunque può collegarsi, e la madre lo segnala nel log all'avvio. Il token non è legato al `vps_id`, e una nuova connessione con lo stesso `vps_id` sostituisce quella precedente.

Il WebSocket della madre è in chiaro (`ws://`), quindi token e segnali viaggiano senza cifratura. Conviene aprire la `websocket_port` solo agli IP delle figlie, oppure usare una VPN o un reverse proxy TLS davanti alla madre (nel caso del proxy, `mother_url` inizia con `wss://`).

`config.yaml`, `config.enc`, `config.key` e `logs/` sono in `.gitignore` e non vanno mai committati né condivisi.

## Limiti noti

- Si copia un solo simbolo: le posizioni del master su simboli diversi da `master.symbol` vengono ignorate.
- Si copiano solo le posizioni: aperture, chiusure totali e modifiche di TP/SL. Le chiusure parziali del master non vengono replicate, e un suo ordine pendente arriva alle figlie solo quando viene eseguito, come apertura a mercato.
- I segnali non vengono salvati: una figlia disconnessa quando arriva un segnale lo perde.
- Se all'avvio la connessione a un conto MT5 fallisce, nessuno dei due programmi ci riprova. La madre resta accesa ma non controlla il master e non manda segnali. La figlia lavora con i conti collegati, anche quando nella stessa coppia l'altro conto è fermo e la copertura resta a metà. Dopo ogni avvio conviene controllare nel log che tutti i conti risultino connessi.
- L'associazione tra ticket del master e ticket di prop e broker è solo in memoria. Una figlia riavviata con posizioni aperte non le riconosce più: modifiche e chiusura del master non arrivano a quelle posizioni, che vanno gestite a mano.
- Quando la madre riparte, tratta come nuove le posizioni già aperte sul master e ne rimanda l'apertura. Di solito il segnale va perso, perché il primo controllo avviene prima che le figlie si ricolleghino. Se arriva, una figlia che ha già quel ticket lo ignora, mentre una che non lo conosce apre una posizione nuova al prezzo del momento. Le figlie rimaste accese continuano comunque a ricevere modifiche e chiusura di quelle posizioni. Per sicurezza conviene riavviare la madre quando il master non ha posizioni aperte sul simbolo.

## Avvertenze

Il trading con denaro reale comporta rischi e si possono perdere soldi su entrambi i lati della copertura. Non do garanzie di alcun tipo: il software va provato a lungo su conti demo prima di usarlo su conti reali.

Molte prop firm vietano nei loro termini il copy trading, l'hedging tra conti diversi o le posizioni opposte su conti esterni, e possono annullare la challenge o negare il payout. Prima di usarlo vanno lette le regole della propria prop firm.

## Licenza

Nessuna licenza: tutti i diritti riservati.
