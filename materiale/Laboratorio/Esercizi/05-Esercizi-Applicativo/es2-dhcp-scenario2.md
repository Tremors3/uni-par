# DHCP - SCENARIO 2

## Progettazione

- Progettazione Fisica

    ```
    ```

- Progettazione Logica

    ```bash
    LAN1:  192.168.0.0/24
    LAN2:  192.168.1.0/24

    dhcp:  192.168.0.252/24
    
    g12: 
        eth0= 192.168.0.253/24, 
        eth1= 192.168.1.254/24
    gw: 
        eth0= 192.168.0.254/24, 
        eth1= 1.1.1.1/32
    
    ext:  2.2.2.2/32

    # Scenario 1

    DHCP
        h11: dhcp, dinamico
        h21: dhcp, 192.168.0.10
        h2:  dhcp, dinamico
    ```

## Configurazione e settaggio regole di routing dei dispositivi

### Configurazione Host `h11`

```bash
"""
LA CONFIGURAZIONE SARA' DINAMICA (DHCP)
"""
```

### Configurazione Host `h21`

```bash
"""
LA CONFIGURAZIONE SARA' DINAMICA (DHCP)
"""
```

### Configurazione Host `h2`

```bash
"""
LA CONFIGURAZIONE SARA' DINAMICA (DHCP)
"""
```

### Configurazione Host `dhcp`

```bash
(dhcp) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 192.168.0.252/24
  gateway 192.168.0.254
  post-up route add -net 192.168.1.0/24 gw 192.168.0.253
"""
(dhcp) $ ifup eth0
```

### Configurazione Router `g12`

```bash
(g12) $ vim /etc/sysctl.conf
"""
net.ipv4.ip_forward=1
"""
(g12) $ sysctl -p
```

```bash
(g12) $ vim /etc/network/interfaces
"""
auto eth0 eth1

iface eth0 inet static
  address 192.168.0.253/24
  gateway 192.168.0.254

iface eth1 inet static
  address 192.168.1.254
"""
(g12) $ ifup -a
```

### Configurazione Router `gw`

```bash
(gw) $ vim /etc/sysctl.conf
"""
net.ipv4.ip_forward=1
"""
(gw) $ sysctl -p
```

```bash
(gw) $ vim /etc/network/interfaces
"""
auto eth0 eth1

iface eth0 inet static
  address 192.168.0.254/24
  post-up route add -net 192.168.1.0/24 gw 192.168.0.253

iface eth1 inet static
  address 1.1.1.1/32
  post-up route add -host 2.2.2.2 dev eth1
"""
(gw) $ ifup -a
```

### Configurazione Host `ext`

```bash
(ext) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 2.2.2.2/32
  post-up route add -host 1.1.1.1 dev eth0
"""
(h2) $ ifup eth0
```

## Configurazione dei routers applicando le regole di NAT

### Configurazione di SNAT per Router `gw`

```bash
(gw) $ iptables -t nat -A POSTROUTING -o eth1 -s 192.168.0.0/23 -j MASQUERADE
(gw) $ iptables-save > /etc/iptables/rules.v4
```

## Configurazione del server dhcp

### Ottenimento MAC Address dell'Host `h21`

```bash
(h21) $ ifconfig eth0
"""
02:04:06:3c:73:3c
"""
```

### Configurazione Host `dhcp`

```bash
(dhcp) $ vim /etc/dnsmasq.conf
"""
# LAN 1
dhcp-range=set:lan1,192.168.0.100,192.168.0.200,4h
dhcp-option=tag:lan1,option:netmask,255.255.255.0
dhcp-option=tag:lan1,option:classless-static-route,0.0.0.0/0,192.168.0.254,192.168.1.0/24,192.168.0.253
dhcp-host=02:04:06:c3:73:c3,192.168.0.10

# LAN 2
dhcp-range=set:lan2,192.168.1.50,192.168.1.100,8h
dhcp-option=tag:lan2,option:netmask,255.255.255.0
dhcp-option=tag:lan2,option:classless-static-route,0.0.0.0/0,192.168.1.254,192.168.0.0/24,192.168.1.254
"""
# Controlliamo che la sintassi del file sia corretta
(dhcp) $ dnsmasq --test
# Avviamo il servizio dnsmasq
(dhcp) $ systemctl start dnsmasq.service
# Controlliamo che il servizio sia aperto sulla porta 67
(dhcp) $ ss -unpl
```

### Configurazione del DHCP-Relay sul router `g12`

```bash
(g12) $ vim /etc/dnsmasq.conf
"""
# DHCP RELAY
dhcp-relay=192.168.1.254,192.168.0.252
"""
# Controlliamo che la sintassi del file sia corretta
(g12) $ dnsmasq --test
# Avviamo il servizio dnsmasq
(g12) $ systemctl start dnsmasq.servicee
# Controlliamo che il servizio sia aperto sulla porta 67
(g12) $ ss -unpl
```

### Avvio del Client DHCP tramite NetworkManager sull'Host `h2`

```bash
# Avvio del client dhcp gestito da NetworkManager
(h2) $ systemctl start NetworkManager
# Controllo di avvenuta assegnazione degli indirizzi IP e delle rotte
(h2) $ ifconfig eth0
(h2) $ route -n
# Controllo di lo scambio di pacchetti durante l'assegnazione tramite journalctl
(h2) $ journalctl -xeu NetworkManager
```