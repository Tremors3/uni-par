
# QUARTA SIMULAZIONE ESAME

- **NOTA**: Non dimenticare che l'**ordine di inserimento** delle regole di Nat e Firewall è importante.

- **NOTA**: Non dimenticare di **abilitare le interfacce** sulle quali sono state configurate le VLAN.

- **NOTA**: Non dimenticare di collegare i due switch tramite un **cavo incrociato**!

### STUDIO DELLA RETE

```bash
Il range 15.30.128.128/25 è riservato.

15.30.128.0/23 <> 15.30.129.255/23

LAN1(H1, R1) include fino a 100 host, R1 occupa l’ultimo indirizzo
network: 15.30.129.0     / 25
netmask: 255.255.255.128 / 25
hostmin: 15.30.129.1
hostmax: 15.30.129.126
brdcast: 15.30.129.127

LAN2(H2, R2) include fino a 100 host, R2 occupa l’ultimo indirizzo
network: 15.30.129.128   / 25
netmask: 255.255.255.128 / 25
hostmin: 15.30.129.129
hostmax: 15.30.129.254
brdcast: 15.30.129.255

LAN3(R1, R2) include fino a 50 host, R1 e R2 occupano il penultimo e l’ultimo indirizzo
network: 15.30.128.0     / 26
netmask: 255.255.255.192 / 26
hostmin: 15.30.128.1
hostmax: 15.30.128.62
brdcast: 15.30.128.63

LAN4(S1, R2, GW) include fino a 20 host, R2 e GW occupano il penultimo e l’ultimo indirizzo
network: 15.30.128.64    / 27
netmask: 255.255.255.224 / 27
hostmin: 15.30.128.65
hostmax: 15.30.128.94
brdcast: 15.30.128.95

Sottoreti non allocate:

1) 15.30.128.96 / 27

Metodo per trovare sottoreti non allocate (schemino rapido):

64 | 32 x32 | r128 

```

### SCHEMA LOGICO DELLE VLAN

```
H1 ─── VLAN1 ─── R1
                 │
               VLAN3     S1
                 │       |
H2 ─── VLAN2 ─── R2 ─── VLAN4 ─── GW ─── External
```

### CONFIGURAZIONE VLAN SWITCH

#### Secondo Switch (Sw2)

```bash
# ===== CREATING VLANS
vlan/create 10 # VLAN1
vlan/create 20 # VLAN2
vlan/create 30 # VLAN3
vlan/create 40 # VLAN4

# ===== VLAN 1
port/setvlan 1 10 # H1
vlan/addport 10 3 # R1

# ===== VLAN 2
port/setvlan 2 20 # H2
vlan/addport 20 4 # R2

# ===== VLAN 3
vlan/addport 30 3 # R1
vlan/addport 30 4 # R2

# ===== VLAN 4
vlan/addport 40 4 # R2
vlan/addport 40 6 # Gateway
```

### CONFIGURAZIONE H1

```bash
(H1) $ vim /etc/network/interfaces
"""
auto eth0

iface eth0 inet static
  address 15.30.129.1/25
  gateway 15.30.129.126
"""
(H1) $ ifup -a
```

### CONFIGURAZIONE H2

```bash
(H2) $ vim /etc/network/interfaces
"""
auto eth0

iface eth0 inet static
  address 15.30.129.129/25
  gateway 15.30.129.254
"""
(H2) $ ifup -a
```

### CONFIGURAZIONE S1

```bash
(S1) $ vim /etc/network/interfaces
"""
auto eth0

iface eth0 inet static
  address 15.30.128.65/26
  gateway 15.30.128.94
"""
(S1) $ ifup -a
```

### CONFIGURAZIONE M1

```bash
(M1) $ vim /etc/network/interfaces
"""
auto eth0

iface eth0 inet static
  address 192.168.30.1/24
  gateway 192.168.30.254
"""
(M1) $ ifup -a
```

### CONFIGURAZIONE R1

```bash
(R1) $ ifconfig eth0 up
(R1) $ vim /etc/network/interfaces
"""
auto eth0.10 eth0.30

iface eth0.10 inet static
  address 15.30.129.126/25

iface eth0.30 inet static
  address 15.30.128.62/26
  gateway 15.30.128.61
"""
(R1) $ ifup -a
```
```bash
(R1) $ vim /etc/sysctl.conf
"""
net.ipv4.ip_forward = 1
"""
(R1) $ sysctl -p
```

### CONFIGURAZIONE R2

Notare la configurazione del bridge.

```bash
(R2) $ ifconfig eth0 up
(R2) $ vim /etc/network/interfaces
"""
auto eth0.20 eth0.30 eth0.40 eth1 br40

iface eth0.20 inet static
  address 15.30.129.254/25

iface eth0.30 inet static
  address 15.30.128.61/26
  post-up route add -net 15.30.129.0/25 gw 15.30.128.62

# Bridge Configuration
iface br40 inet static
  bridge_ports eth0.40 eth1
  address 15.30.128.93/27
  gateway 15.30.128.94

iface eth0.40 inet static
  address 0.0.0.0/0

iface eth1 inet static
  address 0.0.0.0/0
"""
(R2) $ ifup -a
```
```bash
(R2) $ vim /etc/sysctl.conf
"""
net.ipv4.ip_forward = 1
"""
(R2) $ sysctl -p
```

### CONFIGURAZIONE GW

```bash
(GW) $ ifconfig eth1 up
(GW) $ vim /etc/network/interfaces
"""
auto eth0 eth1.40 eth2

iface eth0 inet static
  address 192.168.30.254/24

iface eth1.40 inet static
  address 15.30.128.94/27
  post-up route add -net 15.30.129.0/24 gw 15.30.128.93

iface eth2 inet static
  address 15.30.128.254/32
  post-up ip addr add 15.30.128.253/32 dev eth2
  post-up route add -host 1.1.1.1 dev eth2
"""
(GW) $ ifup -a
```
```bash
(GW) $ vim /etc/sysctl.conf
"""
net.ipv4.ip_forward = 1
"""
(GW) $ sysctl -p
```

### CONFIGURAZIONE External

```bash
(External) $ vim /etc/network/interfaces
"""
auto eth0

iface eth0 inet static
  address 1.1.1.1/32
  post-up route add -host 15.30.128.253 dev eth0
  post-up route add -host 15.30.128.254 dev eth0
"""
(External) $ ifup -a
```

### CONFIGURAZIONE NATTING GW

#### (*Punto 3.b*)

```bash
# SNAT on GW
(GW) $ iptables -t nat -A POSTROUTING -o eth1.40 -s 192.168.30.0/24 -j SNAT --to-source 15.30.128.94
# Checking
(GW) $ iptables -t nat -nvL --line-numbers
# Saving
(GW) $ iptables-save > /etc/iptables/rules.v4
```

#### (*Punto 3.c*)

```bash
# DNAT on GW
(GW) $ iptables -t nat -A PREROUTING -i eth1.40 -d 15.30.128.94 -p tcp --dport 2222 -j DNAT --to-destination 192.168.30.1:22
# Checking
(GW) $ iptables -t nat -nvL --line-numbers
# Saving
(GW) $ iptables-save > /etc/iptables/rules.v4
```

#### (*Punto 3.d*)

- **VEDI**: configurazione ip aggiuntivo a scelta `15.30.128.253` su **GW**.
- **VEDI**: configurazione rotta aggiuntiva verso `15.30.128.253` su **External**.

```bash
# SNAT on GW
(GW) $ iptables -t nat -A POSTROUTING -o eth2 -s 192.168.30.0/24 -j SNAT --to-source 15.30.128.253
# Checking
(GW) $ iptables -t nat -nvL --line-numbers
# Saving
(GW) $ iptables-save > /etc/iptables/rules.v4
```

#### (*Punto 3.e*)

- **VEDI**: configurazioni del punto precedente.

```bash
# DNAT on GW
(GW) $ iptables -t nat -A PREROUTING -i eth1.40 -d 15.30.128.253 -p tcp --dport 443 -j DNAT --to-destination 192.168.30.1
(GW) $ iptables -t nat -A PREROUTING -i eth2 -d 15.30.128.253 -p tcp --dport 443 -j DNAT --to-destination 192.168.30.1
# Checking
(GW) $ iptables -t nat -nvL --line-numbers
# Saving
(GW) $ iptables-save > /etc/iptables/rules.v4
```

### CONFIGURAZIONE FIREWALL GW

#### (*Punto 4.a*)

```bash
# DNAT on GW
(GW) $ iptables -t filter -P FORWARD DROP
(GW) $ iptables -t filter -P INPUT DROP
(GW) $ iptables -t filter -P OUTPUT DROP

# Checking
(GW) $ iptables -t nat -nvL --line-numbers
# Saving
(GW) $ iptables-save > /etc/iptables/rules.v4
```

#### (*Punto 4.b*)

```bash
# DNAT on GW
(GW) $ TODO
# Checking
(GW) $ iptables -t nat -nvL --line-numbers
# Saving
(GW) $ iptables-save > /etc/iptables/rules.v4
```

#### (*Punto 4.c*)

```bash
# DNAT on GW
(GW) $ TODO
# Checking
(GW) $ iptables -t nat -nvL --line-numbers
# Saving
(GW) $ iptables-save > /etc/iptables/rules.v4
```
