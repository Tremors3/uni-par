# Trubleshooting

Se qualcosa non funziona NON CONTROLLARE (SUBITO) IL FILE DI CONFIGURAZIONE DELLE INTERFACCE MA UTILIZZARE I COMANDI OPPORTUNI PER VERIFICARE LO STATO ATTUALE DEL SISTEMA:

Solo dopo aver verificato qual'è lo stato attuale del sistema andiamo a cercare cosa è stato a causare l'errore.

### Trubleshooting configurazione temporanea

**configurazione temporanea**: verifichiamo se la nostra configurazione introduce dei conflitti utilizzando i comandi di configurazione temporanea.

### Trubleshooting configurazione permanente

1. ifup → ERRORE
2. controllare la configurazione dell'iterfaccia
   - se l'interfaccia è parzialmente configurata, è probabile che non riusciremo a disattivarla utilizzando ifdown:
3. deconfigurare l'interfaccia (rimuovere gli indirizzi assegnati)
4. ifdown (o disattivare interfaccia con altro comando)
5. correzione configurazione
6. ifup

## Riavvio del servizio di rete

```bash
$ systemctl restart networking
```

Durante il riavvio, il sistema eseguirà tutte le operazioni svolte durante la fase di boot del sistema, inclusa la lettura dei file di configurazione.

Se ci sono degli errori nei file di configurazione, potremmo ottenere un 
sistema inconsistente anche dopo il riavvio dei serivizi!