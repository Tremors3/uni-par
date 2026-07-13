## `Indirizzi IP: Struttura e Funzione`
### `IMPORTANTE`

Un indirizzo IP è un identificatore univoco utilizzato per identificare un nodo in una rete che utilizza il protocollo IP (Internet Protocol). Gli indirizzi IP, nella loro forma più comune (IPv4), sono formati da 32 bit, che permettono circa 4,3 miliardi di indirizzi univoci.

### Rappresentazione in Notazione Decimale Puntata

L'indirizzo IP è suddiviso in quattro byte (8 bit ciascuno), rappresentati in notazione decimale puntata. Ogni byte viene convertito in decimale e separato da un punto, come nel seguente esempio:
- **Esempio**: 130.192.5.189

### Struttura degli Indirizzi IP

Gli indirizzi IP sono suddivisi in due parti principali:

- **NetId (o Prefisso di Rete)**: Identifica la rete a cui appartiene l'host.
- **HostId**: Identifica un host specifico all'interno di quella rete.

Questo permette di indicare sinteticamente blocchi o intervalli contigui di indirizzi IP. In altre parole, un prefisso di rete (NetId) può riferirsi a un insieme di indirizzi contigui che appartengono alla stessa rete.

### Indirizzamento IP Classico (Classi A, B, C, D, E)

| **Classe** | **Bit NetId** | **Bit HostId** | **Numero di Network ID** | **Numero di Host ID** | **Intervallo**                   | **Uso**                   |
|------------|---------------|----------------|--------------------------|-----------------------|----------------------------------|---------------------------|
| **A**      | 7             | 24             | 128 (2^7)                | Oltre 16 milioni      | da 0.0.0.0 a 127.255.255.255     | Grandi reti               |
| **B**      | 14            | 16             | 16.384 (2^14)            | 65.536                | da 128.0.0.0 a 191.255.255.255   | Reti di medie dimensioni  |
| **C**      | 21            | 8              | 2 milioni (2^21)         | 256                   | da 192.0.0.0 a 223.255.255.255   | Piccole reti              |
| **D**      | N/A           | N/A            | N/A                      | N/A                   | da 224.0.0.0 a 239.255.255.255   | Multicast                 |
| **E**      | N/A           | N/A            | N/A                      | N/A                   | da 240.0.0.0 a 255.255.255.255   | Sperimentale              |


### CIDR (Classless Inter-Domain Routing)

L'approccio a classi fisse è stato abbandonato in favore di **CIDR**, una tecnica che permette una gestione più *flessibile* dello spazio di indirizzamento IP. Con CIDR, il confine tra NetId e HostId non è più fisso, ma è indicato dal numero di bit utilizzati per il NetId.

- **Notazione CIDR**: `a.b.c.d/n` (dove "n" indica il numero di bit per il NetId).
    
    Esempio: 197.8.3.0/24 indica che i primi 24 bit rappresentano il NetId, e i restanti 8 bit rappresentano l'HostId.

Questo approccio consente di creare blocchi di indirizzi di dimensioni variabili, aumentando l'efficienza nella gestione degli indirizzi e migliorando il routing.

### Routing con CIDR

Le tabelle di routing in CIDR non si basano più esclusivamente sugli indirizzi di destinazione, ma contengono anche informazioni sulla lunghezza del prefisso (NetId) per effettuare una corrispondenza ottimale. Questo permette di applicare l'approccio del longest prefix match, che assicura che un pacchetto venga inviato al miglior percorso possibile basato sulla corrispondenza più lunga del prefisso di rete.

### Assegnazione degli Indirizzi IP

Gli indirizzi IP possono essere assegnati a un dispositivo in due modi:

- **Manuale**: L'amministratore di rete configura l'indirizzo IP nel dispositivo.
- **Dinamica (DHCP)**: Un server DHCP assegna automaticamente un indirizzo IP all'avvio del dispositivo.

### Indirizzi IP Speciali

| **Tipo di Indirizzo**          | **Descrizione**                                     | **Esempio**      |
|--------------------------------|-----------------------------------------------------|------------------|
| **Network Address**            | Indica una rete specifica.                          | 192.168.0.0      |
| **Directed Broadcast Address** | Consente il broadcast a tutti gli host di una rete. | 192.168.255.255  |
| **Limited Broadcast Address**  | Permette il broadcast locale sulla rete fisica.     | 255.255.255.255  |
| **Loopback Address**           | Usato per testare applicazioni locali (localhost).  | 127.0.0.1        |