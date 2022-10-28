# heatlossjs - ITA

## Definizioni

### Gradigiorno

I "gradigiorno" sono una strana unità di misura derivante dalla moltiplicazione di una differenza di temperatura (in gradi centigradi o Kelvin) e un giorno, quindi potrebbero scriversi "°G", anche se in genere si indicano con "GG" ("DD" in inglese, per "degreedays"); tale differenza di temperatura è quella tra l'ambiente da riscaldare e l'ambiente esterno, considerando come "temperatura standard" dell'ambiente da riscaldare quella di 20°C; quindi, se all'esterno dell'ambiente ci sono 12°C, i "gradigiorno" per quel giorno saranno (20-12)*1 = 8.

Sommando i gradigiorno di tutti i giorni dell'anno in cui la temperatura è inferiore ai 20°C si ottengono i "gradigiorno annuali di riscaldamento" ("annual heating degreedays").

Questi valori sono tabulati, per l'Italia, nel [decreto 412 del 1993](https://www.gazzettaufficiale.it/eli/id/1993/10/14/093G0451/sg), e sono riportati in questi due file: [Link 1](https://github.com/jumpjack/heatlossjsITA/blob/master/degreedays-IT.js) (per programmatori), [Link 2](https://github.com/jumpjack/heatlossjsITA/blob/master/degreedays-IT.tsv) (per consultazione).

### Trasmittanza ("U-value")

Questo valore indica la propensione di un muro a trasmettere il calore; si misura  in $\frac{W}{m^2K}$

**Esempio**

Una parete ha:
 - Trasmittanza = U = 2  W/m2K
 - Superficie = A = 10 m2
 - Differenza di temperatura tra i due ambienti = DeltaT = 15 K  (temperatura esterna = 5°C)

Risultato: attraverso questa parete verranno trasmessi e dispersi **300W** (= 2 * 10 * 15).

Questa cifra indica, supponendo che la temperatura esterna resti costante, che:
 - per mantenere costante a 20°C la temperatura della stanza, bisogna costantemente applicare 300W di riscaldamento
 - per mantenere la stanza a 20°C costanti per 24 ore si consumeranno 24*300 = 7200 Wh = 7.2 kWh

La differenza di temperatura tra i due ambienti si può paragonare alla differenza di tensione tra due punti di un circuito; in tal caso, la trasmittanza si può paragonare all'inverso della resistenza; quindi, così come la corrente attraverso un conduttore di resistenza R con applicato un potenziale V si può scrivere:

$I = V\frac{1}{R}$ 

allo stesso si può scrivere la potenza termica che passa attraverso un muro con trasmittanza U e applicata una differenza di temperatura T come:

$P = TU$

Dove P risulterà essere la **potenza trasmessa per metro quadro**, che in questo esempio risulta pari a 30 W/m2.


