## `Protocollo ARP`

Il **protocollo ARP** (Address Resolution Protocol) è un protocollo di **livello 2** (H2N) dello stack TCP/IP, anche se interagisce con il livello 3 (Internet - IP). Il suo scopo è quello di **tradurre** (mappare) un indirizzo IP (che opera a livello 3) in un indirizzo MAC (Media Access Control), necessario per l'instradamento dei pacchetti in una **rete locale** (LAN). ARP è utilizzato principalmente nelle reti Ethernet e funziona solo all'interno di una singola rete locale, dove gli host comunicano direttamente.

Riassumento ARP consente la comunicazione tra dispositivi di rete traducendo (mappando) gli indirizzi logici (IP) in indirizzi fisici (MAC), permettendo così l'invio di pacchetti all'interno della LAN.

### `Come funziona ARP`

Il protocollo ARP funziona tramite una procedura di richiesta e risposta per mappare un indirizzo IP a un indirizzo MAC all'interno di una rete locale (LAN).

1. **Host controlla la propria cache ARP**:
   L'host che deve inviare il pacchetto verifica prima la propria tabella ARP per vedere se l'indirizzo IP di destinazione è già associato a un indirizzo MAC. Se trova una corrispondenza, utilizza quell'indirizzo MAC per inviare direttamente il pacchetto. Se non lo trova, procede con il passaggio successivo.

2. **Host invia richiesta ARP (ARP Request | Broadcast)**:
    Quando un host (mittente) deve comunicare con un altro host nella stessa rete locale e non conosce l'indirizzo MAC del destinatario, invia un pacchetto ARP Request.
    
    - **Tipo di messaggio**: La richiesta è un **`broadcast`** (indirizzo MAC di destinazione `FF:FF:FF:FF:FF`) e viene inviata a tutti gli host della rete.
    
    - **Contenuto**: Il pacchetto contiene l'indirizzo IP del destinatario di cui si vuole conoscere l'indirizzo MAC.

3. **Tutti gli host ricevono la richiesta ARP**:
    Poiché la richiesta è un broadcast, tutti gli host della rete ricevono il messaggio ARP Request.

4. **Host destinatario invia risposta ARP (ARP Reply | Unicast)**:
    L'host con l'indirizzo IP corrispondente alla richiesta invia una ARP Reply in risposta al mittente.

    - **Tipo di messaggio**: La risposta ARP è un **`unicast`**, cioè viene inviata direttamente all'host richiedente.
    
    - **Contenuto**: Il pacchetto contiene l'indirizzo MAC dell'host destinatario, permettendo così al mittente di sapere come instradare i pacchetti successivi.

5. **Memorizzazione nella ARP Cache**: **Sia il mittente che il destinatario memorizzano i risultati del mapping (IP ↔ MAC)** nelle loro ARP Cache (tabella temporanea), per evitare di ripetere il processo per le future comunicazioni a breve termine. Le voci nella cache hanno una durata limitata e vengono rimosse dopo un periodo di inattività.

#### Esempio pratico:

- Il router A riceve un pacchetto e, dalla tabella di routing, scopre che deve inviarlo al **router B**.
- Il router A conosce l'indirizzo IP del router B (prossimo hop), ma non il suo indirizzo MAC.
- Il router A invia una **richiesta ARP** in broadcast sulla rete locale: "Chi ha l'IP del router B?".
- Il router B risponde con il proprio indirizzo MAC.
- Il router A memorizza questo indirizzo MAC e invia il pacchetto al router B a livello di rete locale.

### `Tabella ARP`

La **Tabella ARP** o **Cache ARP** è una memoria temporanea in cui ogni host della rete memorizza le associazioni tra gli indirizzi IP e i corrispondenti indirizzi MAC (hardware). Questa cache consente di evitare richieste ARP ripetute, migliorando le prestazioni della rete e riducendo il traffico generato da questi messaggi.

Ogni volta che un host esegue una risoluzione ARP con successo, l'associazione tra l'indirizzo IP e l'indirizzo MAC ottenuta viene memorizzata in questa tabella per un periodo limitato, noto come Time To Live (TTL). Il TTL determina per quanto tempo l'associazione rimarrà valida nella cache; trascorso questo tempo, l'entrata scade e deve essere rimossa o aggiornata.

- **Caching temporaneo**: Ogni risoluzione ARP IP/MAC viene salvata temporaneamente, riducendo il carico sulla rete.
  
- **Ottimizzazione** del traffico: Inserendo il proprio indirizzo IP/MAC nella richiesta, l'host può rispondere più velocemente senza dover ripetere la richiesta.
  
- **Visualizzazione**: Gli amministratori possono controllare le associazioni IP/MAC attualmente memorizzate per la diagnostica e la gestione della rete.
  
- **TTL (Time To Live)**: Indica il tempo di validità di ciascuna associazione nella cache; dopo il TTL, l'entrata viene rimossa, costringendo l'host a eseguire nuovamente la risoluzione ARP per ottenere l'indirizzo MAC corrispondente.

Le **tabelle ARP** possono essere rese **persistenti**, ovvero le associazioni tra indirizzi IP e MAC possono essere configurate per rimanere nel sistema anche dopo la scadenza del Time To Live (TTL). Tuttavia, questa scelta comporta un **compromesso tra sicurezza e flessibilità**. Rendere statiche le tabelle ARP di più host in una rete può diventare complesso da gestire e mantenere, poiché qualsiasi cambiamento nell'hardware o nella configurazione richiederebbe un aggiornamento manuale delle tabelle.

| Indirizzo IP      | Indirizzo MAC     | TTL       |
| ----------------- | ----------------- | --------- |
| 222.222.222.221   | 88-B2-2F-54-1A-0F | 13:45:00  |
| 222.222.222.223   | 5C-66-AB-90-75-B1 | 13:52:0   |

### `ARP Request Unicast`

Le **richieste ARP** possono essere inviate come **unicast** anziché multicast. Quando un dispositivo invia una richiesta ARP unicast, significa che conosce già l'indirizzo MAC del destinatario e desidera **verificare che sia ancora valido**. Questo approccio riduce il carico di traffico sulla rete, poiché non invia la richiesta a tutti gli altri host.

Le associazioni tra indirizzi IP e MAC possono cambiare nel tempo. Prima che i record della tabella ARP **scadano** (TTL - Time To Live), i sistemi operativi moderni inviano una richiesta ARP unicast per controllare che le corrispondenze tra indirizzi IP e MAC siano ancora corrette.

### `Analizzare Richiesta e Risposta ARP`

Richiesta ARP

```bash
11:27:33.971604 02:04:06:a2:52:ea > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), lenght 42: Request who-has 192.168.0.2 tell 192.168.0.1, lenght 28
```

Risposta ARP

```bash
11:27:33.971626 02:04:06:a5:35:05 > 02:04:06:a2:52:ea, ethertype ARP (0x0806), lenght 42: Reply 192.168.0.2 is-at 02:04:06:a5:35:05, lenght 28
```

### `Struttura del pacchetto ARP`

I pacchetti ARP contengono le seguenti informazioni fondamentali:

- **Hardware Type (HTYPE)**: Indica il tipo di hardware utilizzato per l'indirizzamento, generalmente Ethernet (valore 1).

- **Protocol Type (PTYPE)**: Indica il tipo di protocollo utilizzato nella richiesta. Per IPv4 è 0x0800, mentre per ARP è 0x0806.

- **Hardware Length (HLEN)**: Lunghezza dell'indirizzo hardware (MAC), generalmente 6 byte.
    
- **Protocol Length (PLEN)**: Lunghezza dell'indirizzo del protocollo (IP), generalmente 4 byte.
    
- **Operation**: Specifica se il pacchetto è una richiesta (1) o una risposta (2).
    
- **Sender Hardware Address (SHA)**: L'indirizzo MAC del mittente.
    
- **Sender Protocol Address (SPA)**: L'indirizzo IP del mittente.
    
- **Target Hardware Address (THA)**: L'indirizzo MAC del destinatario (nella richiesta ARP, è vuoto o null).
    
- **Target Protocol Address (TPA)**: L'indirizzo IP del destinatario.

### `Altro`

- Per forzare l'utilizzo del protocollo ARP, basta collegare due host in una LAN che non hanno mai comunicato tra loro e utilizzare un protocollo di rete, per esempio il protocollo Ping; il protocollo ARP verrà automaticamente eseguito per acquisire i rispettivi indirizzi MAC.