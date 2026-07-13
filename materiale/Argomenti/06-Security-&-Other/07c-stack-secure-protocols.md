# Stack di Protocolli Sicuri

### 1. Introduzione

La sicurezza delle comunicazioni riguarda tutti gli scenari in cui si trasferiscono dati in movimento. Le comunicazioni possono variare in base a:

- Modalità half-duplex o full-duplex.

- Comunicazioni orientate a flussi o messaggi.

- Singolo destinatario o gruppi.

- Sincronizzazione o asincronizzazione.

- Requisiti specifici dell'applicazione (es. registrazione lato server per videoconferenze).

### 2. Canali Sicuri

Un canale sicuro protegge la comunicazione tra due partecipanti a un certo livello dello stack TCP/IP.

- **Hop-by-hop**: Protezione tra ogni nodo intermedio.

- **End-to-end**: Protezione dal mittente al destinatario.

### 3. Sicurezza a Livello Ethernet

### MACSec (IEEE 802.1AE):

- Estende il frame Ethernet per proteggere le comunicazioni sulla stessa LAN.

- Difende da attacchi come spoofing o controllo accessi.

### 4. Sicurezza a Livello Rete

### IPSec aggiunge sicurezza al livello IP, con due modalità principali:

- **Transport Mode**: Cripta solo il payload dei pacchetti IP.

- **Tunnel Mode**: Cripta l'intero datagramma IP, utilizzato per VPN.

### 5. Sicurezza a Livello Trasporto

Il **Transport Layer Security (TLS)** è un protocollo critico per la sicurezza delle comunicazioni su Internet. È usato per crittografare i dati trasmessi tra client e server, garantendo riservatezza, integrità e autenticità.

Ecco un approfondimento su TLS e il processo di **TLS Handshake**.

#### Cos'è il TLS?

Il TLS è l'evoluzione del protocollo SSL (Secure Sockets Layer). Le versioni moderne di TLS, come **TLS 1.3**, sono più sicure ed efficienti rispetto a SSL e alle vecchie versioni di TLS.

#### Obiettivi principali del TLS:

1. **Crittografia**: Protegge i dati da intercettazioni.

2. **Integrità dei dati**: Garantisce che i dati non siano stati alterati durante il transito.

3. **Autenticazione**: Assicura che il server (e opzionalmente il client) sia chi afferma di essere.

#### Uso di TLS:

    Navigazione web sicura (HTTPS).
    Email sicura (protocollo SMTP con STARTTLS).
    VPN, VoIP, e molti altri contesti.

#### TLS Handshake

Il TLS Handshake è il processo iniziale che stabilisce una connessione sicura tra client e server. Durante il handshake, si definiscono i parametri di sicurezza e si scambiano le chiavi per crittografare la comunicazione.

#### Fasi principali del TLS Handshake:

1. **Client Hello**:
    - Il client invia un messaggio al server con:
        - Versioni di TLS supportate.
        - Algoritmi crittografici supportati (cipher suite).
        - Un numero casuale (random client nonce).

2. **Server Hello**:
    - Il server risponde con:
        - La versione TLS scelta.
        - La cipher suite selezionata.
        - Un numero casuale (random server nonce).
        - (Opzionale) Il certificato del server (contenente la chiave pubblica).

3. **Scambio della chiave**:
    - In base al protocollo e alla cipher suite scelta:
        - **RSA (vecchio approccio)**: Il client usa la chiave pubblica del server per inviare un pre-master secret.
        - **Diffie-Hellman o Elliptic-Curve Diffie-Hellman (ECDHE)**: Il client e il server negoziano segretamente una chiave condivisa.

4. **Verifica del certificato**:
    - Il client verifica l'autenticità del certificato del server confrontandolo con autorità di certificazione (CA) fidate.

5. **Generazione della chiave di sessione**:
    - Usando il pre-master secret e i numeri casuali scambiati, client e server generano una chiave simmetrica condivisa per crittografare la sessione.

6. **Messaggi di completamento**:
    - Client e server si inviano messaggi di "Finished" per confermare che il handshake è riuscito e che la connessione è sicura.

#### Differenze tra TLS 1.2 e TLS 1.3

- TLS 1.3 ha rimosso molti algoritmi considerati obsoleti (ad esempio RSA per lo scambio di chiavi).

- Il handshake è più veloce, riducendo il numero di round trip.

- Miglioramenti significativi nella sicurezza grazie alla rimozione di funzionalità deboli.

### 6. Protocolli Applicativi Sicuri

Alcuni protocolli sono stati riprogettati per integrare la sicurezza:

- **SSH (Secure SHell)**: Gestione remota sicura, sostituisce Telnet.

- **sFTP**: Trasferimento file sicuro basato su SSH.

- **SRTP (Secure Real-Time Protocol)**: Comunicazioni in tempo reale sicure.

- **WireGuard**: VPN moderna e sicura.

### 7. HTTPs e Hosting Virtuale

### Cos'è il Virtual Hosting

Il virtual hosting consente di ospitare più siti web su un unico server fisico o indirizzo IP. Questo è comune in architetture distribuite, dove un server web gestisce richieste per domini diversi.

- **Virtual Hosting Basato su Nome**: Durante l'handshake TLS, il client include un'estensione chiamata **SNI** (**Server Name Indication**) per indicare il dominio richiesto. Il server utilizza questa informazione per scegliere il certificato corretto.
  
  - **Esempio**: Un server con i domini `www.unimore.it`, `pincopallino.com` e `asd.net` utilizza certificati diversi per ciascun dominio.

- **Virtual Hosting Basato su Indirizzo IP**: Ogni dominio ha un proprio indirizzo IP dedicato. Questa soluzione è meno comune per via della scarsità di indirizzi IPv4.

### Problemi e Soluzioni

- **Trasferimento di Informazioni in Chiaro**: Durante l'handshake TLS, il nome del server è trasmesso in chiaro tramite SNI.

- **Configurazioni Corrette**:

    - Assicurarsi che ogni dominio abbia il proprio certificato valido.

    - Proteggere contro downgrade attack usando HSTS (HTTP Strict Transport Security) per imporre connessioni sicure.

### Implementazione Pratica

Per configurare virtual hosting, è necessario:

- Creare certificati separati per ciascun dominio.

- Configurare il server web (es. Apache, Nginx) per gestire i diversi certificati e rispondere alle richieste SNI correttamente.

### 8. Conclusioni

I protocolli sicuri migliorano la protezione delle comunicazioni in ogni livello dello stack TCP/IP. Tuttavia, è fondamentale configurare correttamente i protocolli per evitare vulnerabilità.