## Vogliamo settare l'host name della nostra macchina

### Stampa dell'hostname attuale

```bash
$ hostname
```

### Assegnazione dell'hostname

Per assegnare temporaneamente l'hostname usare il comando:

```bash
$ hostname <nome>
```

### Assegnazione Permanente dell'hostname

1. Per assegnare in modo permanente l'hostname della macchina che stiamo configurando, editare il file /etc/hostname in modo che contenga il nome del nodo

```bash
$ vim /etc/hostname
```

2. Ed inserire il nome della macchina:

```txt
NomeMacchina
```