## `Calcolo Indirizzi IP`

Multipli di 16:

0 16 32 48 64 80 96 112 128 144 160 176 192 208 224 240 256

### Esercizio 1

>Calcolare tutti i parametri delle subnet per gli indirizzi IP:

> a. `192.168.5.157`/`20`

```
Prima sottorete (1/16)
netmask: 255.255. b1111 0000 .0 | 255.255.240.0 | 20
network: 192.168.0.0
brdcast: 192.168.15.255
h-range: 192.168.0.1 <> 192.168.15.254
h-total: 2 ** 12 - 2 = 4094
```

> b. `192.168.5.157`/`28`

```
Decima sottorete (10/16)
netmask: 255.255.255. b1111 0000 | 255.255.255.240 | 28
network: 192.168.5.144
brdcast: 192.168.5.159
h-range: 192.168.5.145 <> 192.168.5.158
h-total: 2 ** 4 - 2 = 14
```

> c. `155.185.48.200`/`26`

```
Quarta sottorete (4/4)
netmask: 255.255.255. b11 000000 | 255.255.255.192 | 26
network: 192.168.48.192
brdcast: 192.168.48.255
h-range: 192.168.48.193 <> 192.168.48.254
h-total: 2 ** 6 - 2 = 62
```

### Esercizio 2

>Calcolare il CIDR, HostMin, HostMax e il numero di host, dati
> - **NetID** = `192.168.40.0` e
> - **netmask** = `255.255.252.0`

```
Undicesima sottorete (11/64)
netmask: 255.255. b111111 00 . 0 | 255.255.252.0 | 22
network: 192.168.40.0
brdcast: 192.168.43.255
h-range: 192.168.40.1 <> 192.168.43.254
h-total: 2 ** 10 - 2 = 1022
```

Spiegazione:

```
2^6 = 64 sottoreti;
256 / 64 = 4 host per rete;
40 / 4 + 1 = 11 contando anche la primissima sottorete.
```

### Esercizio 3

>Trovare tutti i parametri della subnet sapendo che uno degli host ha indirizzo IP `10.51.45.3/14`

```
Tredicesima sottorete (13/64)
network: 10.48.0.0
netmask: 255. b111111 00 .0.0 | 255.252.0.0 | 14
brdcast: 10.51.255.255
h-range: 10.48.0.1 <> 10.51.255.254
h-total: 2 ** 18 - 2 = 262142
```