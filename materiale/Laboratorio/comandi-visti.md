```bash

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

### HOSTNAME

$ hostname name                 # Setta temporaneamente l'hostname della macchina
vim /etc/hostname               # Apre il file di settaggio hostname
# FILE
"""
name
"""

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

### RISOLUZIONE HOST DELLA RETE

$ vim /etc/hosts                # Apre il file degli HOST
# FILE
"""
127.0.0.1 localhost
192.168.1.1 h1
192.168.1.2 h2
"""

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

### IMPOSTARE INTERFACCIA DI RETE

$ vim /etc/network/interfaces   # Apre il file di settaggio permanente delle interfacce
# CONFIGURAZIONE HOST
"""
auto eth0
iface eth0 inet static
  address 192.168.1.1
"""
# CONFIGURAZIONE BRIDGE
"""
auto br0 eth0 eth1 eth2
iface br0 inet static
    bridge_ports eth0 eth1 eth2
    address {0.0.0.0, <ip-address>} # uno dei due
iface eth0 inet static
    Address 0.0.0.0
iface eth1 inet static
    Address 0.0.0.0
iface eth2 inet static
    Address 0.0.0.0
"""

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

### IMPOSTAZIONE DI UN BRIDGE

$ brctl addbr nomebridge        # Creazione di un bridge
$ brctl addif nomebridge interfaccia # Aggiunta di un'interfaccia già esistente al bridge
$ brctl show [nomebridge]       # Visualizzazione dei bridge attualmente configurati
$ brctl showmacs nomebridge     # La lista degli indirizzi MAC conosciuti dal bridge

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

### VISUALIZZARE INFORMAZIONI SWITCH

VDE$ help                          # mostra tutti i comandi disponibili.
VDE$ hash                          # visualizza la tabella di instradamento.
VDE$ hash/showinfo                 # mostra informazioni dettagliate sulla tabella.
VDE$ hash/setsize                  # imposta la dimensione della tabella.
VDE$ hash/setexpire N              # modifica il tempo di vita (TTL) delle entry nella tabella.

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

### ATTIVARE DISATTIVARE INTERFACCIA

$ ifdown iface                  # disattiva l'interfaccia
$ ifup iface                    # attiva l'interfaccia
$ ifdown -a                     # agisce su tutte le interfaccie $ configurate
$ ifup -a                       # agisce su tutte le interfaccie configurate

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

### RIAVVIARE SERVIZIO DI RETE

$ systemctl restart networking  # Riavvio del deamon che si occupa di gestire la rete

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

### COMANDO IFCONFIG

ifconfig <iface> {up,down}
ifconfig <iface> <ip-address> {up, down}

$ ifconfig                      # Vedere tutte le configurazioni
$ ifconfig eth0                 # Vedere l'attuale configurazione

$ ifconfig eth0 192.168.0.1/24  # Impostare un indirizzo ip temporaneo ad intercaccia

$ ifconfig eth0 0               # Rimuovere l'assegnazione di un indirizzo ip

$ ifconfig eth0 up              # Attuvare l'interfaccia eth0 (fisicamente)
$ ifconfig eth0 down            # Disattivare l'interfaccia eth0 (fisicamente)

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

### COMANDO IP

ip addr show [dev <name>]
ip addr {add,change,replace} dev <iface> <ip-address>

$ ip addr show eth0             # Mostra le informazioni di livello Internet dell'interfaccia specificata
$ ip link show eth0             # Mostra le informazioni di livello H2N dell'interfaccia specificata

$ ip -json link show eth0       # Mostra l'output del comando ip in formato json
$ ip -json link show eth0 | jq  # Formatta il json per una visualizzazione grafica
$ ip -br link show eth0         # Mostra l'output in maniera più sintetica

$ ip addr flush dev <iface>     # Per rimuovere l'assegnazione di un indirizzo ad un'interfaccia
$ ip addr del <address> dev <iface> # Cancellazione di un solo indirizzo nel caso di indirizzi multipli

$ ip neigh                      # Mostra informazioni riguardo alla tabella arp
$ ip neigh help                 # Informazioni sul comando ip neigh per la tabella arp

$ man ip
$ man ip-link

### OTHERS

$ ip route get <ipaddress>      # Mostra informazioni riguardo il MTU dopo aver ricevuto un ICMP Packet Too Big

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

### NETWORK MANAGER

$ systemctl enable --now NetworkManager # Abilitare il deamon di NetworkManager

$ nmcli connection modify Wired Connection 1 \
    ipv4.method manual ipv4.address 192.168.0.1/24

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

### COMANDO ARP

$ arp                           # Mostra informazioni riguardo alla tabella arp
$ arp -n                        # 

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

### COMANDO PING

$ ping 192.168.1.100            # 
$ ping -s                       # indicare la dimensione del payload di ICMP
$ ping -m                       # modificare i flags di default per la frammentazione.
$ ping -M do -s 1000 <ipaddress> # Specifica di non reinviare il pacchetto originale frammentato nel caso si ottenga un ICMP Packet Too Big; invia un pacchetto di dimensione 1000 bytes

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

### COMANDO ARPING

$ arping -i eth0 192.168.1.254  # 
$ arping -0 -B -i eth0          # 
$ arping -0i eth0 192.168.1.1   # Non utilizziamo più l'opzione -B perchè specifichiamo l'indirizzo IP da risolvere

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

### TCPDUMP

$ tcpdump                       # Vedere informazioni sui pacchetti che escono ed entrano
$ tcpdump -i <interface>        # Vedere informazioni sui pacchetti che escono ed entrano da una interfaccia specifica
$ tcpdump -ni <interface>       # -n: Non converte gli indirizzi (IP, di porta...) in nomi
$ tcpdump -eni <interface>      # -e: Utilizza algo:secret per decifrare i pacchetti IPsec
$ tcpdump -qni <interface>      # -q utile visualizzare sintetico pacchetti IP
$ tcpdump -ni <interface> arp   # Stampa solo informazioni sui pacchetti ARP
$ tcpdump -qni <interface> icmp # Stampa solo informazioni sui pacchetti ICMP

# Alcune opzioni:
    -q # Quick output. Print less protocol information
    -c # Termina dopo aver ricevuto count pacchetti
    -e # Visualizza gli header a livello DATA LINK
    -E # Utilizza algo:secret per decifrare i pacchetti IPsec
    -i # Rimane in ascolto sull’interfaccia di rete indicata
    -n # Non converte gli indirizzi (IP, di porta...) in nomi
    -r # Legge i pacchetti dal file file
    -X # Visualizza i pacchetti in formato hex e ascii

# Le expression consistono in una o più primitive precedute da “qualificatori”:
#    type → host, net, port  # Esempio: ‘host 155.185.54.156’, ‘port 22’, ecc.
#    dir → src, dst, src or dst # Esempio: ‘src 155.185.54.156’
#    proto → ether, fddi, tr, ip, ip6, arp, rarp, decnet, tcp, udp
# Esempio: ‘tcp port 21‘, ‘arp net 155.185.54’

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

### ROUTER - ROUTING

$ sysctl net.ipv4.ip_forward        # visualizzare l'impostazione di ip forwaring
$ sysctl -w net.ipv4.ip_forward=1   # abilitare l'ip forwarding temporaneamente
$ sysctl -w net.ipv4.ip_forward=0   # disabilitare l'ip forwarding temporaneamente
$ vim /etc/sysctl.conf              # abilitare permanentemente l'ip forwarding
"""
net.ipv4.ip_forward=1
"""
$ vim /etc/sysctl.conf              # disabilita i reindirizzamenti sicuri (non verrà accettato quindi nessuno tipo di rendirizzamento)
"""
net.ipv4.conf.all.secure_redirects=0
"""
$ sysctl -p /etc/sysctl.conf        # caricare le configurazioni

### TABELLA DI ROUTING

$ route -n                          # visualizzare tabella di routing
$ /sbin/route -n                    # visualizzare tabella di routing
$ ip route show                     # visualizzare tabella di routing

$ route add -host <target> gw <gwaddr>  # Routing verso un host
$ route add -net <target> gw <gwaddr>   # Routing verso una subnet
$ route add default gw <gwaddr>         # Impostazione del default gateway

### GATEWAY DI DEFAULT

$ gateway                           # impostare il default gateway

### CONFIGURAZIONE INTERFACCE

$ vim /etc/network/interfaces       # file configurazione di interfacce
"""                                
iface eth0 inet static
    address 192.168.1.1
    netmask 255.255.255.0
    gateway 192.168.1.254
    post-up route add -net 192.168.2.0 \
        netmask 255.255.255.0 gw 192.168.1.253
""" # post-up direttiva per eseguire comandi in seguito all'attivazione dell'interfaccia

### ESEMPI
$ route add default gw 192.168.1.254
$ route add -net 192.168.2.0/24 gw 192.168.1.254
$ route add -host 192.168.2.1 gw 192.168.1.254

# Notare come in alcuni casi specificare la netmask è necessario mentre in altri no.

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

### CONFIGURAZIONE ALIAS

$ vim /etc/network/interfaces
"""...

auto <physif> <physif>:<A>

iface <physif> inet static
    address <ip_address>
    netmask <netmask>

iface <physif>:<A> inet static
    address <ip_address>
    netmask <netmask>
"""

# L'alias non crea una nuova interfaccia virtuale ma permette di associare più indirizzi IP alla stessa interfaccia fisica.

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

### CONFIGURAZIONE VLAN TEMPORANEA

$ ip link add link <physif> <virtif> type vlan id <N>   # Creazione dell'interfaccia VLAN
    
$ ip link set dev <physif> up         # Attivazione dell'interfaccia fisica
$ ip link set dev <virtif> up         # Attivazione dell'interfaccia virtuale

# Attenzione: attivare l'interfaccia fisica prima delle interfacce virtuali

$ ip -d link show dev <virtif>      # Visualizzazione del VID
$ ip link del <virtif>              # Rimozione

### CONFIGURAZIONE VLAN PERMANETE

$ vim /etc/network/interfaces
"""
auto <physif>.<N>
iface <physif>.<N> inet static
  address <ip_address>
  netmask <netmask>
  gateway <ip_addr_gateway>
"""

### CONFIGURAZIONE VLAN SU SWITCH

VDE$ vlan/create <vlan_number>      # Creazione di due VLAN sugli switch
VDE$ port/setvlan <port_number> <vlan_number>   # Impostare la VLAN per ogni porta a cui è collegato un host
VDE$ vlan/addport <vlan_number> <port_number>   # Aggiungere la porta collegata all'altro switch alla VLAN

# NB: differenza fra port/setvlan e vlan/addport? Impostano rispettivamente VLAN untagged e tagged

VDE$ vlan/allprint     # Stampa le informazioni riguardo alle VLAN su tutte le porte

VDE$ hash/print         # Mostra la correlazione MAC - VLAN - PortNumber 

### CONFIGURAZIONE PERSISTENTE PER UNO SWITCH

# Per rendere le configurazioni dei dispositivi persistenti in Marionnet, puoi salvare le impostazioni direttamente nei file di configurazione dei rispettivi switch: Switch → Startup configuration → Edit

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

#### TRANSPORT LAYER

# Monitoraggio del traffico UDP sul server
(server) $ tcpdump -nni <interface> udp and host <host_ip>
# Monitoraggio del traffico TCP sul server
(server) $ tcpdump -nni <interface> tcp and host <host_ip>

# Invio di un pacchetto UDP dal client al server
(client) $ nc -un <host_ip> <port>
# Instaurazione di una connessione TCP tra client e server
(client) $ nc -tn <host_ip> <port>

# NetCat in ascolto UDP su una determinata porta
$ nc -ulp <port>
# NetCat in ascolto TCP su una determinata porta
$ nc -tlp <port>

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

#### NAT

## VISUALIZZAZIONE

# Visualizzazione regole di nat
$ iptables -t nat [-v] [-n] -L [<chain>]  [--line-numbers]
# Miglior comando per visualizzare
$ iptables -t nat -nvL --line-number

## ELIMINAZIONE

# Eliminazione di una regola
iptables -t nat -D <chain> <rule_number>
# Eliminazione della prima regola di postrouting
iptables -t nat -D POSTROUTING 1

## AGGIUNTA

# SNAT

# Appende una regola alla lista
iptables -t nat -A POSTROUTING -o <output_iface> -j <action>
# Aggiunta di una regola di snat
iptables -t nat -A POSTROUTING -o eth1 -j SNAT --to-source 1.2.3.4

# Aggiunta di una regola di snat con acquisizione...
# ... dinamica dell'ip dell'interfaccia del router
iptables -t nat -A POSTROUTING -o <output_iface> -j MASQUERADE

# Aggiunta di una regola di snat con specifica...
# ... del range di indirizzi al quale applicarla 
iptables -t nat -A POSTROUTING -o <output_iface> -s <private-ip> -j <action>

# DNAT

# Appende una regola alla lista
iptables -t nat -A PREROUTING -j DNAT -i <iface> -d <public_ip> --to-destination <private_ip>
# Aggiunta di una regola dnat
iptables -t nat -A PREROUTING -j DNAT -i eth1 -d 1.2.3.4 --to-destination 192.168.1.30

# DNAT & PAT

# Aggiunta di una regola dnat con pat
iptables -t nat -A PREROUTING -j DNAT -i <iface> -d <public_ip> -p <protocol> --dport <port> --to-destination <private_ip:port>
# Aggiunta di una regola dnat con pat esempio
iptables -t nat -A PREROUTING -j DNAT -i eth1 -d 1.2.3.4 -p tcp --destination-port 8000 --to-destination 192.168.1.30:80

## ESEMPI DI COMANDI EFFETTIVAMENTE UTILIZZATI

# Visualizzare
$ iptables -t nat -nvL --line-number
# Aggiungi regola snat
$ iptables -t nat -A POSTROUTING -o eth1 -s 192.168.1.0/24 -j SNAT --to-source 1.1.1.1
# Aggiungi regola snat con MASQUERADE
$ iptables -t nat -A POSTROUTING -o eth1 -s 192.168.1.0/24 -j MASQUERADE
# Aggiungi regola dnat
$ iptables -t nat -A PREROUTING -i eth1 -d 2.2.2.2 -p tcp -j DNAT --to-destination 192.168.1.1
# Aggiungi regola dnat con pat
$ iptables -t nat -A PREROUTING -i eth1 -d 1.1.1.2 -p tcp --dport 2222 -j DNAT --to-destination 192.168.1.1:22

#### FIREWALL

## VISUALIZZAZIONE

# Visualizzazione regole di filtering
iptables [-t filter] [-v] [-n] -L [<chain>] [--line-numbers]
# Miglior modo per visualizzare
iptables -vnL --line-numbers

## ELIMINAZIONE

# Eliminazione di una regola
iptables [-t filter] -D <chain> <rule_number>
# Eliminazione della prima regola di input
iptables -D INPUT 1

## POLICY

# Impostazione di una policy
iptables -P <chain> <TARGET>
# Policy di accettazione implicita
iptables -P INPUT ACCEPT
# Policy di negazione implicita
iptables -P INPUT DROP

## AGGIUNTA

# Aggiunga di una eccezione
iptables -A <chain>
    -i <input-interface>
    -o <output-interface>
    -s <source-ip/network>
    -d <destination-ip/network>
    -p {udp,tcp} --dport <destination-port> --sport <source-port>
    -m state --state <states>

##  ESEMPI DI COMANDI EFFETTIVAMENTE UTILIZZATI

# Esempi su un host
$ iptables -A INPUT  -i eth0 -p tcp --dport 80 -d 155.185.255.10 -m state --state NEW,ESTABLISHED -j ACCEPT
$ iptables -A OUTPUT -o eth0 -p tcp --sport 80 -s 155.185.255.10 -m state --state ESTABLISHED -j ACCEPT
# Esempi su un altro host
$ iptables -A INPUT  -i eth0 --sport 80 -s 155.185.255.10 -d 155.185.255.1 -m state --state ESTABLISHED -j ACCEPT
$ iptables -A OUTPUT -o eth0 --dport 80 -d 155.185.255.10 -s 155.185.255.1 -m state --state NEW,ESTABLISHED -j ACCEPT
# Esempi su un router
$ iptables -A FORWARD -o eth0 -i eth1 -p tcp --dport 80 -d 155.185.255.10 -m state --state NEW,ESTABLISHED -j ACCEPT
$ iptables -A FORWARD -i eth0 -o eth1 -p tcp --sport 80 -s 155.185.255.10 -m state --state ESTABLISHED -j ACCEPT
# Esempi su un router
$ iptables -A INPUT -p tcp --dport 22 -m state --state NEW,ESTABLISHED -j ACCEPT
$ iptables -A OUTPUT -p tcp --sport 22 -m state --state ESTABLISHED -j ACCEPT
# Esempi su un host con filtraggio icmp
$ iptables -A INPUT -p icmp --icmp-type echo-request -i eth0 -d 155.185.255.10 -s 155.185.255.0/24 -m state --state NEW,ESTABLISHED -j ACCEPT
$ iptables -A OUTPUT -p icmp --icmp-type echo-reply -o eth0 -s 155.185.255.10 -d 155.185.255.0/24 -m state --state ESTABLISHED -j ACCEPT

## FILTRAGGIO

# Per protocolli ICMP  
... -p icmp --icmp-type <typetype> ...
# Per protocolli ICMP inserendo il codice
... -p icmp --icmp-type <type>[/code] ...

## RICERCA INFORMAZIONI

# Ricerca informazioni iptables con icmp
iptables -p icmp -h

#### SALVATAGGIO CONFIGURAZIONE PERMANENTE

# Dumpiamo le configurazioni correnti all'interno del file opportuno.
$ iptables-save > /etc/iptables/rules.v4

# Controlliamo che il servizio che si occupa di fare il restore delle configurazioni salvate nel file sia attivo.
$ systemctl status netfilter-persistent

# Ricarica a runtime le regole persistenti
$ netfilter-persistent reload

# Il servizio `netfilter-persistent` (package: **iptables-persistent**) viene configurato per caricare le regole salvate nei file */etc/iptables/rules.v4* (per iptables) e */etc/iptables/rules.v6* (per ip6tables) all'avvio.

#### ALTRI COMANDI CHE POTREBBERO RIVELARSI UTILI

# Mostrami tutti i processi server (-l) e tcp (-t), senza tradurre la porta (-n):
$ ss -lt
$ ss -lt -n

# Fermare un processo in esecuzione
$ sysctl stop ssh

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

#### DNS

# LOOKUP
$ dig +short www.unimore.it
>> unimore-dip.cineca.it.
>> portalidrupal-prod-5.cineca.it.
>> 130.186.7.245

# REVERSE LOOKUP
$ dig +short -x 155.185.72.30
>> wifi-72-dhcprange-72-30.wifi.unimo.it.

# Files
FILE: /etc/hosts
FILE: /etc/nsswitch.conf
FILE: /etc/resolv.conf

#  Comando con output verboso
$ dig www.unimore.it
"""
;; ANSWER SECTION:
www.unimore.it.                 300     IN      CNAME   unimore-dip.cineca.it.
unimore-dip.cineca.it.          268     IN      CNAME   portalidrupal-prod-5.cineca.it.
portalidrupal-prod-5.cineca.it. 268     IN      A       130.186.7.245

;; AUTHORITY SECTION:
    cineca.it.      132     IN      NS      a1-58.akam.net.
    cineca.it.      132     IN      NS      dns.cineca.com.     ;; <--- Quello di Cineca
    cineca.it.      132     IN      NS      a5-65.akam.net.
    cineca.it.      132     IN      NS      a26-67.akam.net.
    cineca.it.      132     IN      NS      a20-65.akam.net.
    cineca.it.      132     IN      NS      dns.cineca.it.
    cineca.it.      132     IN      NS      a3-64.akam.net.
    cineca.it.      132     IN      NS      a22-66.akam.net.
"""

# Stampa del Resource Record (RR) TEXT
$ dig +short TXT unimore.it
"""
'v=spf1 ip4:31.193.131.169 include:_spf.google.com include:_spf.cineca.it include:spf.protection.outlook.com ~all'
'google-site-verification=DVv27fQrjomSf7XU-1wgqM_wMELhTC7WltNw99XFxnY'
'google-site-verification=T65CgAivsVq3dpNuhDG6i2pz5TRq0K6zBBmTIRTVouA'
'ZOOM_verify_IddTnFk7QlevsJ0caG1ERA'
"""

# TRACING
$ dig +trace www.fim.unimore.it

# Altri comandi
$ dig SOA nsl.nimo.it
$ dig +short MX unimore.it
$ dig +short AAAA google.it

# LOCAL_NAME_SERVER: Possiamo trovarlo nel file: 
$ systemd-resolve --status
>> Link <number> (<iface>)
>>     DNS Servers: <ip_1> <ip_2>

#### WHOIS

# Tool che consente di verificare alcune informazioni associate ad nomi di dominio. Si tratta di databaes pubblici.

#Tramite tool:
$ whois 
#Tramite sito web:
https://who.is/

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

#### DHCP

# File di configurazione
(dhcp) $ vim /etc/dnsmasq.conf
"""
# Settaggio del range
dhcp-range=set:lan1,192.168.0.100,192.168.0.200,4h

# Settaggio della netmask
dhcp-option=tag:lan1,option:netmask,255.255.255.0

# Settaggio del gateway di defaulty tramite regola statica (NON UTILIZZATA)
#dhcp-option=tag:lan1,option:router,192.168.0.254

# Settaggio delle regole classless
dhcp-option=tag:lan1,option:classless-static-route,0.0.0.0/0,192.168.0.254,192.168.1.0/24,192.168.0.253

# Specifica del server dns locale
dhcp-option=option:dns-server,192.168.0.252

# Host Bindato Staticamente
dhcp-host=02:04:06:c3:73:c3,192.168.0.10
"""

# Configurazione host/router dhcp relay
(relay) $ vim /etc/dnsmasq.conf
"""
# DHCP RELAY
dhcp-relay=192.168.1.254,192.168.0.252
"""

# Controlliamo che la sintassi del file sia corretta
(dhcp) $ dnsmasq --test

# Avviamo il servizio dnsmasq
(dhcp) $ systemctl start dnsmasq.service

# Controlliamo che il servizio sia aperto sulla porta 67
(dhcp) $ ss -unpl

# Avvio del client dhcp gestito da NetworkManager
(h2) $ systemctl start NetworkManager

# Controllo, tramite journalctl, lo scambio di pacchetti
(h2) $ journalctl -xeu NetworkManager

# %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% #

```