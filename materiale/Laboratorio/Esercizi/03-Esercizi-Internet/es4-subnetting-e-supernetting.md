## `Subnetting`

### Esercizio 4

> Organizzare in quattro subnet la rete 155.185.48.0/24, sapendo che una delle reti includerà un massimo 120 host, mentre le altre sono di dimensioni inferiori. Si richiede di sfruttare completamente il range di indirizzi, e non sovradimensionare inutilmente le subnet (suggerimento => 1/8 + 1/8 + 1/4 + 1/2 = 1).

```
Prima Rete (120/126 hosts)
netmask: 255.255.255. b1 0000000 | 255.255.255.128 | 25 
network: 155.185.48.  b0 0000000 | 155.185.48.0
h-range: 155.185.48.1 <> 155.185.48.126
brdcast: 155.185.48.127

Seconda Rete (62 hosts)
netmask: 255.255.255. b11 000000 | 255.255.255.192 | 26
network: 155.185.48.  b10 000000 | 155.185.48.128
h-range: 155.185.48.129 <> 155.185.48.190
brdcast: 155.185.48.191

Terza Rete (30 hosts)
netmask: 255.255.255. b111 00000 | 255.255.255.224 | 27
network: 155.185.48.  b110 00000 | 155.185.48.192
h-range: 155.185.48.193 <> 155.185.48.222
brdcast: 155.185.48.223

Quarta Rete (30 hosts)
netmask: 255.255.255. b111 00000 | 255.255.255.224 | 27
network: 155.185.48.  b111 00000 | 155.185.48.224
h-range: 155.185.48.225 <> 155.185.48.253
brdcast: 155.185.48.255
```

### Esercizio 5

> Quddividere la seguente rete in due sottoreti distinte: `192.168.0.0/23`; e successivamente suddividere le due sottoreti ottenute in quattro.

```
Rete Originale (510 hosts)
netmask: 255.255. b1111111 0 .0 | 255.255.254 | 23
network: 192.168. b0000000 0 .0 | 192.168.0.0
```

Suddivisione della rete in due sottoreti:

```
Prima Sottorete (253 hosts)
netmask: 255.255. b1111111 1 .0 | 255.255.255.0 | 24
network: 192.168. b0000000 0 .0 | 192.168.0.0
h-range: 192.168.0.1 <> 192.168.0.254
brdcast: 192.168.0.255

Seconda Sottorete (253 hosts)
netmask: 255.255. b1111111 1 .0 | 255.255.255.0 | 24
network: 192.168. b0000000 1 .0 | 192.168.1.0
h-range: 192.168.1.1 <> 192.168.1.254
brdcast: 192.168.1.255
```

Suddivisione della rete originale in quattro sottoreti:

```
Prima Sottorete (126 hosts)
netmask: 255.255.255. b1 0000000 | 255.255.255.128 | 25
network: 192.168.0.   b0 0000000 | 192.168.0.0
h-range: 192.168.0.1 <> 192.168.0.126
brdcast: 192.168.0.127

Seconda Sottorete (126 hosts)
netmask: 255.255.255. b1 0000000 | 255.255.255.128 | 25
network: 192.168.0.   b1 0000000 | 192.168.0.128
h-range: 192.168.0.129 <> 192.168.0.254
brdcast: 192.168.0.255

Terza Sottorete (126 hosts)
netmask: 255.255.255. b1 0000000 | 255.255.255.128 | 25
network: 192.168.1.   b0 0000000 | 192.168.1.0
h-range: 192.168.1.1 <> 192.168.1.126
brdcast: 192.168.1.127

Quarta Sottorete (126 hosts)
netmask: 255.255.255. b1 0000000 | 255.255.255.128 | 25
network: 192.168.1.   b1 0000000 | 192.168.1.128
h-range: 192.168.1.129 <> 192.168.1.254
brdcast: 192.168.1.255
```

## `Supernetting`