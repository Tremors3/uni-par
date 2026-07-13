# Concetti Base di Crittografia

## 1. Introduzione alla Crittografia

La crittografia è la scienza che protegge le informazioni trasformandole in modo che siano leggibili solo da chi possiede la chiave appropriata. Gli obiettivi principali sono:

- **Confidenzialità**: Proteggere le informazioni da accessi non autorizzati.

- **Integrità**: Garantire che i dati non siano stati alterati.

- **Autenticazione**: Verificare l’identità delle parti coinvolte.

- **Non ripudio**: Impedire che una parte neghi di aver inviato un messaggio.

## 2. Tipologie di Crittografia

- **Simmetrica**:

    Utilizza una chiave comune per crittografare e decrittografare.

    - **Esempio**: AES (Advanced Encryption Standard), DES (Data Encryption Standard).

    - **Pro**: Velocità elevata.

    - **Contro**: Difficoltà nella gestione sicura delle chiavi.

- **Asimmetrica**:

    Usa una coppia di chiavi: `pubblica` e `privata`.

    - **Esempio**: RSA (Rivest-Shamir-Adleman), ECC (Elliptic Curve Cryptography).

    - **Pro**: Sicurezza nella distribuzione delle chiavi.

    - **Contro**: Maggiore lentezza rispetto alla crittografia simmetrica.

## 3. Funzioni Hash

Una funzione hash genera una rappresentazione unica (digest) di un dato.

- **Proprietà**:

    - Output fisso indipendentemente dalla lunghezza dell’input.

    - Resistenza alla collisione: difficile trovare due input diversi con lo stesso output.

- **Esempi**:

    - MD5: Obsoleto e vulnerabile.

    - SHA-256: Sicuro e ampiamente usato.

    - SHA-3: Standard recente con maggiore sicurezza.

**Uso pratico**:

- Verifica di integrità dei file scaricati da un sito web.

- Firma digitale, in cui il digest è crittografato per autenticare un documento.

## 4. Protocolli di Comunicazione Sicura

I protocolli moderni come TLS/SSL garantiscono confidenzialità, integrità e autenticazione nelle comunicazioni. Si basano su crittografia simmetrica e asimmetrica combinata per una maggiore efficienza.

## 5. Integrità e Autenticazione con MAC (Message Authentication Code)

Un MAC garantisce l’integrità e l’autenticità dei dati, utilizzando una chiave segreta condivisa.

- **Funzionamento**:

    - Il mittente genera un MAC usando un messaggio e una chiave segreta.

    - Il destinatario verifica il MAC per confermare che il messaggio proviene dal mittente legittimo.

## Esempio di attacco:

- **Replay attack**: Un attaccante ritrasmette un messaggio autenticato.

- **Difesa**: Uso di contatori unici o timestamp.

## 6. Crittografia Autenticata (AEAD - Authenticated Encryption with Associated Data)

Combina confidenzialità, integrità e autenticazione in un unico schema.

- **Esempi**: AES-GCM, ChaCha20-Poly1305.

- **Uso**: Protocolli TLS, SSH e WPA2.

## 7. Crittografia Asimmetrica e Scambio delle Chiavi

Utilizzata per scambiare chiavi simmetriche in modo sicuro (es. RSA con KEM - Key Encapsulation Mechanism).

- **Problemi**:

    - **Man-in-the-Middle**: Un attaccante intercetta e modifica le chiavi scambiate.

    - **Soluzione**: Uso di firme digitali per autenticare lo scambio.

## 8. Firme Digitali

Garantiscono integrità e non ripudio.

- **Esempio**:

    - Alice firma un documento con la sua chiave privata.

    - Bob verifica la firma con la chiave pubblica di Alice.

- **Proprietà**:

    - Solo Alice può generare la firma (non ripudio).

    - Chiunque con la chiave pubblica può verificare la firma (autenticazione pubblica).

## 9. Attacchi Comuni

- **Replay Attack**: Ritrasmissione di messaggi validi per ingannare il sistema.

- **Reflection Attack**: In comunicazioni bidirezionali, l’attaccante riflette i messaggi per ingannare il mittente.

- **Difese**:

    - Direzione dei messaggi.

    - Chiavi diverse per invio e ricezione.