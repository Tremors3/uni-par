# CHECKPOINT 4

## Progettazione

- Progettazione Fisica

    ```
    ```

- Progettazione Logica

    ```bash
    # LANS RAPRESENTATION

    LAN1:   192.168.0.0/24
    DEF GW: 192.168.0.2

    LAN2:   192.168.1.0/24
    DEF GW: 192.168.1.3

    LAN3:   192.168.2.0/24
    DEF GW: 192.168.2.254
    GW LAn1,2: 192.168.2.253

    DEDICATED: 1.1.1.0/29

    # SOURCE NAT RAPRESENTATION

    SNAT
        ...
    
    # VLAN LOGIC RAPRESENTATION

    # <VLAN_NAME> (<VID>):
    #     <HOST>  <OLD_IFACE>  <NEW_IFACE>  <SWITCH.PORT>  <TYPE>
    
    VLAN1 (VID 10):
        H1                 s1.p1  ACCESS LINK
        R1  eth0  eth0.10  s1.p2  TRUNK
        R2  eth0  eth0.10  s1.p3  TRUNK

    VLAN2 (VID 20):
        R1  eth1  eth0.20  s1.p2  TRUNK
        R2  eth1  eth0.20  s1.p3  TRUNK
        R3  eth0  eth0.20  s1.p4  TRUNK

    VLAN3 (VID 30):
        H2                 s1.p5  ACCESS LINK
        R3  eth1  eth0.30  s1.p4  TRUNK
        R4  eth0  eth0.30  s1.p6  TRUNK
    
    VLAN4 (VID 100):
        S1                 s1.p7  TRUNK
        S2                 s2.p1  TRUNK
        R4        eth0.100 s1.p6  TRUNK
        H3                 s2.p2  ACCESS LINK
        H4                 s2.p2  ACCESS LINK

    ```

## Configurazione vlan negli switch

```bash
# S1 configuration file
"""
# CREAZIONE
vlan/create 10
vlan/create 20
vlan/create 30
vlan/create 100

# VLAN 1
port/setvlan 1 10
vlan/addport 10 2
vlan/addport 10 3

# VLAN 2
vlan/addport 20 2
vlan/addport 20 3
vlan/addport 20 4

# VLAN 3
port/setvlan 5 30
vlan/addport 30 4
vlan/addport 30 6

# VLAN 4
vlan/addport 100 7  # per S2
vlan/addport 100 6  # per R4
"""
```

```bash
# S2 configuration file
"""
# CREAZIONE
vlan/create 100

# VLAN 4
vlan/addport 100 1  # per S1
port/setvlan 2 100  # per H3
port/setvlan 3 100  # per H4
"""
```

## Configurazione di Routing dei dispositivi

### Configurazione Host `H1`

```bash
(H1) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 192.168.0.1/24
  gateway 192.168.0.2
"""
(H1) $ ifup eth0
```

### Configurazione Router `R1`

```bash
(R1) $ vim /etc/sysctl.conf
"""
net.ipv4.ip_forward=1
"""
(R1) $ sysctl -p
```

```bash
(R1) $ vim /etc/network/interfaces
"""
auto eth0.10 eth0.20

iface eth0.10 inet static
  address 192.168.0.2/24

iface eth0.20 inet static
  address 192.168.1.2/24
  gateway 192.168.1.254
"""
(R1) $ ifup -a
```

### Configurazione Router `R2`

```bash
(R2) $ vim /etc/sysctl.conf
"""
net.ipv4.ip_forward=1
"""
(R2) $ sysctl -p
```

```bash
(R2) $ vim /etc/network/interfaces
"""
auto eth0.10 eth0.20

iface eth0.10 inet static
  address 192.168.0.3/24

iface eth0.20 inet static
  address 192.168.1.3
  gateway 192.168.1.254
"""
(R2) $ ifup -a
```

### Configurazione Router `R3`

```bash
(R3) $ vim /etc/sysctl.conf
"""
net.ipv4.ip_forward=1
"""
(R3) $ sysctl -p
```

```bash
(R3) $ vim /etc/network/interfaces
"""
auto eth0.20 eth0.30

iface eth0.20 inet static
  address 192.168.1.254/24
  post-up route add -net 192.168.0.0/24 gw 192.168.1.3

iface eth0.30 inet static
  address 192.168.2.253/24
  gateway 192.168.2.254
"""
(R3) $ ifup -a
```

### Configurazione Host `H2`

```bash
(H2) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 192.168.2.1/24
  gateway 192.168.2.254
  # Aggregated
  post-up route add -net 192.168.0.0/23 gw 192.168.2.253
"""
(H2) $ ifup eth0
```

### Configurazione Router `R4`

```bash
(R4) $ vim /etc/sysctl.conf
"""
net.ipv4.ip_forward=1
"""
(R4) $ sysctl -p
```

```bash
(R4) $ vim /etc/network/interfaces
"""
auto eth0.30 eth0.100 eth1

iface eth0.30 inet static
  address 192.168.2.254/24
  # Aggregated
  post-up route add -net 192.168.0.0/23 gw 192.168.2.253

iface eth0.100 inet static
  address 10.0.0.1/32
  post-up route add -net 1.1.1.0/29 dev eth0.100

iface eth1 inet static
  address 1.1.1.1/32
  post-up route add -host 3.3.3.3 dev eth1
"""
(R4) $ ifup -a
```

### Configurazione Host `Ext`

```bash
(Ext) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 3.3.3.3/32
  post-up route add -host 1.1.1.1 dev eth0
  post-up route add -net 1.1.1.0/29 gw 1.1.1.1
"""
(Ext) $ ifup eth0
```

### Configurazione Host `H3`

```bash
(H3) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 1.1.1.3/32
  gateway 10.0.0.1
  post-up route add -host 10.0.0.1 dev eth0
"""
(H3) $ ifup eth0
```

### Configurazione Host `H4`

```bash
(H3) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 1.1.1.4/32
  gateway 10.0.0.1
  post-up route add -host 10.0.0.1 dev eth0
"""
(H3) $ ifup eth0
```

## Configurazione Policy

### Source natting

Rimozione vecchie regole:

```bash
# Visualizza regole da eliminare
(R4) $ iptables -t nat -vnL POSTROUTING --line-numbers
# Rimozione delle regole
(R4) $ iptables -t nat -D POSTROUTING 1
(R4) $ iptables -t nat -D POSTROUTING 1
```

Definizione delle nuove regole di snat:

```bash
# LAN 1
(R4) $ iptables -t nat -A POSTROUTING -o eth1 -s 192.168.0.0/24 -j SNAT --to-source 1.1.1.2
(R4) $ iptables -t nat -A POSTROUTING -o eth0.100 -s 192.168.0.0/24 -j SNAT --to-source 1.1.1.2
# LAN 2
(R4) $ iptables -t nat -A POSTROUTING -o eth0.100 -s 192.168.1.0/24 -d 1.1.1.3 -j SNAT --to-source 1.1.1.5
(R4) $ iptables -t nat -A POSTROUTING -o eth0.100 -s 192.168.1.0/24 -d 1.1.1.4 -j SNAT --to-source 1.1.1.5
```

### Destination natting

Definizione delle nuove regole di dnat:

```bash
(R4) $ iptables -t nat -A PREROUTING -i eth1 -d 1.1.1.3 -p tcp --dport 2222 -j DNAT --to-destination 1.1.1.3:22
(R4) $ iptables -t nat -A PREROUTING -i eth1 -d 1.1.1.4 -p tcp --dport 2222 -j DNAT --to-destination 1.1.1.4:22
```

### Firewalling

Definizione delle nuove regole di dnat:

```bash
(R4) $ iptables -t filter -nvL --line-numbers

# Selezione policy di DROP per FORWARD del router
(R4) $ iptables -t filter -P FORWARD DROP

# Aggiunta delle regole che consentono la raggiungibilità di servizi HTTP[s] (porte TCP 80 e 443) su H3
(R4) $ iptables -t filter -A FORWARD -o eth0.100 -d 1.1.1.3 -p tcp -m multiport --dport 80,443 -m state --state NEW,ESTABLISHED -j ACCEPT
(R4) $ iptables -t filter -A FORWARD -i eth0.100 -s 1.1.1.3 -p tcp -m multiport --sport 80,443 -m state --state ESTABLISHED -j ACCEPT

# Aggiunta delle regole che consentono la raggiungibilità di DNS (porte UDP 53) su H4
(R4) $ iptables -t filter -A FORWARD -o eth0.100 -d 1.1.1.4 -p tcp --dport 53 -m state --state NEW,ESTABLISHED -j ACCEPT
(R4) $ iptables -t filter -A FORWARD -i eth0.100 -s 1.1.1.4 -p tcp --sport 53 -m state --state ESTABLISHED -j ACCEPT

# Le precedenti regole consentono di già ad Lan1 e Lan2 di comunicare con H3 ed H4 (SNAT) con i protocolli e le porte stabilite!
# Ma mancano le regole che consentano la raggiungibilità dei servizi SSH su H1 ed H2 su porte pubbliche "alte" a scelta.
(R4) $ iptables -t filter -A FORWARD -d 192.168.0.1 -o eth0.30 -p tcp --dport 22 -m state --state NEW,ESTABLISHED -j ACCEPT # Non Funge
(R4) $ iptables -t filter -A FORWARD -s 192.168.0.1 -i eth0.30 -p tcp --sport 22 -m state --state ESTABLISHED -j ACCEPT     # Non Funge
(R4) $ iptables -t filter -A FORWARD -d 192.168.2.1 -o eth0.30 -p tcp --dport 22 -m state --state NEW,ESTABLISHED -j ACCEPT # Non Funge
(R4) $ iptables -t filter -A FORWARD -s 192.168.2.1 -i eth0.30 -p tcp --sport 22 -m state --state ESTABLISHED -j ACCEPT     # Non Funge

# Aggiunta delle regole che consentono traffico ICMP di tipo ‘too big’ relativo a richieste da Lan1 e Lan2.
(R4) $ iptables -t filter -A FORWARD -s 192.168.0.0/24 -p icmp --icmp-type fragmentation-needed -j ACCEPT # Non Funge
(R4) $ iptables -t filter -A FORWARD -s 192.168.2.0/24 -p icmp --icmp-type fragmentation-needed -j ACCEPT # Non Funge
```

###  Salvataggio persistente delle configurazioni

Dumpiamo le configurazioni correnti all'interno del file opportuno.

```bash
(R4) $ iptables-save > /etc/iptables/rules.v4
```