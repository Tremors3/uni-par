## Vogliamo associare gli ip conosciuti ai relativi hostname

Inserire le giuste informazioni di rete per risolvere i nomi, si agisce sul file /etc/hosts.

1. Aprire il file

    ```bash
    $ vim /etc/hosts
    ```

2. Inserire le associazioni:

    ```txt
    127.0.0.1 localhost
    192.168.1.1 h1
    192.168.1.2 h2
    ```

Ricordare che il file viene letto dal sistema dall'alto al basso, per cui ogni conflitto viene risolto dando precedenza alla prima corrispondenza trovata.

Le modalità e l'ordine in cui vengono risolti gli hostname è gestito dal Name Service Switch (/etc/nsswitch.conf).