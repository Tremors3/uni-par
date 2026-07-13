> Il **protocollo ICMP** (Internet Control Message Protocol) è un sottoprotocollo di rete, progettato per operare insieme al protocollo IP e svolgere funzioni di segnalazione e testing. Sebbene utilizzi un header simile a quello di IP, ICMP non è affidabile e può essere bloccato da configurazioni di rete, ad esempio tramite firewall, che potrebbero impedire il transito di pacchetti ICMP.

ICMP viene utilizzato per comunicare errori e informazioni diagnostiche tra dispositivi di rete, senza offrire garanzie di recapito. Tra le sue principali funzioni troviamo:

- **Segnalazione di errori**: notifica di problemi come l’esaurimento di risorse di un router (ad esempio, quando il TTL di un pacchetto IP raggiunge zero).

- **Diagnostica e testing**: comandi come ping (per verificare la raggiungibilità di un host) e traceroute (per tracciare il percorso seguito dai pacchetti in rete) si basano su ICMP per funzionare.

In sintesi, ICMP è un protocollo "ad hoc" per la segnalazione di errori e la diagnosi di rete, ma non garantisce che i suoi messaggi siano sempre trasmessi con successo.

### Struttura

Il protocollo ICMP utilizza un header composto principalmente dai seguenti campi, comuni a tutti i pacchetti ICMP:

- **Type**: specifica il tipo di messaggio (es. errore o richiesta).

- **Code**: indica ulteriori dettagli sul tipo di messaggio.

- **Checksum**: verifica l'integrità del pacchetto.

```
0                   1                   2                   3    
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|     Type      |     Code      |          Checksum             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                             unused                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|      Internet Header + 64 bits of Original Data Datagram      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

ICMP funziona utilizzando un **header IP standard** con il campo protocollo impostato a **1** (indica che è un pacchetto ICMP):

- Gli **indirizzi IP sorgente e destinazione** identificano la comunicazione.

- Il **campo TTL** (Time To Live) viene utilizzato per evitare che il pacchetto rimanga in rete troppo a lungo.

### Type Field

Il **campo Type** di ICMP determina la struttura e la logica del pacchetto. A seconda del tipo, un pacchetto ICMP può fornire informazioni sugli errori di rete o eseguire funzioni di diagnostica. Di seguito alcuni tipi di messaggi ICMP principali:

| Type   | Messaggio                   | Descrizione                                              |
| ------ | --------------------------- | -------------------------------------------------------- |
| *0*	 | **Echo Reply**              | Risposta a una richiesta Echo                            |
| *3*	 | **Destination Unreachable** | Destinazione non raggiungibile                           |
| *4*	 | **Source Quench**           | Riduci la velocità di invio pacchetti (controllo flusso) |
| *5*    | **Redirect**                | Modifica percorso per migliorare la comunicazione        |
| *8*	 | **Echo**                    | Richiesta Echo per verificare raggiungibilità            |
| *11*   | **Time Exceeded**           | TTL scaduto, pacchetto eliminato                         |
| *12*   | **Parameter Problem**       | Errore nei parametri IP del pacchetto                    |
| *13*   | **Timestamp**               | Richiesta timestamp per sincronizzazione temporale       |
| *14*   | **Timestamp Reply**         | Risposta con timestamp                                   |
| *15*   | **Information Request**     | Richiesta informazioni sulla rete                        |
| *16*   | **Information Reply**       | Risposta alla richiesta di informazioni                  |


## `1. Echo and Echo Request`

> Il messaggio **Echo Request** (tipo `8`) e la relativa risposta **Echo Reply** (tipo `0`) sono messaggi ICMP utilizzati per testare la connettività di rete. Quando un host riceve un messaggio Echo Request, deve rispondere con un Echo Reply, restituendo esattamente i dati ricevuti. Questo permette di verificare se la comunicazione tra i due host è possibile e se il percorso è funzionante.

```
0                   1                   2                   3    
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Type = 0,8   |     Code      |          Checksum             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           Identifier          |        Sequence Number        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|      Internet Header + 64 bits of Original Data Datagram      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

> I pacchetti di tipo Echo contengono anche i campi **Identifier** e **Sequence Number**, che tracciano le richieste e risposte tra host, permettendo di distinguere tra diversi messaggi Echo nel caso di invii multipli. Questa funzionalità è sfruttata da comandi diagnostici come `ping`, utili per verificare la raggiungibilità di un host nella rete.

### Comanmdo `tcpdump` per il filtraggio ICMP

```bash
$ sudo tcpdump -qni <interface> icmp
```

Questo comando è utile per monitorare solo il traffico ICMP, riducendo le informazioni in output a quelle strettamente necessarie per l'analisi di eventuali risposte Echo o altre tipologie di pacchetti ICMP tra host.

## `2. ICMP Destination Unreachable`

> Il **messaggio ICMP** "Destination Unreachable" viene utilizzato per segnalare che un pacchetto non può raggiungere la destinazione richiesta. Il pacchetto ICMP di errore viene inviato all'indirizzo IP sorgente originale, con il router (o host) che segnala l’impossibilità di instradare il pacchetto.

```
0                   1                   2                   3    
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   Type = 3    | Code = 0,1,3  |          Checksum             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                             unused                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|      Internet Header + 64 bits of Original Data Datagram      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**Dettagli del campo** `Code`:

- *Code 0*: **Network unreachable** – Il pacchetto non può raggiungere la rete destinazione (es. next-hop sconosciuto).
- *Code 1*: **Host unreachable** – L'host di destinazione è irraggiungibile, ad esempio, per problemi di comunicazione locale.
- *Code 3*: **Port unreachable** – La porta richiesta non è utilizzabile, segnalato tipicamente da un host quando non esiste alcun servizio in ascolto su quella porta.

Questi messaggi vengono spesso generati da router per indicare errori di instradamento o raggiungibilità, come visto in laboratorio, dove un router invia "Destination Unreachable" per una rete sconosciuta.

## `3. Time Exceeded Message`

> Il messaggio "Time Exceeded" (Type 11) viene inviato da un router quando scarta un pacchetto perché il campo TTL (Time to Live) è stato decrementato a 0. Ogni volta che un pacchetto IP passa attraverso un router, il TTL viene ridotto di 1 per evitare che circoli indefinitamente in caso di loop di rete.

```
0                   1                   2                   3    
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   Type = 11   |   Code = 0    |          Checksum             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                             unused                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|      Internet Header + 64 bits of Original Data Datagram      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

- **Code 0**: indica che il pacchetto è stato scartato a causa del TTL esaurito.
- **Payload del messaggio**: include i primi byte del pacchetto IP scartato, consentendo al mittente di identificare il pacchetto originale.

Questo messaggio è spesso utilizzato in strumenti di diagnostica come `traceroute`, dove si inviano pacchetti con TTL crescente per identificare i router attraversati fino alla destinazione.

### Uso di ICMP Time Exceeded con Traceroute

Il comando `traceroute` traccia il percorso di rete tra l’host locale e una destinazione specifica, mostrando tutti i router attraversati. Normalmente `traceroute` invia pacchetti UDP, ma utilizzando l’opzione `-I` (`traceroute -I 8.8.8.8`) invia pacchetti ICMP, eludendo firewall che potrebbero bloccare UDP per motivi di sicurezza, come nel caso di alcune reti universitarie.

**Funzionamento**:

- `traceroute` invia pacchetti con TTL incrementale (TTL=1, TTL=2, ...), forzando ciascun router lungo il percorso a rispondere con un messaggio ICMP Time Exceeded (Type 11) quando il TTL scade, rivelando così l’IP di ogni router attraversato.
- Per ogni TTL, vengono inviati più pacchetti, aumentando l'affidabilità dei risultati, con il router che risponde tre volte.
- Il comando permette di vedere la topologia del percorso fino alla destinazione, utile per l'amministrazione di rete e per individuare guasti o anomalie.

**Sicurezza e Firewalling**:

- In alcuni casi, i firewall bloccano determinati protocolli o tipi di pacchetto, richiedendo di scegliere protocolli specifici per aggirare tali restrizioni (es. ICMP anziché UDP).
- `traceroute` utilizza porte casuali (livello quattro) sui pacchetti per evitare di interferire con servizi esistenti.

## `4. ICMP Host Redirect`

> Il messaggio ICMP Host Redirect (Type 5, Code 1) viene inviato da un router a un host su una rete locale per consigliare un percorso di routing migliore. Questo avviene quando un host invia pacchetti al proprio gateway predefinito su una LAN, e il router rileva un percorso migliore verso la destinazione attraverso un altro router nella stessa subnet. Il router di default può quindi reindirizzare i pacchetti automaticamente oppure segnalare all'host un percorso alternativo inviando un messaggio **ICMP Host Redirect**. Questo messaggio suggerisce all'host di inviare i futuri pacchetti direttamente al router corretto per migliorare l’efficienza di rete.

```
0                   1                   2                   3    
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   Type = 5    |   Code = 1    |          Checksum             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                             unused                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|      Internet Header + 64 bits of Original Data Datagram      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**Sicurezza**:

I messaggi di Host Redirect possono essere sfruttati per reindirizzare il traffico verso un router malevolo. Per evitare rischi, alcuni host possono scegliere di ignorare questi messaggi.

**Caching**:

Gli host normalmente memorizzano le informazioni di routing derivanti dai pacchetti ICMP Host Redirect in una cache dedicata, utilizzata per velocizzare le comunicazioni future verso la stessa destinazione.

### Configurazione dei Parametri per l’Accettazione degli ICMP Redirect

In sistemi Debian (come quelli utilizzati in Marionnet), le impostazioni di default non accettano ICMP Redirect per motivi di sicurezza, anche se alcuni tipi di secure_redirect possono essere abilitati, limitando parzialmente la possibilità di attacchi di rete.

Disabilitare i Secure Redirects: Per evitare l’accettazione degli ICMP Redirect, si può modificare il file di configurazione del kernel:

- Aprire il file con `$ vim /etc/sysctl.conf`.
- Disabilitare temporaneamente i secure_redirect usando:

    ```bash
    $ sysctl net.ipv4.conf.all.secure_redirects=0
    ```

Questa operazione disabilita la gestione dei redirect "sicuri", rendendo il sistema meno vulnerabile a eventuali attacchi di reindirizzamento malevolo. I redirect "non sicuri" sono già disabilitati di default; quindi disabilitando anche quelli "sicuri" li avremo disabilitati tutti.

## `5. ICMP Packet Too Big`

> Il messaggio **ICMP Packet Too Big** (Type 3, Code 4) appartiene alla categoria "Destination Unreachable" e viene inviato da un router quando un pacchetto IP supera la **MTU** (Maximum Transmission Unit) del link di inoltro. Questo messaggio è specificamente usato per segnalare all'host che il pacchetto è troppo grande per essere inoltrato senza frammentazione, ed è particolarmente utile se il pacchetto ha impostato il flag **Do Not Fragment** (DF) nel proprio header IP.

```
0                   1                   2                   3    
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   Type = 3    |   Code = 4    |          Checksum             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           unused = 0          |         Next-Hop MTU          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|      Internet Header + 64 bits of Original Data Datagram      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

- Quando un pacchetto troppo grande non può essere inoltrato, il router lo scarta e invia un messaggio **ICMP Packet Too Big** all'host mittente, includendo la dimensione MTU massima supportata.

- Questa informazione permette all'host di adattare la dimensione dei pacchetti successivi, consentendo di individuare il **Path MTU** (PMTU) ottimale per garantire un'invio senza frammentazione lungo l'intero percorso di rete.

**Comandi utili**:

```bash
$ ping -M do -s 1000 <ipaddress>
```

Invia un pacchetto con il flag DF e un payload di 1000 byte. Se il pacchetto è troppo grande, riceveremo un messaggio ICMP Packet Too Big.

```bash
$ ip route get <ipaddress>
```

Visualizza le informazioni di routing, inclusa l’MTU minima rilevata lungo il percorso.