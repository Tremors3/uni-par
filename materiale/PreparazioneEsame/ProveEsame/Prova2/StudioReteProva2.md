
# SECONDA SIMULAZIONE ESAME

- **NOTA**: Non dimenticare che l'**ordine di inserimento** delle regole di Nat e Firewall è importante.

- **NOTA**: Non dimenticare di **abilitare le interfacce** sulle quali sono state configurate le VLAN.

- **NOTA**: Non dimenticare di collegare i due switch tramite un **cavo incrociato**!

### STUDIO DELLA RETE

```bash
192.168.254.0/23 <> 192.168.255.255/23

LAN1
network: 192.168.254.0   / 26
netmask: 255.255.255.192 / 26
hostmin: 192.168.254.1
hostmax: 192.168.254.62
brdcast: 192.168.254.63

LAN2
network: 192.168.255.0   / 24 
netmask: 255.255.255.0   / 24
hostmin: 192.168.255.1
hostmax: 192.168.255.254
brdcast: 192.168.255.255

LAN3
network: 192.168.254.96  / 28
netmask: 255.255.255.240 / 28
hostmin: 192.168.254.97
hostmax: 192.168.254.110
brdcast: 192.168.254.111

LAN4
network: 192.168.254.64  / 27
netmask: 255.255.255.224 / 27
hostmin: 192.168.254.65
hostmax: 192.168.254.94
brdcast: 192.168.254.95

Sottoreti non allocate:

1) 192.168.254.112/28
2) 192.168.254.128/25

Metodo per trovare sottoreti non allocate (schemino rapido):

64 | 32 | 16 | x16 | x128

```

### SCHEMA LOGICO DELLE VLAN

```
H1 ─── VLAN1 ─── R1
                 │
               VLAN3 ─── GW ─── External
                 │       │
H2 ─── VLAN2 ─── R2    LAN4 ─── Server
```

### CONFIGURAZIONE VLAN SWITCH

#### Secondo Switch (Sw2)

```bash
# ===== CREATING VLANS
vlan/create 10 # VLAN1
vlan/create 20 # VLAN2
vlan/create 30 # VLAN3

# ===== VLAN1
vlan/addport 10 2 # R1

# ===== VLAN2
port/setvlan 1 20 # H2

# ===== VLAN3
vlan/addport 30 2 # R1

# ===== SWITCH 3
vlan/addport 10 4
vlan/addport 20 4
vlan/addport 30 4

# ===== GATEWAY
vlan/addport 30 3
```

#### Terzo Switch (Sw3)

```bash
# ===== CREATING VLANS
vlan/create 10 # VLAN1
vlan/create 20 # VLAN2
vlan/create 30 # VLAN3

# ===== VLAN1
port/setvlan 1 10 # H1

# ===== VLAN2
vlan/addport 20 2 # R2

# ===== VLAN3
vlan/addport 30 2 # R2

# ===== SWITCH 2
vlan/addport 10 4 
vlan/addport 20 4 
vlan/addport 30 4 
```

### CONFIGURAZIONE H1

```bash
(H1) $ vim /etc/network/interfaces
"""
auto eth0

iface eth0 inet static
  address 192.168.254.1/26
  gateway 192.168.254.62
"""
(H1) $ ifup -a
```

### CONFIGURAZIONE H2

```bash
(H2) $ vim /etc/network/interfaces
"""
auto eth0

iface eth0 inet static
  address 192.168.255.1/26
  gateway 192.168.255.254
"""
(H2) $ ifup -a
```

### CONFIGURAZIONE R1

```bash
(R1) $ ifconfig eth0 up
(R1) $ vim /etc/network/interfaces
"""
auto eth0.10 eth0.30

iface eth0.10 inet static
  address 192.168.254.62/26

iface eth0.30 inet static
  address 192.168.254.109/28
  gateway 192.168.254.110
  post-up route add -net 192.168.255.0/24 gw 192.168.254.108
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
auto eth0.20 eth0.30

iface eth0.20 inet static
  address 192.168.255.254/24

iface eth0.30 inet static
  address 192.168.254.108/28
  gateway 192.168.254.110
  post-up route add -net 192.168.254.0/26 gw 192.168.254.109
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
auto eth0 eth1.30 eth2

iface eth0 inet static
  address 1.1.1.1/32
  post-up ip addr add 2.2.2.2/32 dev eth0
  post-up route add -host 3.3.3.3 dev eth0

iface eth1.30 inet static
  address 192.168.254.110/28
  post-up route add -net 192.168.254.0/26 gw 192.168.254.109
  post-up route add -net 192.168.255.0/24 gw 192.168.254.108

iface eth2 inet static
  address 192.168.254.94/27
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

### CONFIGURAZIONE Server

```bash
(Server) $ vim /etc/network/interfaces
"""
auto eth0

iface eth0 inet static
  address 192.168.254.65/26
  gateway 192.168.254.94
"""
(Server) $ ifup -a
```

### CONFIGURAZIONE External

```bash
(External) $ vim /etc/network/interfaces
"""
auto eth0

iface eth0 inet static
  address 3.3.3.3/32
  post-up route add -host 1.1.1.1 dev eth0
  post-up route add -host 2.2.2.2 dev eth0
"""
(External) $ ifup -a
```

### CONFIGURAZIONE NATTING GW

Ricorda che l'ordine di inserimento è importante!

```bash
# SNAT
(GW) $ iptables -t nat -A POSTROUTING -s 192.168.255.1    -o eth0 -j SNAT --to-source 1.1.1.1
(GW) $ iptables -t nat -A POSTROUTING -s 192.168.255.0/24 -o eth0 -j SNAT --to-source 2.2.2.2
(GW) $ iptables -t nat -A POSTROUTING -s 192.168.254.0/26 -o eth0 -j SNAT --to-source 2.2.2.2

# DNAT
(GW) $ iptables -t nat -A PREROUTING -i eth0 -d 2.2.2.2 -p tcp --dport 443 -j DNAT --to-destination 192.168.254.65
(GW) $ iptables -t nat -A PREROUTING -i eth0 -d 2.2.2.2 -p tcp --dport 25 -j DNAT --to-destination 192.168.254.1

# Checking
(GW) $ iptables -t nat -nvL --line-numbers
# Saving
(GW) $ iptables-save > /etc/iptables/rules.v4
```

### CONFIGURAZIONE FIREWALLING GW, R1, R2

Ricorda che l'ordine di inserimento è importante!

```bash
# Consentire a Server di rispondere alle richieste HTTPs in arrivo sulla porta 443
(GW) $ iptables -t filter -A FORWARD -s 192.168.254.65 -i eth2 -o eth0 -p tcp --sport 443 -m state --state ESTABLISHED -j ACCEPT
(GW) $ iptables -t filter -A FORWARD -d 192.168.254.65 -i eth0 -o eth2 -p tcp --dport 443 -m state --state NEW,ESTABLISHED -j ACCEPT

# Impedire il traffico in uscita verso Internet da LAN3 e LAN4
(GW) $ iptables -t filter -A FORWARD -s 192.168.254.64/27 -i eth2 -o eth0 -j REJECT
(GW) $ iptables -t filter -A FORWARD -s 192.168.254.96/28 -i eth1.30 -o eth0 -j REJECT

# Impedire la comunicazione interne alla rete da e verso gli host delle reti LAN3 e LAN4
# LAN1 ───X─── LAN3 & LAN4
(R1) $ iptables -t filter -A FORWARD -s 192.168.254.0/26 -d 192.168.254.96/28 -j REJECT
(R1) $ iptables -t filter -A FORWARD -s 192.168.254.0/26 -d 192.168.254.64/27 -j REJECT
# LAN2 ───X─── LAN3 & LAN4
(R2) $ iptables -t filter -A FORWARD -s 192.168.255.0/24 -d 192.168.254.96/28 -j REJECT
(R2) $ iptables -t filter -A FORWARD -s 192.168.255.0/24 -d 192.168.254.64/27 -j REJECT

# Checking
(GW/R1/R2) $ iptables -t filter -nvL --line-numbers
# Saving
(GW/R1/R2) $ iptables-save > /etc/iptables/rules.v4
```
