# Esercitazione semplice comprendente due VLAN gestite tramite due Switch

## Progettazione

- Progettazione Fisica

    ```
    LAN1: 192.168.1.0/24
    LAN2: 192.168.2.0/24
    LAN3: 192.168.3.0/24

       192.168.3.1         switch1
       +---+ eth0 (trunk) +-------+              +---+
    h1 |___| --------- p1 |  ===  | p2 --------- |___| h2
      /_____\ eth0        +-------+        eth0 /_____\
       192.168.1.1           p3            192.168.2.1
                             |
                             |
                             |
                             p3
       +---+              +-------+              +---+
    h3 |___| --------- p1 |  ===  | p2 --------- |___| h4
      /_____\ eth0        +-------+        eth0 /_____\
       192.168.1.2        switch2  p4      192.168.2.2
                                     \
                                      \          +---+
                                       +-------- |___| h5
                                           eth0 /_____\
                                           192.168.3.2
    ```

- Progettazione Logica

    ```
    CONFIGURAZIONE VLAN

        VLAN1 (VID 10): 192.168.1.0/24
            H1 <----> eth0    <----> switch-1 port 1 (access-link)
            H3 <----> eth0    <----> switch-2 port 1 (access-link)
        
        VLAN2 (VID 20): 192.168.2.0/24
            H2 <----> eth0    <----> switch-1 port 2 (access-link)
            H4 <----> eth0    <----> switch-2 port 2 (access-link)
    
        VLAN3 (VID 30): 192.168.3.0/24
            H5 <----> eth0    <----> switch-2 port 4 (access-link)
            H1 <----> eth0.30 <----> switch-1 port 1 (trunk)
    
        SWITCH CONNECTION
            S1 <----> VLAN1 & VLAN2 & VLAN3 <----> port 3 (trunk)
            S2 <----> VLAN1 & VLAN2 & VLAN3 <----> port 3 (trunk)
    ```

## Configurazioni rimaste invariate rispetto all'esercizio precedente

### Configurazione Host `h2`

```bash
(h2) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 192.168.2.1/24
"""
(h2) $ ifup -a
```

### Configurazione Host `h3`

```bash
(h3) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 192.168.1.2/24
"""
(h3) $ ifup -a
```

### Configurazione Host `h4`

```bash
(h4) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 192.168.2.2/24
"""
(h4) $ ifup -a
```

## Configurazioni nuove e modificate

### Configurazione Host `h1`

```bash
(h1) $ vim /etc/network/interfaces
"""
auto eth0 eth0.30
iface eth0 inet static
  address 192.168.1.1/24

iface eth0.30 inet static
  address 192.168.3.1/24
"""
(h1) $ ifup -a
```

### Configurazione Host `h5`

```bash
(h5) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 192.168.3.2/24
"""
(h4) $ ifup -a
```

### Configurazione Switch `s1`

```bash
# Creazione delle due VLAN
(switch) VDE$ vlan/create 10
(switch) VDE$ vlan/create 20
(switch) VDE$ vlan/create 30

# Configurazione porte per gli host (access-link)
(switch) VDE$ port/setvlan 1 10
(switch) VDE$ port/setvlan 2 20

# Configurazione porte per gli host (trunk)
(switch) VDE$ vlan/addport 30 1 # (h1)

# Configurazione porte per far comunicare i due switch (trunk)
(switch) VDE$ vlan/addport 10 3
(switch) VDE$ vlan/addport 20 3
(switch) VDE$ vlan/addport 30 3

```

### Configurazione Switch `s2`

```bash
# Creazione delle due VLAN
(switch) VDE$ vlan/create 10
(switch) VDE$ vlan/create 20
(switch) VDE$ vlan/create 30

# Configurazione porte per gli host (access-link)
(switch) VDE$ port/setvlan 1 10
(switch) VDE$ port/setvlan 2 20
(switch) VDE$ port/setvlan 4 30 # (h5)

# Configurazione porte per far comunicare i due switch (trunk)
(switch) VDE$ vlan/addport 10 3
(switch) VDE$ vlan/addport 20 3
(switch) VDE$ vlan/addport 30 3
```

Per rendere le configurazioni dei dispositivi persistenti in **Marionnet**, puoi salvare le impostazioni direttamente nei file di configurazione dei rispettivi switch.

- **Switch → Startup configuration → Edit**