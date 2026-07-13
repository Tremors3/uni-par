L'instradamento di un pacchetto attraverso la rete coinvolge principalmente i livelli 2 e 3 del modello OSI, dove vengono utilizzati rispettivamente gli **indirizzi MAC** e gli **indirizzi IP**.

## 1. Creazione del pacchetto (Livello 3 - IP)

Quando un dispositivo vuole inviare dati su Internet o su una rete, crea un pacchetto a livello 3, inserendo:

- **Indirizzo IP di origine**: l'indirizzo IP del mittente.
- **Indirizzo IP di destinazione**: l'indirizzo IP del dispositivo a cui i dati devono arrivare (può essere un server o un altro dispositivo).

## 2. Conversione del pacchetto in frame (Livello 2 - MAC)

Prima che il pacchetto IP possa essere inviato attraverso una rete fisica, viene incapsulato in un **frame** di livello 2, che utilizza gli **indirizzi MAC**:

- L'indirizzo MAC del mittente (la scheda di rete del dispositivo che invia).
- L'indirizzo MAC del destinatario (che inizialmente sarà il router o il dispositivo successivo a cui inviare il pacchetto).

## 3. Trasmissione sulla rete locale

Il pacchetto viene inviato sulla rete locale (LAN). Se il destinatario si trova sulla stessa rete (cioè appartiene alla stessa subnet), viene utilizzato l'indirizzo MAC del destinatario finale. Altrimenti, il pacchetto viene inviato al **router** della rete, che funge da gateway.

- Il dispositivo mittente utilizza il protocollo **ARP** (Address Resolution Protocol) per trovare l'indirizzo MAC del gateway se non lo conosce.

## 4. Instradamento (Router - Livello 3)

Se il pacchetto deve viaggiare oltre la rete locale, il router esamina l'**indirizzo IP di destinazione** nel pacchetto a livello 3. Il router utilizza la sua **tabella di instradamento** per determinare il percorso migliore verso la rete di destinazione.

- Il router modifica l'indirizzo MAC del frame, sostituendolo con l'indirizzo MAC del prossimo dispositivo nella catena (può essere un altro router o il dispositivo di destinazione, se si trova sulla rete locale).

## 5. Passaggio tra più router

Se il pacchetto deve attraversare diverse reti, ogni router lungo il percorso ripete lo stesso processo:

- Esamina l'indirizzo IP di destinazione.
- Aggiorna l'indirizzo MAC di destinazione con quello del prossimo hop (il prossimo router o la destinazione finale).

Durante tutto il percorso, l'**indirizzo IP di origine e destinazione rimane invariato**, mentre gli **indirizzi MAC cambiano** a ogni passaggio tra router.

## 6. Arrivo alla destinazione finale

Quando il pacchetto raggiunge l'ultimo router, quest'ultimo invia il pacchetto alla rete locale dove si trova l'host di destinazione. A questo punto, l'indirizzo MAC del dispositivo finale viene utilizzato per recapitare il pacchetto.
Sintesi:

- **Indirizzi IP (Livello 3)**: Sono usati per identificare i dispositivi finali lungo il percorso attraverso diverse reti.
- **Indirizzi MAC (Livello 2)**: Sono utilizzati per il trasferimento di pacchetti all'interno di una singola rete fisica e cambiano a ogni hop/router.

## Considerazioni Finali:

- **Livello 3 (IP)**: Determina l'indirizzo dell'host destinatario e il percorso da seguire.

- **Livello 2 (MAC)**: Viene utilizzato per instradare i pacchetti tra nodi adiacenti nella rete locale (LAN) o sulla stessa sottorete. L'indirizzo MAC cambia ad ogni salto, ma l'indirizzo IP rimane invariato lungo tutto il percorso.