# `RTT`

$$ EstimatedRTT(t) = (1 - x) \cdot EstimatedRTT(t−1) + x \cdot SampleRTT(t)  $$

###  Spiegazione dei termini:

1. $EstimatedRTT(t)$: il valore stimato di RTT al tempo $t$, ovvero il risultato della formula.

2. $SampleRTT(t)$: il valore misurato di RTT in un determinato momento $t$. Questo è calcolato osservando quanto tempo impiega un pacchetto a completare un viaggio di andata e ritorno.

3. $EstimatedRTT(t-1)$: il valore stimato di RTT al momento $t−1$, ovvero l'ultima stima calcolata.

4. $x$: un parametro di pesatura, spesso indicato come fattore di smoothing (ad esempio, $x$ potrebbe essere *0.125*). Determina quanto peso dare al nuovo campione rispetto alla stima precedente.

### La logica della formula:

La formula segue un **approccio esponenziale smoothed averaging**, che significa che combina la stima precedente ($EstimatedRTT(t−1)$) con il nuovo campione ($SampleRTT(t)$) per produrre un valore stimato più stabile e meno soggetto a variazioni improvvise.

- $(1−x)$: peso assegnato alla stima precedente.

- $x$: peso assegnato al nuovo campione.

### Esempio:

Supponiamo che:

- $EstimatedRTT(t−1) = 100 \text{ ms}$
- $SampleRTT(t) = 120 \text{ ms}$
- $x = 0.125$

Calcoliamo il nuovo $EstimatedRTT(t)$:

$$EstimatedRTT(t) = (1 - 0.125) \cdot 100 + 0.125 \cdot 120$$

$$EstimatedRTT(t) = 0.875 \cdot 100 + 0.125 \cdot 120$$

$$EstimatedRTT(t) = 87.5 + 15 = 102.5 \text{ ms}$$

Questo nuovo valore è una stima aggiornata che tiene conto del nuovo campione senza trascurare la storia precedente.

# `Scelta del Timeout`

La formula è usata per calcolare il **Timeout Interval**, ovvero il tempo massimo che il protocollo (ad esempio TCP) aspetta una risposta prima di considerare che un pacchetto sia perso e tentare una ritrasmissione.

$$ Timeout(t) = EstimatedRTT(t) + 4 * Deviation(t)$$

- $EstimatedRTT(t)$: il valore stimato del Round-Trip Time calcolato con la formula precedente.

- $Deviation(t)$: rappresenta una misura della variabilità (o deviazione) del SampleRTT rispetto all'EstimatedRTT.

- Il fattore $4 \cdot Deviation(t)$ aggiunge un margine di sicurezza per tener conto delle fluttuazioni nella rete, così da evitare timeout troppo brevi.

Questa formula garantisce che il timeout sia sufficientemente lungo per adattarsi a variazioni temporanee del traffico senza causare ritrasmissioni inutili.

# `Deviazione`

Questa formula calcola una **media pesata della deviazione**, stabilizzando il valore di $Deviation(t)$ nel tempo per evitare reazioni eccessive a variazioni sporadiche.

$$ Deviation(t) = (1 - x) \cdot Deviation(t−1) + x \cdot |SampleRTT(t) - EstimatedRTT(t)| $$

- $Deviation(t-1)$: la deviazione calcolata nel passo precedente.

- $|SampleRTT(t)-EstimatedRTT(t)|$: il valore assoluto della differenza tra il nuovo campione di RTT e la stima corrente, misura quanto il SampleRTT devia dalla stima precedente.

- $x$: il fattore di smoothing, che controlla quanto peso dare alla nuova deviazione rispetto alla precedente (es. $x = 0.125$).

Questa formula calcola una media pesata della deviazione, stabilizzando il valore di $Deviation(t)$ nel tempo per evitare reazioni eccessive a variazioni sporadiche.

### Esempio numerico:

Supponiamo:

- $EstimatedRTT(t)=100$,
- $Deviation(t-1)=10$,
- $SampleRTT(t)=120$,
- $x=0.125$.

Calcolo di $Deviation(t)$:

$$ Deviation(t) = (1 - 0.125) \cdot 10 + 0.125 \cdot |120 - 100| $$

$$ Deviation(t) = 0.875 \cdot 10 + 0.125 \cdot 20 $$

$$ Deviation(t) = 8.75 + 2.5 = 11.25 \text{ ms} $$

Calcolo di Timeout(t):

$$ Timeout(t) = 100 + 4 \cdot 11.25 $$

$$ Timeout(t) = 100 + 45 = 145 \text{ms} $$
