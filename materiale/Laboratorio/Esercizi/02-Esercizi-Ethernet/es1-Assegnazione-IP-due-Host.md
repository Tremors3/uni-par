
## Assegnazione di indirizzi IP a due host

1. Avviare Marionet e creare due Host, il primo di nome `m1`, il secondo di nome `m2`.

2. Collegare i due host attraverso un Cavo Incrociato c1

3. Avviare le due macchine e controllare che i rispettivi nomi siano effettivamente `m1` e `m2`.

4. Assegnare un indirizzo ip ad entrambe le macchine tramite il comando "ifconfig":

    Macchina `m1`:
    ```bash
    $ ifconfig eth0 192.168.0.1/24
    ```
    Macchine `m2`:
    ```bash
    $ ifconfig eth0 192.168.0.2/24
    ```