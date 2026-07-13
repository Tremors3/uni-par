
# PRIMA SIMULAZIONE ESAME

- **IMPORTANTE**: Ho invertito le interfacce `eth0` ed `eth1` di **GW** rispetto al disegno della prova fornitaci dal prof.

- **NOTA**: Non dimenticare di **abilitare le interfacce** sulle quali sono state configurate VLAN.

### STUDIO DELLA RETE

```
Address Range: 10.108.54.0/23 <> 10.108.55.255/23

LAN1: 10.108.55.0/25
network: 10.108.55.0
netmask: 255.255.255.128 /25
hostmin: 10.108.55.1
hostmax: 10.108.55.126
brdcast: 10.108.55.127

LAN2: 10.108.55.128/25
network: 10.108.55.128
netmask: 255.255.255.128 /25
hostmin: 10.108.55.129
hostmax: 10.108.55.254
brdcast: 10.108.55.255

LAN3: 10.108.54.0/29
network: 10.108.54.0
netmask: 255.255.255.248 /29
hostmin: 10.108.54.1
hostmax: 10.108.54.6
brdcast: 10.108.54.7

LAN4: 10.108.54.8/29
network: 10.108.54.8
netmask: 255.255.255.248 /29
hostmin: 10.108.54.9
hostmax: 10.108.54.14
brdcast: 10.108.54.15

LAN5: 10.108.54.16/29
network: 10.108.54.16
netmask: 255.255.255.248 /29
hostmin: 10.108.54.17
hostmax: 10.108.54.22
brdcast: 10.108.54.23

Sottoreti non allocate:

1) 10.108.54.24/29
2) 10.108.54.32/27
3) 10.108.54.64/26
4) 10.108.54.128/25

Metodo per trovare sottoreti non allocate (schemino rapido):
8 8 | 8 x8 | x32 | x64 | x128
```

### SCHEMA LOGICO DELLE VLAN

```
 H1
 ┌└─── VLAN1 ─── R1 ─── VLAN4 ───┐
S1               │               │
               VLAN3             GW ─── External
 H2              │               │
 ┌└─── VLAN2 ─── R2 ─── VLAN5 ───┘
S2
```

### CONFIGURAZIONE VLAN SWITCH1

```bash
# ===== CREATING VLANS
vlan/create 10 # VLAN1
vlan/create 20 # VLAN2
vlan/create 30 # VLAN3
vlan/create 40 # VLAN4
vlan/create 50 # VLAN5

# ===== VLAN1
port/setvlan 2 10 # H1
port/setvlan 3 10 # S1
vlan/addport 10 1 # R1

# ===== VLAN2
port/setvlan 5 20 # H2
port/setvlan 6 20 # S2
vlan/addport 20 4 # R2

# ===== VLAN3
vlan/addport 30 1 # R1
vlan/addport 30 4 # R2

# ===== VLAN4
vlan/addport 40 1 # R1
vlan/addport 40 8 # GW

# ===== VLAN5
vlan/addport 50 4 # R2
vlan/addport 50 8 # GW
```

### CONFIGURAZIONE H1

```bash
(H1) $ vim /etc/network/interfaces
"""
auto eth0

iface eth0 inet static
  address 10.108.55.1/25
  gateway 10.108.55.126
"""
(H1) $ ifup -a
```

### CONFIGURAZIONE S1

```bash
(S1) $ vim /etc/network/interfaces
"""
auto eth0

iface eth0 inet static
  address 10.108.55.2/25
  gateway 10.108.55.126
"""
(S1) $ ifup -a
```

### CONFIGURAZIONE H2

```bash
(H2) $ vim /etc/network/interfaces
"""
auto eth0

iface eth0 inet static
  address 10.108.55.129/25
  gateway 10.108.55.254
"""
(H2) $ ifup -a
```

### CONFIGURAZIONE S2

```bash
(S2) $ vim /etc/network/interfaces
"""
auto eth0

iface eth0 inet static
  address 10.108.55.130/25
  gateway 10.108.55.254
"""
(S2) $ ifup -a
```

### CONFIGURAZIONE R1

```bash
(R1) $ ifconfig eth0 up
(R1) $ vim /etc/network/interfaces
"""
auto eth0.10 eth0.30 eth0.40

iface eth0.10 inet static
  address 10.108.55.126/25

iface eth0.30 inet static
  address 10.108.54.6/29
  post-up route add -net 10.108.55.128/25 gw 10.108.54.5

iface eth0.40 inet static
  address 10.108.54.13/29
  gateway 10.108.54.14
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

```bash
(R2) $ ifconfig eth0 up
(R2) $ vim /etc/network/interfaces
"""
auto eth0.20 eth0.30 eth0.50

iface eth0.20 inet static
  address 10.108.55.254/25

iface eth0.30 inet static
  address 10.108.54.5/29
  post-up route add -net 10.108.55.0/25 gw 10.108.54.6

iface eth0.50 inet static
  address 10.108.54.21/29
  gateway 10.108.54.22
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
(GW) $ ifconfig eth0 up
(GW) $ vim /etc/network/interfaces
"""
auto eth0.40 eth0.50 eth1

iface eth0.40 inet static
  address 10.108.54.14/29
  post-up route add -net 10.108.55.0/25 gw 10.108.54.13

iface eth0.50 inet static
  address 10.108.54.22/29
  post-up route add -net 10.108.55.128/25 gw 10.108.54.21

iface eth1 inet static
  address 4.3.2.1/32
  post-up ip addr add 1.2.3.4/32 dev eth1
  post-up route add -host 3.3.3.3/32 dev eth1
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

### CONFIGURAZIONE NATTING GW

```bash
# SNAT
(GW) $ iptables -t nat -A POSTROUTING -s 10.108.55.0/25 -o eth1 -j SNAT --to-source 4.3.2.1
(GW) $ iptables -t nat -A POSTROUTING -s 10.108.55.128/25 -o eth1 -j SNAT --to-source 1.2.3.4
# DNAT
(GW) $ iptables -t nat -A PREROUTING -d 4.3.2.1 -i eth1 -p tcp --dport 80 -j DNAT --to-destination 10.108.55.2
(GW) $ iptables -t nat -A PREROUTING -d 1.2.3.4 -i eth1 -p tcp --dport 25 -j DNAT --to-destination 10.108.55.130
# Checking
(GW) $ iptables -t nat -nvL --line-numbers
# Saving
(GW) $ iptables-save > /etc/iptables/rules.v4
```

### CONFIGURAZIONE FIREWALLING GW

```bash
# Setting FORWARD DROP Policy
(GW) $ iptables -t filter -P FORWARD DROP

# S1 HTTP Policies
(GW) $ iptables -t filter -A FORWARD -i eth1 -o eth0.40 -d 10.108.55.2 -p tcp --dport 80 -m state --state NEW,ESTABLISHED -j ACCEPT
(GW) $ iptables -t filter -A FORWARD -o eth1 -i eth0.40 -s 10.108.55.2 -p tcp --sport 80 -m state --state ESTABLISHED -j ACCEPT
# S2 SMTP Policies
(GW) $ iptables -t filter -A FORWARD -i eth1 -o eth0.50 -d 10.108.55.130 -p tcp --dport 25 -m state --state NEW,ESTABLISHED -j ACCEPT
(GW) $ iptables -t filter -A FORWARD -o eth1 -i eth0.50 -s 10.108.55.130 -p tcp --sport 25 -m state --state ESTABLISHED -j ACCEPT

# LAN1 INTERNET ACCESS (HTTP 80,443)
(GW) $ iptables -t filter -A FORWARD -i eth0.40 -o eth1 -s 10.108.55.0/25 -p tcp -m multiport --dpost 80,443 -m state --state NEW,ESTABLISHED -j ACCEPT
(GW) $ iptables -t filter -A FORWARD -o eth0.40 -i eth1 -d 10.108.55.0/25 -p tcp -m multiport --sport 80,443 -m state --state ESTABLISHED -j ACCEPT
# LAN2 INTERNET ACCESS (HTTP 80,443)
(GW) $ iptables -t filter -A FORWARD -i eth0.40 -o eth1 -s 10.108.55.128/25 -p tcp -m multiport --dpost 80,443 -m state --state NEW,ESTABLISHED -j ACCEPT
(GW) $ iptables -t filter -A FORWARD -o eth0.40 -i eth1 -d 10.108.55.128/25 -p tcp -m multiport --sport 80,443 -m state --state ESTABLISHED -j ACCEPT

# In teoria l'ultimo punto è già soddisfatto. La Policy di DROP nella chain FORWARD di GW impedisce l'accesso ad Internet alle altre LAN. 

# Checking
(GW) $ iptables -t filter -nvL --line-numbers
# Saving
(GW) $ iptables-save > /etc/iptables/rules.v4
```