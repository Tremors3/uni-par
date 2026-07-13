## Esempio

L'host A invia un pacchetto all'host B attraverso Internet. Il router di casa di A usa NAT per memorizzare l'indirizzo di destinazione (host B) e tradurre l'indirizzo IP privato di A in un IP pubblico. Quando l'host B risponde, il router di casa di A riceve il pacchetto di risposta, verifica che la comunicazione sia stata iniziata da A e lo inoltra al dispositivo corretto all'interno della rete locale. Questo meccanismo permette di far passare solo le risposte a connessioni già autorizzate dall'interno della rete.

## Livello 4 (Trasporto) e Router di Casa

I router casalinghi tipicamente operano a livello 4 del modello OSI (Trasporto). Questo significa che sono in grado di leggere e filtrare i pacchetti in base a informazioni contenute nel livello 4, come ad esempio:

- **Indirizzi IP sorgente e destinazione** (livello 3, rete)
- **Numero di porta**: La porta associata a un protocollo di trasporto (ad esempio TCP o UDP) si trova a livello 4. Le porte sono usate per identificare servizi o applicazioni specifiche. Il firewall del router può consentire o bloccare il traffico su porte specifiche.

#### NAT (Network Address Translation) e PAT (Port Address Translation)

Come hai descritto, un router di casa mantiene traccia delle connessioni in uscita attraverso una tecnica chiamata **NAT (Network Address Translation)**. Quando l'host A (all'interno della rete locale) inizia una comunicazione con l'host B (su Internet), il router memorizza questa connessione.

- Il **NAT** cambia l'indirizzo IP sorgente di A con l'indirizzo pubblico del router. Quando l'host B risponde, il router usa una "tabella di traduzione" per riconoscere che la risposta è destinata a A e la inoltra alla macchina corretta.

- **PAT** (a volte chiamato anche NAT overload) non solo traduce gli indirizzi IP, ma mappa anche le porte di trasporto (TCP/UDP), quindi consente a più dispositivi di utilizzare lo stesso indirizzo IP pubblico ma con porte differenti.

Il tuo esempio descrive bene come il router "lascia passare" le risposte da B solo perché una connessione è stata inizialmente stabilita da A. Questo comportamento è essenziale per garantire che il traffico in ingresso (da Internet verso la rete locale) sia consentito solo se autorizzato da una connessione in uscita.

## Livello 4 e Firewalling

Il firewall nel router può essere configurato per filtrare il traffico in base a porte TCP o UDP. Ad esempio, potresti decidere di bloccare tutte le connessioni in ingresso sulla porta 80 (HTTP) per impedire l'accesso non autorizzato a un server web sulla tua rete.

## Livello 7 (Applicativo)

Alcuni router più avanzati (di solito di fascia alta o commerciali) possono operare anche a livello 7 (Applicativo). Questo permette di analizzare e filtrare il traffico in base al tipo di applicazione che lo genera, non solo in base a IP o porta. Ad esempio:

- **Deep Packet Inspection (DPI)**: Alcuni router possono "ispezionare" il contenuto dei pacchetti per identificare il tipo di applicazione (ad esempio, distinguere tra traffico web, streaming video, VoIP, ecc.) e applicare regole di firewalling più sofisticate.

- Puoi bloccare o limitare il traffico proveniente da un'applicazione specifica, come un'app di streaming video o un servizio di gaming online, anche se usa la stessa porta di un'altra applicazione autorizzata.

## In sintesi

I router di casa utilizzano il livello 4 per gestire e filtrare il traffico, consentendo la comunicazione solo se iniziata da un nodo interno alla rete.
Alcuni router più avanzati supportano anche funzionalità di livello 7, che permettono di identificare e controllare il traffico in base al tipo di applicazione.