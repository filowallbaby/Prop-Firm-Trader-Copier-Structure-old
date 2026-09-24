# Prop Firm Trader Copier Structure

Copy trading da un conto MetaTrader 5, il master, verso più coppie di conti prop/broker distribuite su diverse VPS Windows. Ogni operazione del master viene copiata 1:1 sul conto prop e aperta in direzione opposta, con volume ridotto, su un conto broker di copertura.

L'ho scritto per il mio trading personale e lo pubblico così com'è. Nei log e nella dashboard il programma si chiama PropTrade.

## Come funziona

La madre (`mother/orchestrator`) gira sulla VPS del conto master. Ogni `check_interval` secondi legge le posizioni del master su `master.symbol`, riconosce aperture, chiusure e modifiche di TP/SL e le invia come segnali alle figlie via WebSocket. Espone anche la REST API e la dashboard (`dashboard/frontend`).

Le figlie (`child/receiver`) girano sulle altre VPS: ognuna si collega alla madre e replica i segnali sulle proprie coppie prop/broker. Ogni conto MT5 gira in un processo separato, perché la libreria MetaTrader5 lavora con un solo terminale per processo.

Quando il master apre una posizione, su ogni coppia il conto prop ne apre una nella stessa direzione, con lo stesso volume, TP e SL. Il conto broker ne apre invece una in direzione opposta, con volume `volume_master * volume_ratio` e TP/SL scambiati: il TP del broker è lo SL del master e viceversa, quindi se il master ha solo il TP il broker riceve solo lo SL, e se ha solo lo SL riceve solo il TP. Le modifiche di TP/SL seguono la stessa regola. Quando il master chiude, la figlia chiude le posizioni su entrambi i conti.

Il volume ratio si calcola per ogni coppia:

```
volume_ratio = (recovery_amount * 10) / challenge_amount
```

Con i valori di `child/receiver/config.sample.yaml` (recovery 1000, challenge 100000) il ratio è 0.1: se il master apre 1.0 lotto long, il conto prop apre 1.0 long e il broker 0.1 short. In pratica, se il conto prop perde il 10% di `challenge_amount`, il broker guadagna circa `recovery_amount` (con lo stesso contract size sui due conti e senza contare spread, commissioni e swap).

Prima di inviare l'ordine ogni conto adatta il volume a minimo, massimo e passo del simbolo sul proprio broker, arrotondando per difetto al passo. Con volumi piccoli il lotto del broker può finire al minimo consentito (per esempio 0.01) e non essere più proporzionale.

La figlia non usa il simbolo contenuto nel segnale: ogni conto opera sul `prop_symbol` o `broker_symbol` della sua coppia, che deve quindi essere lo stesso strumento di `master.symbol`. Se il broker usa un nome diverso (`XAUUSD.a`, `XAUUSDm`, `GOLD` e simili) il worker prova da solo le varianti più comuni. Il simbolo scelto compare nel log della figlia e nella dashboard, e al primo avvio conviene controllarlo.

## Struttura del progetto

```
mother/orchestrator/     VPS madre
  main.py                avvio: monitor MT5, server WebSocket, REST API
  config.py              caricamento e validazione del config
  mt5_monitor.py         controllo delle posizioni del master
  websocket_server.py    connessioni e autenticazione delle figlie
  rest_api.py            REST API e dashboard
  state_manager.py       stato in memoria: VPS, segnali, posizioni e storico
  config.sample.yaml
child/receiver/          VPS figlia
  main.py                avvio: coppie MT5 e connessione alla madre
  config.py              caricamento e validazione del config
  websocket_client.py    connessione alla madre con riconnessione
  pair_manager.py        logica delle coppie prop/broker
  mt5_worker.py          un processo per ogni conto MT5
  config.sample.yaml
shared/                  modelli, protocollo e cifratura del config
dashboard/frontend/      index.html, style.css, app.js
generate_tokens.py       genera i token per le figlie
encrypt_config.py        cripta un config.yaml in config.enc
requirements.txt
```

## Requisiti

- Windows su ogni VPS: il pacchetto `MetaTrader5` esiste solo per Windows.
- Python 3.10 o successivo.
- Un'installazione separata di MetaTrader 5 per ogni conto: una per il master sulla madre e due per ogni coppia sulle figlie. Nel config va il percorso del `terminal64.exe` di ciascuna, e la figlia non parte se due conti usano lo stesso percorso.
- Algo Trading attivo nei terminali di prop e broker, altrimenti gli ordini vengono rifiutati.

Dalla cartella principale del progetto:

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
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

Conviene avviare prima la madre e poi le figlie. Ogni programma va lanciato dalla propria cartella: lì crea la cartella `logs` e cerca `config.yaml`, a meno che la variabile d'ambiente `CONFIG_PATH` indichi un altro file.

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

La dashboard è su `http://IP_MADRE:8080/dashboard` (la porta è `api_port`) e mostra lo stato delle figlie e le posizioni aperte su prop e broker. Riceve i dati dal WebSocket `/ws/dashboard` e si aggiorna ogni volta che una figlia invia il suo stato, cioè ogni `status_interval` secondi e subito dopo ogni trade; a ogni apertura, chiusura o modifica di TP/SL del master mostra anche una notifica. I profitti mostrati sono solo quelli flottanti delle posizioni ancora aperte: quando una posizione si chiude, il suo risultato esce dai totali.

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
