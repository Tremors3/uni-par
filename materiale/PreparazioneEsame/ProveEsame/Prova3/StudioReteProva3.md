
# TERZA SIMULAZIONE ESAME

- **NOTA**: Non dimenticare che l'**ordine di inserimento** delle regole di Nat e Firewall è importante.

- **NOTA**: Non dimenticare di **abilitare le interfacce** sulle quali sono state configurate le VLAN.

- **NOTA**: Non dimenticare di collegare i due switch tramite un **cavo incrociato**!

### STUDIO DELLA RETE

```bash
Il range 89.55.4.192/26 è riservato.

89.55.4.0/23 <> 89.55.5.255/23

LAN1(H1, R1) include fino a 250 host
network: 89.55.5.0       / 24
netmask: 255.255.255.0   / 24
hostmin: 89.55.5.1
hostmax: 89.55.5.254
brdcast: 89.55.5.255

LAN2(H2, R2) include fino a 120 host
network: 89.55.4.0       / 25
netmask: 255.255.255.128 / 25
hostmin: 89.55.4.1
hostmax: 89.55.4.126
brdcast: 89.55.4.127

LAN3(R1, R2, GW) include fino a 20 host
network: 89.55.4.128     / 27
netmask: 255.255.255.224 / 27
hostmin: 89.55.4.129
hostmax: 89.55.4.158
brdcast: 89.55.4.159

Sottoreti non allocate:

1) 89.55.4.160 / 27

Metodo per trovare sottoreti non allocate (schemino rapido):

128 | 32 | x32 | r64

```

### SCHEMA LOGICO DELLE VLAN

```
H1 ─── VLAN1 ─── R1 ─── VLAN100 ─── M1
                 │
               VLAN3 ─── GW ─── External
                 │
H2 ─── VLAN2 ─── R2
```

### CONFIGURAZIONE VLAN SWITCH

#### Primo Switch (Sw1)

```bash
# ===== CREATING VLANS
vlan/create 10 # VLAN1
vlan/create 20 # VLAN2
vlan/create 30 # VLAN3
vlan/create 100 # VLAN AGGIUNTIVA

# ===== VLAN1
vlan/addport 10 2 # R1

# ===== VLAN2
vlan/addport 20 3 # R2

# ===== VLAN3
vlan/addport 30 2 # R1
vlan/addport 30 3 # R2

# ===== VLAN AGGIUNTIVA
port/setvlan 1 100 # M1
vlan/addport 100 2 # R1

# ===== SIWTCH2
vlan/addport 10 4
vlan/addport 20 4
vlan/addport 30 4
```

#### Secondo Switch (Sw2)

```bash
# ===== CREATING VLANS
vlan/create 10 # VLAN1
vlan/create 20 # VLAN2
vlan/create 30 # VLAN3

# ===== VLAN1
port/setvlan 1 10 # H1

# ===== VLAN2
port/setvlan 2 20 # H2

# ===== VLAN3 (Gateway)
vlan/addport 30 3 # Gw

# ===== SIWTCH2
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
  address 89.55.5.1/24
  gateway 89.55.5.254
"""
(H1) $ ifup -a
```

### CONFIGURAZIONE H2

```bash
(H2) $ vim /etc/network/interfaces
"""
auto eth0

iface eth0 inet static
  address 89.55.4.1/25
  gateway 89.55.4.126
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
  address 89.55.5.254/24

iface eth0.30 inet static
  address 89.55.4.157/27
  gateway 89.55.4.158
  post-up route add -net 89.55.4.0/25 gw 89.55.4.156

# CONFIGURAZIONE AGGIUNTIVA
auto eth0.100
iface eth0.100 inet static
  address 10.10.0.254/24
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
  address 89.55.4.126/25

iface eth0.30 inet static
  address 89.55.4.156/27
  gateway 89.55.4.158
  post-up route add -net 89.55.5.0/24 gw 89.55.4.157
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
auto eth0 eth1.30

iface eth0 inet static
  address 89.55.4.255/32
  post-up route add -host 1.1.1.1 dev eth0

iface eth1.30 inet static
  address 89.55.4.158/27
  post-up route add -net 89.55.5.0/24 gw 89.55.4.157
  post-up route add -net 89.55.4.0/25 gw 89.55.4.156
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
  post-up route add -host 89.55.4.255 dev eth0
"""
(External) $ ifup -a
```

### CONFIGURAZIONE NATTING GW

Ricorda che l'ordine di inserimento è importante!

```bash
# SNAT on GW
(GW) $ iptables -t nat -A POSTROUTING -o eth0 -s 89.55.4.0/23 -j MASQUERADE
# Checking
(GW) $ iptables -t nat -nvL --line-numbers
# Saving
(GW) $ iptables-save > /etc/iptables/rules.v4
```

# CONFIGURAZIONE RETE AGGIUNTIVA

### CONFIGURAZIONI GIA' APPORTATE (*Punto 3.d*)

- **VEDI**: schema logico delle vlan con vlan aggiuntiva `VLAN 100` e host `M1`.
- **VEDI**: configurazione aggiuntiva della `VLAN 100` su `Sw1`.
- **VEDI**: configurazione aggiuntiva di `eth0.100` su `R1`.

### CONFIGURAZIONE M1 (*Punto 3.d*)

```bash
(M1) $ vim /etc/network/interfaces
"""
auto eth0

iface eth0 inet static
  address 10.10.0.1/24
  gateway 10.10.0.254
"""
(M1) $ ifup -a
```

### CONFIGURAZIONE NATTING R1 (*Punto 3.d*)

Ricorda che l'ordine di inserimento è importante!

```bash
# SNAT on R1
(R1) $ iptables -t nat -A POSTROUTING -o eth0.10 -s 10.10.0.0/24 -j MASQUERADE
(R1) $ iptables -t nat -A POSTROUTING -o eth0.30 -s 10.10.0.0/24 -j MASQUERADE
# Checking
(R1) $ iptables -t nat -nvL --line-numbers
# Saving
(R1) $ iptables-save > /etc/iptables/rules.v4
```

### CONFIGURAZIONE NATTING GW, R1 (*Punto 3.e_1*)

Ricorda che l'ordine di inserimento è importante!

```bash

# DNAT on GW
(GW) $ iptables -t nat -A PREROUTING -i eth0 -d 89.55.4.255 -p tcp --dport 80 -j DNAT --to-destination 89.55.4.157
(GW) $ iptables -t nat -A PREROUTING -i eth0 -d 89.55.4.255 -p tcp --dport 443 -j DNAT --to-destination 89.55.4.157

# DNAT on R1
(R1) $ iptables -t nat -A PREROUTING -i eth0.30 -d 89.55.4.157 -tcp --dport 80 -j DNAT --to-destination 10.10.0.1:8080
(R1) $ iptables -t nat -A PREROUTING -i eth0.30 -d 89.55.4.157 -tcp --dport 443 -j DNAT --to-destination 10.10.0.1:4433

# Checking
(GW/R1) $ iptables -t nat -nvL --line-numbers
# Saving
(GW/R1) $ iptables-save > /etc/iptables/rules.v4
```

### CONFIGURAZIONE FIREWALLING GW (*Punto 3.e_2*)

Ricorda che l'ordine di inserimento è importante!

```bash
# consentire il funzionamento dei servizi in esecuzione su M1 e raggiungibili all’indirizzo IP di R1
(GW) $ iptables -t filter -A FORWARD -o eth1.30 -i eth0 -d 89.55.4.157 -p tcp -m multiport --dport 80,443 -m state --state NEW,ESTABLISHED -j ACCEPT
#(GW) $ iptables -t filter -A FORWARD -i eth1.30 -o eth0 -s 89.55.4.157 -p tcp -m multiport --sport 80,443 -m state --state ESTABLISHED -j ACCEPT

# configurare regole di routing per bloccare tutto il traffico in entrata da Internet verso la rete aziendale
(GW) $ iptables -t filter -A FORWARD -i eth0 -j DROP

# Checking
(GW/R1/R2) $ iptables -t filter -nvL --line-numbers
# Saving
(GW/R1/R2) $ iptables-save > /etc/iptables/rules.v4
```

### CONFIGURAZIONE DHCP R1,M1 (*Punto 3.f*)

Deconfiguriamo M1

```bash
(M1) $ ifdown eth0
(M1) $ ifconfig eth0 0
(M1) $ vim /etc/network/interfaces
"""
#auto eth0
#
#iface eth0 inet static
#  address 10.10.0.1/24
#  gateway 10.10.0.254
"""
```

Configuriamo il DHCP su R1

```bash
(R1) $ vim /etc/dnsmasq.conf
"""
dhcp-range=set:lan100,10.10.0.100,10.10.0.200,4h
dhcp-option=tag:lan100,option:netmask,255.255.255.0
dhcp-option=tag:lan100,option:classless-static-route,0.0.0.0/0,10.10.0.254
dhcp-host=02:04:06:31:6e:c9,10.10.0.1
"""
(R1) $ systemctl start dnsmasq.service
```

Testiamo il funzionamento del server DHCP

```bash
(M1) $ ip addr show eth0 # no ip addr
(M1) $ systemctl start NetworkManager
(M1) $ ip addr show eth0 # 10.10.0.172
```
