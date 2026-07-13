# CHECKPOINT 3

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

    # SOURCE NAT RAPRESENTATION

    SNAT
        1° Rule on R4 to LAN 1,2 of 192.168.0.0/23 type MASQUERADE
        2° Rule on R4 to LAN 3   of 192.168.2.0/24 type MASQUERADE
    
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

    ```

## Configurazione vlan nello switch

```bash
# S1 configuration file
"""
# CREAZIONE
vlan/create 10
vlan/create 20
vlan/create 30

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
auto eth0.30 eth1

iface eth0.30 inet static
  address 192.168.2.254/24
  # Aggregated
  post-up route add -net 192.168.0.0/23 gw 192.168.2.253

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
"""
(Ext) $ ifup eth0
```

## Configurazione di Natting dei dispositivi

### Configurazione Natting Router `R4`

```bash
# LAN 1,2
(R4) $ iptables -t nat -A POSTROUTING -o eth1 -s 192.168.0.0/23 -j MASQUERADE
# LAN 3
(R4) $ iptables -t nat -A POSTROUTING -o eth1 -s 192.168.2.0/24 -j MASQUERADE
```

Utilizzato una /23 ed una /24 così da effettuare natting sulle sole sottoreti interessate.
Se avessimo utilizzato una sola /22, allora questa avrebbe effettuato traduzioni anche sulla sottorete 192.168.3.0/24.
La soluzione sarebbe stata la seguente, funzionante ma un po' più generica:

```bash
(R4) $ iptables -t nat -A POSTROUTING -o eth1 -s 192.168.0.0/22 -j MASQUERADE
```

###  Salvataggio persistente delle configurazioni

Dumpiamo le configurazioni correnti all'interno del file opportuno.

```bash
(R4) $ iptables-save > /etc/iptables/rules.v4
```