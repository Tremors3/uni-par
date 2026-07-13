# Analisi della tabella ARP

Comandi arp...:

```bash
(h1) $ ping 192.168.1.1
(h1) $ arp
```

Output:

```
Address       HWtype  HWaddress           Flags Mask  Iface
192.168.1.1   ether   02:04:06:64:66:db   C           eth0 
```

...e ip neigh:

```bash
(h1) $ ip neigh
```

Output:

```
192.168.1.1 dev eth0 lladdr 02:04:06:64:66:db REACHABLE
```