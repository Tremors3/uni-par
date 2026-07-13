# Distribuzione delle Chiavi Pubbliche e Infrastruttura a Chiave Pubblica (PKI)

### 1. Introduzione

La distribuzione delle chiavi è fondamentale nei sistemi crittografici:

- Nei sistemi **simmetrici**, entrambe le parti devono conoscere la stessa chiave segreta.

- Nei sistemi **asimmetrici**, è necessario distribuire correttamente le chiavi pubbliche.

### 2. Entità di Fiducia (Trusted Third Party)

Per garantire che una chiave pubblica appartenga effettivamente a un’entità specifica, si utilizza una **Autorità di Certificazione** (**CA**). La CA:

- Verifica l'identità dell'entità.

- Firma digitalmente un certificato che lega la chiave pubblica all’entità.

#### Esempio di Interazione

1. Bob invia ad Alice la sua chiave pubblica e un certificato firmato dalla CA.

2. Alice verifica la firma del certificato usando la chiave pubblica della CA.

### 3. Certificato x509

Uno standard per associare metadati a materiale crittografico. Ogni certificato contiene:

- **Nome distintivo** (**DN**): Identifica l'entità (es. nome, organizzazione, paese).

- **Chiave pubblica**: Associata all'entità.

- **Informazioni aggiuntive**:

    - Versione del formato (attualmente v3).

    - Emittente (la CA).

    - Numero di serie unico.

    - Periodo di validità (inizio e fine).

    - Tipo di certificato (server, client, email).

    - Protocolli crittografici supportati (hash, firma).

### 4. Catena di Certificati

- I certificati possono essere emessi da **CA intermedie**, firmate a loro volta da una **CA radice**.

- I certificati delle CA radice sono preinstallati nei sistemi operativi e browser.

- Per verificare un certificato:

    - Si segue la catena fino a trovare un certificato di una CA radice.

    - Si controlla la firma e la validità di ciascun certificato nella catena.

#### Esempio Pratico

1. Un server ha un certificato firmato da una CA intermedia.

2. La CA intermedia è certificata da una CA radice.

3. Il client verifica la catena fino alla CA radice.

### 5. Validazione di un Certificato x509

Per validare un certificato si controllano:

- La firma dell'emittente.

- I metadati (es. nome dell'entità, periodo di validità, tipo di certificato).

- La presenza del certificato in una lista di revoca (CRL).

### 6. Certificati Self-Signed

- Utilizzati in contesti privati dove non si richiede una CA esterna.

- Devono essere accettati manualmente dagli utenti o aggiunti ai sistemi client.

#### Esempio di Creazione con OpenSSL

```bash
openssl req -newkey rsa:2048 -nodes \
            -x509 -days 365 \
            -keyout private.key -out certificate.crt
```

### 7. Utilizzo Pratico

- Per visualizzare un certificato di un sito web:

    - **Browser**: Dettagli HTTPS.

    - **OpenSSL**: openssl s_client -host <host> -port 443.

- Per leggere i dettagli di un certificato:

```bash
openssl x509 -noout -text -in <certificate>
```

### 8. Vantaggi della PKI

- **Scalabilità**: Grazie alla gerarchia di CA radici e intermedie.

- **Sicurezza**: Garantisce l’autenticità delle chiavi pubbliche.

- **Efficienza**: Riduce il carico sulle CA radici tramite delega.

### 9. Problemi e Limitazioni

- **Punti di fallimento**: Se una CA viene compromessa, tutti i certificati emessi da essa diventano inaffidabili.

- **Conflitti politici ed economici**: La fiducia nelle CA è influenzata da normative e interessi geopolitici.

- **Configurazioni complesse**: La gestione di una gerarchia di CA richiede una configurazione accurata.

Questo riassunto fornisce una panoramica completa sulla distribuzione delle chiavi pubbliche e sull'infrastruttura a chiave pubblica.