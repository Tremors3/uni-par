# RETE AZIENDALE SEMPLICE - todo

```
RETE AZIENDALE: 1.1.1.0/24

LAN1: 1.1.1.0/25
    H1:         1.1.1.1
    R1 (eth0):  1.1.1.126
LAN2: 1.1.1.128/26
    R1 (eth1): 1.1.1.129
    R2 (eth0): 1.1.1.190
INTERNET: 
    R2 (eth1):  1.1.1.254/32
    Ext:        2.2.2.2/32
```

Configurazione host 1:

```
(h1) $ ifconfig eth0 1.1.1.1/25
(h1) $ route add default gw 1.1.1.126
```

Quando c'è Internet dovremo inserire una regola di default agli host della "stab" per indicare qual'è il router di default. In questo caso non mi serve inserire LAN2 perchè tanto la richiesta verrà inviata all router di default che in questo caso è quello giusto. E' meglio non specificare il default gateway in reti isolate che non hanno accesso ad Internet.

Configurazione router 1:

```
(r1) $ ifconfig eth0 1.1.1.126/25
(r1) $ ifconfig eth1 1.1.1.129/26
(r1) $ sysctl net.ipv4.ip_forward=1
(r1) $ route add default gw 1.1.1.190
```

Configurazione router 2:

```
(r2) $ ifconfig eth0 1.1.1.190/26
(r2) $ ifconfig eth1 1.1.1.254/32
(r1) $ sysctl net.ipv4.ip_forward=1
(r2) $ route add -net 1.1.1.0/25 gw 1.1.1.129
(r2) $ route add -host 2.2.2.2 dev eth1
```

Configurazione host 3:

```
(h3) $ ifconfig eth0 2.2.2.2/32
(h3) $ route add -host 1.1.1.254 dev eth0
```

Il tipo di configurazione con la "nuvoletta" in realtà non simula internet, serve solo un modo semplice per indicar eche li ci sarebbe internet per non complicare le cose. Infatti gli host collegati "alla nuvoletta" in realtà comunicano a livello H2N; è come se fossero all'interno della stessa LAN. Cosa diversissima dal vero internet.

**DOMANDA**: Come potremmo adesso permettere agli ipotetici host dietro all gateway Ext3 di comunicare con la nostra "stab"?. Nel mondo reale impostare come default di "Ext" il gateway di "router2" sarebbe sbagliato. Dobbiamo invece fare:

```
(ext) $ route add -net 1.1.1.127/26 gw 1.1.1.254
```

In realtà dall'esterno della "rete aziendale" che abbiamo appena creato possiamo invece:

```
(ext) $ route add -net 1.1.1.0/24 gw 1.1.1.254
```

Dall'esterno della rete universitaria/aziendale non sappiamo come quella rete "stab" sia suddivisa, noi sappiamo solo che per accedere a quella rete dobbiamo apssare per "quel" router. Quindi possiamo semplificare le reti inserendo la regola di sopra e togliendo quelle superflue precedentemente aggiunte:

```
(ext) $ route del -net 1.1.1.127/26
(ext) $ route del -net 1.1.1.0/25
```

**DOMANDA**: Se da fuori la rete aziendale 1.1.1.0/24 provo a pingare l'indirizzo 1.1.1.250 che appartiene alla rete 1.1.1.0/24 ma non fa parte di una sottorete preparata dall'azienda.

```
(ext) $ ping 1.1.1.250
>> host unreachable
```

Possiamo quindi specificare una regola speciale "negata" che indica la sottorete i quali indirizzi non sono ancora allocati. 

```
      24
 LAN1
  25      25
       LAN2 
        26   26   <-- rimasta vuota
```

```
(ext) $ route add -net 1.1.1.192/26 reject
```

Specificando la precedente regola il router2 esso scarta le richieste sull'host appartenente ad una sottorete non ancora 

```
(ext) $ ping 1.1.1.250
```

In questo caso il router2 dopo aver ... la richiesta ICMP invia esplicitamente un pacchetto a "ext" che ci dice che l'host 1.1.1.250 non è raggiungibile. In questo caso otteniamo un "Host Unreachable..." di Ping ma non perchè non otteniamo una risposta dopo un timeout; notiamo infatti che il messaggio Host Unreachable su "ext" arriva istantaneamente, non dopo un delay. Questo è perchè il router2 invia uno speciale pacchetto ICMP che indica a "ext" che l'host non è raggiungibile.

Da Internet non ci interessa come sia suddivisa la rete aziendale specifica; ci interessa soltanto il netid generale per raggiungerla.