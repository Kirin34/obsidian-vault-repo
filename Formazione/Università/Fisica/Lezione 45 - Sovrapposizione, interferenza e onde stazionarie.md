## Principio di sovrapposizione

In un mezzo lineare, la perturbazione risultante è la somma delle perturbazioni:

$$
y(x,t)=\sum_i y_i(x,t)
$$

Il principio deriva dalla linearità dell'equazione delle onde ed è valido nel regime di piccole deformazioni. Si sommano gli spostamenti, tenendo conto del loro segno.

## Interferenza di onde coerenti

Due onde sono coerenti se hanno la stessa frequenza e una differenza di fase costante. Per due onde di uguale ampiezza, direzione e verso:

$$
y_1=A\sin(kx-\omega t),\qquad
y_2=A\sin(kx-\omega t+\Delta\phi)
$$

Usando $\sin\alpha+\sin\beta=2\sin[(\alpha+\beta)/2]\cos[(\alpha-\beta)/2]$:

$$
y=2A\cos\frac{\Delta\phi}{2}\,
\sin\left(kx-\omega t+\frac{\Delta\phi}{2}\right)
$$

L'ampiezza risultante è:

$$
A_{\mathrm{ris}}=2A\left|\cos\frac{\Delta\phi}{2}\right|
$$

| Interferenza | Differenza di fase | Ampiezza |
| --- | --- | --- |
| Completamente costruttiva | $\Delta\phi=2m\pi$ | $2A$ |
| Completamente distruttiva | $\Delta\phi=(2m+1)\pi$ | $0$ |
| Intermedia | Altri valori | Fra $0$ e $2A$ |

Qui $m$ è intero. Con ampiezze diverse, il minimo è $|A_1-A_2|$: la cancellazione totale richiede ampiezze uguali.

## Battimenti

Due oscillazioni di frequenze vicine producono un'oscillazione rapida con ampiezza modulata lentamente. In un punto fissato:

$$
y(t)=2A\cos\left(\frac{\omega_1-\omega_2}{2}t\right)
\cos\left(\frac{\omega_1+\omega_2}{2}t\right)
$$

La frequenza dei battimenti, cioè delle ripetizioni dei massimi di ampiezza, è:

$$
f_b=|f_1-f_2|
$$

Per esempio, due toni a $440$ e $442$ Hz producono $2$ battimenti al secondo.

## Onde stazionarie

La sovrapposizione di due onde uguali che viaggiano in versi opposti può produrre:

$$
y=A\sin(kx-\omega t)+A\sin(kx+\omega t)
=2A\sin(kx)\cos(\omega t)
$$

La dipendenza spaziale e temporale è separata: il profilo non avanza. Ogni punto oscilla con la stessa frequenza, ma con ampiezza dipendente dalla posizione:

$$
A(x)=2A|\sin(kx)|
$$

| Punti | Condizione | Posizione |
| --- | --- | --- |
| Nodi, sempre fermi | $\sin(kx)=0$ | $x=m\lambda/2$ |
| Ventri, ampiezza massima $2A$ | $|\sin(kx)|=1$ | $x=(2m+1)\lambda/4$ |

Nodi consecutivi distano $\lambda/2$; nodo e ventre adiacenti distano $\lambda/4$. Un'onda stazionaria ideale formata da onde opposte di uguale ampiezza ha flusso energetico medio netto nullo.

## Corda vincolata ai due estremi

Se la corda è lunga $L$, entrambi gli estremi devono essere nodi. Sono ammesse soltanto le lunghezze d'onda:

$$
L=n\frac{\lambda_n}{2},\qquad
\lambda_n=\frac{2L}{n},\qquad n=1,2,3,\ldots
$$

Le frequenze proprie sono:

$$
f_n=\frac{nv}{2L}=\frac{n}{2L}\sqrt{\frac{\tau}{\mu}}
$$

$n=1$ è la fondamentale; le successive sono armoniche superiori. Aumentare la tensione aumenta le frequenze; aumentare lunghezza o densità lineare le riduce.

## Analisi di Fourier

Un segnale periodico sufficientemente regolare può essere scomposto in una fondamentale e nelle sue armoniche:

$$
y(t)=\frac{a_0}{2}+\sum_{n=1}^{\infty}
\left[a_n\cos(n\omega_0t)+b_n\sin(n\omega_0t)\right]
$$

$\omega_0=2\pi/T$. I coefficienti determinano quanto contribuisce ogni armonica. Questo permette di descrivere segnali complessi mediante oscillazioni sinusoidali semplici.

## Esercizio svolto

**Traccia.** Una fune lunga $40$ cm e di densità lineare $0.5$ g/m è tesa da un peso di massa $2$ kg. Vibra nella fondamentale, con estremi fissi. Trovare la frequenza.

**Soluzione.** Convertire $L=0.40$ m e $\mu=5.0\cdot10^{-4}$ kg/m.

$$
\tau=mg=19.62\,\mathrm N,\qquad
v=\sqrt{\frac{19.62}{5.0\cdot10^{-4}}}\simeq198.1\,\mathrm{m/s}
$$

$$
\lambda_1=2L=0.80\,\mathrm m,\qquad
f_1=\frac{v}{2L}\simeq247.6\,\mathrm{Hz}
$$

## Domande di ripasso

1. **Cosa si somma nella sovrapposizione?** Le perturbazioni locali.
2. **Quando si ha cancellazione totale?** Con onde di uguale ampiezza in opposizione di fase.
3. **Come si formano le onde stazionarie?** Sovrapponendo onde uguali che viaggiano in versi opposti.
4. **Quali lunghezze d'onda sono ammesse con estremi fissi?** $\lambda_n=2L/n$.

Fonte: `INIG17_2417a_45.pdf`.
