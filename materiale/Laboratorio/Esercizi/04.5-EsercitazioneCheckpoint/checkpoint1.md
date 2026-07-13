# CHECKPOINT 1

## Progettazione

- Progettazione Fisica

    ```
    ```

- Progettazione Logica

    ```
    LAN1:   192.168.0.0/24
    DEF GW: 192.168.0.2

    LAN2: 192.168.1.0/24
    DEF GW: 192.168.1.3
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
auto eth0 eth1

iface eth0 inet static
  address 192.168.0.2/24

iface eth1 inet static
  address 192.168.1.2/24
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
auto eth0 eth1

iface eth0 inet static
  address 192.168.0.3/24

iface eth1 inet static
  address 192.168.1.3
"""
(R2) $ ifup -a
```

### Configurazione Router `R3`

```bash
(R3) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 192.168.1.254/24
  gateway 192.168.1.3
"""
(R3) $ ifup -a
```