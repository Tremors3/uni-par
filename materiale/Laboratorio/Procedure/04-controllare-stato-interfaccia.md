## Consultare la configurazione attuale

Usare il comando **ifconfig** (*deprecato*, ma usato ancora spesso):

```bash
$ ifconfig [-a] [<name>]
```

Se non viene specificata nessuna interfaccia, vengono mostrate tutte le interfacce attive. Usando l'opzione **-a** vengono visualizzate anche le interfacce non attive.

Oppure **ip** (*suite iproute2*):

```bash
$ ip addr show [dev <name>]
```

### NOTA: per controllare lo stato dei un'interfaccia (così come di qualsiasi altra configurazione), non controllare il file della configurazione!