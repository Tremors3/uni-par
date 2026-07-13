## Esempio

L'host A invia un pacchetto all'host B attraverso Internet. Il router di casa di A usa NAT per memorizzare l'indirizzo di destinazione (host B) e tradurre l'indirizzo IP privato di A in un IP pubblico. Quando l'host B risponde, il router di casa di A riceve il pacchetto di risposta, verifica che la comunicazione sia stata iniziata da A e lo inoltra al dispositivo corretto all'interno della rete locale.

Il meccanismo descritto si basa su una funzionalità chiamata **Stateful Firewalling** combinata con **NAT (Network Address Translation)**. Vediamo come funziona e perché permette di far passare solo risposte a connessioni già autorizzate:

## 1. Connessione in uscita

Quando un dispositivo (host A) all'interno di una rete locale invia una richiesta a un server su Internet (host B), il router di casa fa due cose:

- **NAT**: Traduzione dell'indirizzo IP privato di A in un indirizzo IP pubblico, perché solo gli IP pubblici possono essere usati su Internet.

- **Tabella di stato**: Il router memorizza questa connessione nella sua tabella di stato, includendo informazioni come:
    - L'indirizzo IP sorgente (A) e destinazione (B)
    - I numeri di porta di sorgente e destinazione (livello 4)
    - Il protocollo usato (TCP o UDP)

## 2. Connessione in ingresso (risposta)

Quando l'host B invia la sua risposta, il pacchetto arriva al router di casa di A. Qui il router controlla la tabella di stato per verificare se la connessione corrisponde a una richiesta originata da A.

- Se trova una corrispondenza (indirizzo IP e numeri di porta), il router capisce che il pacchetto in arrivo è una risposta a una connessione legittima e quindi lo **inoltra** all'host A.

- Se non trova alcuna connessione corrispondente, il pacchetto è considerato **non autorizzato** e viene **bloccato**. Questo impedisce che traffico non richiesto o potenzialmente dannoso entri nella rete.

## Perché sono autorizzate solo le risposte?

Il concetto chiave è che il router consente il traffico in ingresso solo se è legato a una connessione che è stata **inizialmente avviata da un dispositivo interno**. Il firewall mantiene traccia di queste connessioni nella sua tabella di stato, il che significa che solo le risposte a queste connessioni sono considerate sicure e consentite. **Tutto il traffico non corrispondente a una connessione esistente viene bloccato per prevenire accessi indesiderati**.