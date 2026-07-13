# Creazione di una topologia con bridge

In questa esercitazione configuriamo una rete in cui il bridge sostituisce lo switch o hub come centro stella. Verranno collegati tre host (`m1`, `m2`, `m3`) al bridge (`m4`), configurando indirizzi IP statici e testando la connessione tra di loro.

### **1. Creazione delle macchine virtuali**

1. **Aprire Marionnet** e creare quattro macchine:
    `m4`: sarà il nostro **bridge** con **3 interfacce** di rete.
    `m1`, `m2`, `m3`: macchine host senza modifiche alle interfacce.

2. **Collegare le macchine** utilizzando cavi incrociati, con `m4` come centro stella.

3. **Avviare tutte le macchine**.

### **2. Configurazione degli host (m1, m2, m3)**

1. Impostare gli indirizzi IP statici agli host in modo **temporaneo**:

    ```bash
    (m1) $ ifconfig eth0 192.168.1.1/24
    (m2) $ ifconfig eth0 192.168.1.2/24
    (m3) $ ifconfig eth0 192.168.1.3/24
    ```

### **3. Configurazione del bridge (m4)**

- **Modalità temporanea**

    1. **Creare il bridge virtuale**:

        ```bash
        (m4) $ brctl addbr br0
        (m4) $ ifconfig br0 192.168.1.4/24  # Configurazione con IP
        (m4) $ ifconfig br0 up              # Attivare l'interfaccia
        ```

    2. **Aggiungere le interfacce al bridge**:

        ```bash
        (m4) $ brctl addif br0 eth0 eth1 eth2
        ```

    3. **Attivare le interfacce** senza assegnare un indirizzo IP:

        ```bash
        # Opzionale
        (m4) $ ifconfig eth0 0.0.0.0
        (m4) $ ifconfig eth1 0.0.0.0
        (m4) $ ifconfig eth2 0.0.0.0

        # Attivazione
        (m4) $ ifconfig eth0 up
        (m4) $ ifconfig eth1 up
        (m4) $ ifconfig eth2 up
        ```

- **Modalità permanente**

    1. **Modificare il file di configurazione delle interfacce**:

        ```bash
        (m4) $ vim /etc/network/interfaces
        ```

    2. **Inserire la configurazione per il bridge e le interfacce**:

        ```
        auto br0 eth0 eth1 eth2

        iface br0 inet static
            bridge_ports eth0 eth1 eth2
            address 192.168.1.4/24

        iface eth0 inet static
            address 0.0.0.0

        iface eth1 inet static
            address 0.0.0.0

        iface eth2 inet static
            address 0.0.0.0
        ```

**Nota**: Se si vuole creare il bridge senza assegnargli un indirizzo IP, sostituire `address 192.168.1.4` con `address 0.0.0.0`.

### **4. Riavviare le interfacce di rete**

Per applicare la configurazione **permanente**:

1. Dimenticare l'IP assegnato in precedenza:

    ```bash
    (m4) $ ifconfig br0 0
    ```

2. Disattivare il bridge:

    ```bash
    (m4) $ ifconfig br0 down
    (m4) $ ifdown br0
    ```

3. Riattivare il bridge con la nuova configurazione:

    ```bash
    (m4) $ ifup br0
    ```

4. Verificare la configurazione:

    ```bash
    (m4) $ ifconfig br0
    ```

### **5. Test della configurazione di rete**

#### Ping tra host

Verificare la connessione con il comando ping:

```bash
(m1) $ ping 192.168.1.2
```

Se riceviamo risposta, la rete è configurata correttamente.

#### ARP request

Testare il passaggio dei pacchetti con un’ARP request:

```bash
(m2) $ arping -i eth0 -U 192.168.1.1
```

#### Monitoraggio dei pacchetti sul bridge

Per osservare i pacchetti che attraversano il bridge:

```bash
(m4) $ tcpdump -eni br0
```

### Osservazioni finali

- Il **bridge** consente alle interfacce connesse di comportarsi come un’unica rete. Assicurarsi che tutte le interfacce incluse siano attive.

- Le interfacce incluse in un bridge non possono essere configurate singolarmente; è l’interfaccia del bridge (br0) a dover essere configurata.

**Nota**: Per creare un bridge senza interfacce attive:

```bash
iface br0 inet static
    bridge_ports none
    address 0.0.0.0
```