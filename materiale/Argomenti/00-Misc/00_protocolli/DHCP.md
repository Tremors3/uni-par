DHCP: Dynamic Host Configuration Protocol

Il DHCP è un protocollo che permette agli host di ottenere automaticamente un indirizzo IP e altre informazioni di rete quando si collegano a una LAN. Il processo coinvolge uno scambio di pacchetti tra l'host e un server DHCP, ed è organizzato in quattro fasi principali:

    DHCP Discover:
        Quando un host si collega a una rete senza conoscere le specifiche (indirizzo IP, subnet, ecc.), invia un messaggio broadcast (DHCP Discover) utilizzando l'indirizzo broadcast limitato (255.255.255.255).
        Questo messaggio contiene il MAC address dell'host e serve per trovare un server DHCP nella rete.

    DHCP Offer:
        Uno o più server DHCP rispondono con un messaggio DHCP Offer, offrendo un indirizzo IP e altre informazioni di configurazione come subnet mask, gateway predefinito, e DNS.

    DHCP Request:
        L'host sceglie uno dei server DHCP che ha risposto e invia un messaggio DHCP Request, confermando la richiesta dell'indirizzo IP e delle informazioni offerte.

    DHCP Acknowledge:
        Il server DHCP conferma l'assegnazione con un messaggio DHCP Ack, che include:
            Indirizzo IP (obbligatorio)
            Subnet mask (obbligatorio)
            Gateway predefinito
            Tempo di lease (validità dell'IP)
            DNS server
            Altre informazioni opzionali come time server o rotte statiche.

Altri aspetti del DHCP:

    Lease Time:
        L'indirizzo IP viene assegnato per un periodo di tempo limitato, chiamato "lease time". L'host deve rinnovare il lease prima della scadenza.
    Riservazione di IP:
        Un server DHCP può riservare un IP specifico per un determinato host, identificato dal MAC address. Questo assicura che lo stesso host riceva sempre lo stesso IP.
    Scelta del subnet:
        Se la rete ha più subnet, il DHCP server può decidere in quale subnet assegnare l'IP all'host.

In sintesi, quando un host si collega a una rete LAN, non conoscendo ancora i dettagli della rete, utilizza il protocollo DHCP per ottenere automaticamente un indirizzo IP e configurare le tabelle di routing, senza bisogno di configurazione manuale.