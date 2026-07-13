# Esercitazione semplice comprendente due VLAN gestite tramite due Switch

## Progettazione

- Progettazione Fisica

    ```
    LAN1: 192.168.1.0/24
    LAN2: 192.168.2.0/24
                           switch1
       +---+              +-------+              +---+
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
       192.168.1.2         switch2         192.168.2.2
    ```

- Progettazione Logica

    ```
    CNFIGURAZIONE VLAN

        VLAN1 (VID 10): 192.168.1.0/24
            H1 <----> eth0 <----> switch-1 port 1 (access-link)
            H3 <----> eth0 <----> switch-2 port 1 (access-link)
        
        VLAN2 (VID 20): 192.168.2.0/24
            H2 <----> eth0 <----> switch-1 port 2 (access-link)
            H4 <----> eth0 <----> switch-2 port 2 (access-link)
    
        SWITCH CONNECTION
            S1 <----> VLAN1 & VLAN2 <----> port 3 (trunk)
            S2 <----> VLAN1 & VLAN2 <----> port 3 (trunk)
    ```

## Configurazione

### Configurazione Host `h1`

```bash
```bash
(h1) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 192.168.1.1/24
"""
(h1) $ ifup -a
```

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

### Configurazione Switch `s1`

```bash
# Creazione delle due VLAN
(switch) VDE$ vlan/create 10
(switch) VDE$ vlan/create 20

# Configurazione porte per gli host (access-link)
(switch) VDE$ port/setvlan 1 10
(switch) VDE$ port/setvlan 2 20

# Configurazione porte per far comunicare i due switch (trunk)
(switch) VDE$ vlan/addport 10 3
(switch) VDE$ vlan/addport 20 3
```

### Configurazione Switch `s2`

```bash
# Creazione delle due VLAN
(switch) VDE$ vlan/create 10
(switch) VDE$ vlan/create 20

# Configurazione porte per gli host (access-link)
(switch) VDE$ port/setvlan 1 10
(switch) VDE$ port/setvlan 2 20

# Configurazione porte per far comunicare i due switch (trunk)
(switch) VDE$ vlan/addport 10 3
(switch) VDE$ vlan/addport 20 3
```

Per rendere le configurazioni dei dispositivi persistenti in **Marionnet**, puoi salvare le impostazioni direttamente nei file di configurazione dei rispettivi switch.

- **Switch → Startup configuration → Edit**