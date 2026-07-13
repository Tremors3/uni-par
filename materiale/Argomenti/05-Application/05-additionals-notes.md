# DNS

## `1. NON BIUNIVOCITA'`

L'obiettivo del sistema DNS (Domain Name System) è creare una corrispondenza tra indirizzi IP e hostname. Questa relazione non è necessariamente biunivoca: un hostname può essere associato a più indirizzi IP, così come un singolo indirizzo IP può essere associato a più hostname.

## `2. FQDN (Fully Qualified Domain Name)`

La suddivisione in diverse label riflette l'architettura gerarchica del sistema DNS.

Un FQDN è un identificatore completo che consente di individuare un host univocamente all'interno di Internet.

Esso è composto da almeno due label e rappresenta il nome di dominio completo, includendo tutte le informazioni necessarie per risalire alla sua posizione all'interno della struttura DNS.

## `3. Struttura di un Fully Qualified Domain Name (FQDN)`

Un **FQDN** come `sun3.dii.ing.unimore.it` è costituito da diverse label, ciascuna delle quali ha un ruolo specifico nella gerarchia del sistema DNS.

### 1. TLD (Top-Level Domain)

Label: `it`
Il **Top-Level Domain** (TLD) è l'ultima parte di un FQDN e rappresenta la categoria o il dominio di primo livello.

- **Country Code (CC)**: Nel caso di `it`, indica che il TLD è gestito dall'Italia. I TLD di tipo **CC** sono assegnati a specifiche nazioni, e le organizzazioni che li amministrano operano all'interno del paese designato.
    - In alcuni contesti, il TLD può effettivamente rappresentare la nazione, ma in altri può assumere significati diversi.

- **TLD generici**: Esistono anche TLD che non sono legati a nazioni ma indicano il tipo di servizio associato al dominio, come `.com` (per attività commerciali) o `.org` (per organizzazioni no-profit).

- **TLD personalizzati**: Negli ultimi anni, è stato possibile registrare TLD personalizzati, come `.google`. Tuttavia, il costo di registrazione è elevato, intorno ai 200.000 dollari annui.

- **Ruolo**: Il TLD fornisce indicazioni utili, tra cui:
    
    1. **Gestione**: Chi gestisce il TLD (es. un'organizzazione nazionale).
    
    2. **Tipologia**: La categoria del nome (es. `.com` per entità commerciali, `.org` per organizzazioni no-profit).
    
- **Nota sui TLD poco comuni**: I "siti pirata" tendono a utilizzare TLD generici per eludere i controlli specifici di alcune nazioni.

### 2. SLD (Second-Level Domain)

Label: `unimore`
Il `Second-Level Domain` (SLD) è la parte immediatamente a sinistra del TLD.

- **Significato**: Identifica chi gestisce il dominio, in questo caso l'Università di Modena e Reggio Emilia.

- **Ruolo**: L'SLD rappresenta l'identità principale del dominio.

### 3. Altre Label (sotto il SLD)

Label: `dii.ing`
Le label al di sotto del SLD sono gestite dall'organizzazione proprietaria del dominio (in questo caso, l'Università).

- **Uso**: Queste label possono essere organizzate per creare ulteriori livelli di suddivisione, rappresentando strutture interne, reparti, servizi o altre necessità.

- **Flessibilità**: L'organizzazione ha completa libertà nel definire e gestire queste label.

### 4. Hostname

Label: `sun3`
La prima parte di un FQDN identifica l'**hostname**, ovvero il nome specifico dell'host all'interno del dominio.

- **Esempio**: In `sun3.dii.ing.unimore.it`, l'hostname è `sun3`, che rappresenta un particolare server situato sotto il dominio `dii.ing.unimore.it`.

- **Ruolo**: L'hostname individua univocamente un dispositivo o un servizio all'interno del dominio.

## `4. DISTRIBUZIONE e REPLICAZION dei DNS SERVER`

Quando un hostname ha più indirizzi IP associati, i client solitamente scelgono il primo IP restituito dal DNS. Questo approccio è utile per bilanciare il carico tra server, distribuendo le richieste in base all'ordine degli IP e alla posizione geografica del client.

### Replicazione 1
DNS avanzati possono implementare policy complesse, considerando il carico dei server e la posizione del client, per decidere quale server risponderà alla richiesta.

### Replicazione 2
Servizi con alto traffico, come Netflix, usano più server per gestire il carico elevato. Al contrario, sistemi con minor traffico, come Unimore, non necessitano di replicazione.

## `5. DNS ALIAS`

Il DNS può gestire alias tramite il meccanismo dei record CNAME (Canonical Name). Quando si esegue la risoluzione di un hostname, come con il comando dig, è possibile che vengano restituiti altri hostname associati. Esempio:

```bash
$ dig +short www.unimore.it
>> unimore-dip.cineca.it.
>> portalidrupal-prod-5.cineca.it.
>> 130.186.7.245
```

In questo caso:
- `www.unimore.it` e `unimore-dip.cineca.it` sono alias (**CNAME**) che puntano all'hostname reale.
- `portalidrupal-prod-5.cineca.it` è il nome effettivo della macchina (**hostname originario**).
- L'indirizzo IP (**130.186.7.245**) è associato all'hostname reale, usato per la comunicazione finale.

## `6. Nota di laboratorio - File /etc/hosts`

### Risoluzione HN-IP

In passato, tutte le corrispondenze tra hostname (HN) e indirizzi IP erano memorizzate in un file centralizzato: /etc/hosts.

1. **Ricerca prioritaria nel file `/etc/hosts`**:
    
    Quando si cerca la risoluzione di un hostname, il sistema verifica prima il file `/etc/hosts`. Se non trova corrispondenze, invia una richiesta al DNS. Questo vale anche per comandi come `dig`.

2. **Limiti del file `/etc/hosts`**:

    - Ogni modifica deve essere replicata manualmente su tutti gli host della rete.
    
    - Questo è inefficiente per reti grandi, motivo per cui si usano DNS centralizzati.

    - Tuttavia, il file è utile nello sviluppo web, per esempio per associare facilmente un hostname personalizzato (es. **mysite.local**) a un server locale sulla macchina (**localhost**).

### Dove è definita la catena di ricerca?

La catena di ricerca (es. prima `/etc/hosts`, **poi DNS**) è specificata nel file `/etc/nsswitch.conf`, nella riga che inizia con hosts:.

## `7. Organizzazione Gerarchica del DNS`

I nomi di dominio nel DNS sono organizzati in una struttura gerarchica rappresentata come un albero.

### Radice (Root)

Ogni dominio ha una radice comune, rappresentata da **un punto** (`.`) **finale**. Esempio rigoroso:
```bash
portalidrupal-prod-5.cineca.it.
                              ^ notare il punto
```
La radice è gestita da **Root Nameservers**, responsabili di fornire informazioni sui **TLD** (es. **.it, .com, .uk**).

### Gerarchia e Deleghe

- Ogni nodo dell’albero può essere gestito da **uno o più Nameserver**, responsabili dei nomi direttamente sottostanti.
- I principali livelli dell’albero includono:
    1. **Root Nameservers**: gestiscono i TLD.
    2. **TLD Nameservers**: gestiscono i domini di secondo livello (SLD).
    3. **SLD Nameservers**: gestiti da organizzazioni, responsabili dei nomi sotto di essi.
- Il protocollo DNS consente di "navigare" questa gerarchia tramite richieste iterative o ricorsive, delegando la gestione da un server al successivo.

### Root Nameservers

- Una rete globale di root nameservers garantisce affidabilità tramite replicazione geografica.

- Ogni root nameserver è associato a una lettera (es. A, B, C). Mappa globale disponibile su **root-servers.org**.

### Zone e Domini

Una zona è l’insieme di nomi gestiti da un particolare Nameserver o gruppo di Nameservers. Una zona può includere più livelli dell’albero, ma non gestisce altre zone che ha delegato.

### Esempio di Unimore

```bash
root
 | \
 v  v
it  uk ...
 |
 v
unimore___________________ ...
|  |       \    \        |
|  v        v    v       |
| fim____  dsi  dief ... |
| |  |  |                |
| |  v  |                |
| | www |                |
| +-----+                |
+------------------------+
```

Zona di `unimore` gestisce i domini:
- `fim.unimore.it`.
- `dsi.unimore.it`.
- `dief.unimore.it`.

Zona di `fim` gestisce:
- `www.fim.unimore.it`.

Questo dimostra come una zona possa coprire più livelli dell’albero, ma delegare la gestione di sottozone a Nameserver specifici.

## 8. `(RR) RESOURCE RECORD`

Un **Resource Record** (**RR**) rappresenta un dato specifico gestito dal DNS, utilizzato per fornire informazioni su host, domini e zone. I RR sono classificati in base al tipo di informazione che contengono. Di seguito sono elencati i principali RR da ricordare, con esempi e spiegazioni pratiche basate sull'output del comando `dig`.

### Tipi di Resource Record Importanti

### 1. Record A (Address Record)

- Associa un hostname a un indirizzo IPv4. Struttura:
    ```bash
    <hostname> <TTL> IN A <IPv4_address>
    ```
    #### Esempio:
    ```
    $ dig +short www.unimore.it
    >> 130.186.7.245
    ```

### 2. Record CNAME (Canonical Name)
- Associa un hostname a un altro hostname (alias). Utilizzato per creare alias e gestire la ridirezione verso il nome canonico. Struttura:
    ```bash
    <alias_hostname> <TTL> IN CNAME <canonical_hostname>
    ```
    #### Esempio:
    ```bash
    """
    ;; ANSWER SECTION:
    www.unimore.it.     300     IN CNAME unimore-dip.cineca.it.
    unimore-dip.cineca.it. 268 IN CNAME portalidrupal-prod-5.cineca.it.
    portalidrupal-prod-5.cineca.it. 268 IN A 130.186.7.245
    """
    ```

### 3. Record NS (Name Server)
- Indica i nameserver autorizzati per una zona. Struttura:

    ```bash
    <domain> <TTL> IN NS <nameserver>
    ```
    #### Esempio:
    ```bash
    $ dig +short NS unimore.it
    ns1.unimo.it.
    ns1.garr.net.
    ns2.unimo.it.
    ```

### 4. Record SOA (Start of Authority)
- Contiene informazioni di gestione della zona, come il server primario, la mail di contatto, e altri parametri. Struttura:
    ```bash
    <zone> <TTL> IN SOA <primary_ns> <email> <serial> <refresh> <retry> <expire> <minimum>
    ```
    #### Esempio:
    ```bash
    $ dig SOA ns1.unimo.it
    ```

### 5. Record MX (Mail Exchange)
- Specifica i server di posta per un dominio. Struttura:
    ```bash
    <domain> <TTL> IN MX <priority> <mail_server>
    ```
    #### Esempio:
    ```bash
    $ dig +short MX unimore.it
    10 mail.unimore.it.
    ```

### 6. Record PTR (Pointer Record)
- Utilizzato per la risoluzione inversa (IP → hostname). Struttura:
    ```bash
    <reversed_IP>.in-addr.arpa. <TTL> IN PTR <hostname>
    ```
    #### Esempio:
    ```bash
    $ dig -x 130.186.7.245
    ```
    - Il dominio `.arpa` e il sottodominio `in-addr` vengono utilizzati per gestire questa risoluzione.
    - Gli indirizzi IP sono scritti in ordine inverso rispetto alla loro gerarchia.

### 7. Record AAAA (IPv6 Address Record)
- Identico al record "A" ma per indirizzi IPv6. Struttura:
    ```bash
    <hostname> <TTL> IN AAAA <IPv6_address>
    ```
    #### Esempio:
    ```bash
    $ dig +short AAAA google.it
    ```

### 8. Record TXT (Text Record)
- Contiene testo arbitrario o informazioni associate a protocolli specifici (es. SPF, verifiche). Struttura:
    ```bash
    <hostname> <TTL> IN TXT "<text>"
    ```
    #### Esempio:
    ```bash
    $ dig +short TXT unimore.it
    "v=spf1 ip4:31.193.131.169 include:_spf.google.com ~all"
    "google-site-verification=DVv27fQrjomSf7XU..."
    ```

I Resource Record descritti sopra rappresentano la base del funzionamento del DNS e, di conseguenza, di Internet. Capire come funzionano è essenziale per diagnosticare problemi di rete, configurare servizi e comprendere l'architettura delle reti moderne.

## `9. ALCUNI CODICI del DNS`

- **CD (Controllo Disabilitato)**: indica che un resolver consapevole della sicurezza dovrebbe disabilitare la convalida della firma (cioè, non controllare i record DNSSEC)

- **AD (Dati Autentici)**: indica che il resolver ritiene che le risposte siano autentiche, ovvero validate da DNSSEC

- **TC Troncamento** (troncato a causa della lunghezza maggiore di quella consentita sul canale di trasmissione)

- **RD Richiesta di Ricorsione**

- **RA Ricorsione Disponibile**

## `10. TEORIA HTTP NON SCRITTA`