## Vogliamo impostare le interfacce di rete della nostra macchina in modo permanente

**1. la configurazione delle interfacce deve essere memorizzata in /etc/network/interfaces:**

```bash
$ vim /etc/network/interfaces
```

E' possibile anche utilizzare file di configurazione indipendenti in /etc/network/interfaces.d (direttiva source nel file interfaces)

**2. Impostare il file con le configurazioni desiderate**

Direttiva iface nel file /etc/network/interfaces

- Modalità
    - **dhcp** = inizializzazione dell'interfaccia in modo automatico col protocollo dhcp
    - **loopback** = interfaccia locale (127.0.0.1)
    - **static** = seguono parametri per configurare l'interfaccia

- Configurazione statica di un'interfaccia
  - **address** = indirizzo IP dell'interfaccia (192.168.X.Y)
  - **netmask** = 255.255.255.0
  - **network** = indirizzo della rete (192.168.X.0)
  - **broadcast** = indirizzo di broadcast (192.168.X.255)
  - **gateway** = default gateway, da utilizzare nel caso la configurazione di rete lo richieda

**3. Esempi di configuraizoni:**

```bash
auto eth0  # All'avvio di sistema avvia automaticamente l'interfaccia

iface eth0 inet static  # Specifiche dell'interfaccia
  address 192.168.1.1   # Specifica dell'indirizzo
```

**3. Attivare l'interfaccia se spenta**

All'avvio del sistema, se non è presente la direttiva auto nei file di 
configurazione opportuni, l'interfaccia di rete sarà spenta.

Per attivare l'interfaccia configurandola utilizzando i file di configurazione, 
utilizzare i comandi ifup e ifdown:
```bash
$ ifdown <iface>  # disattiva l'interfaccia
$ ifup <iface>    # attiva l'interfaccia
```

Ad esempio:

```bash
$ ifdown eth0
$ ifup eth0
$ ifdown eth0 && ifup eth0
```

Note:
 - l'opzione **-a** permette di agire su tutte le interfacce configurate.
 - in caso di errori nei file di configurazione, il comando **ifup** fallirà