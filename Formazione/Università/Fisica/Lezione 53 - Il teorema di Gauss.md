---
title: "Lezione 53 - Il teorema di Gauss"
lezione: 53
materia: Fisica
argomento: Elettrostatica
tags:
  - fisica
  - elettrostatica
  - teorema-di-gauss
  - maxwell
---

# Lezione 53 – Il teorema di Gauss

> [!info] Collegamenti
> [[Lezione 51 - Il campo elettrico]] · [[Lezione 52 - Interazione tra cariche e campo elettrico]]
>
> Fonte: dispense eCampus, lezione 53, 24 pagine, sessioni 0–3.

## 1. Obiettivo della lezione

Il teorema di Gauss permette di collegare il **flusso del campo elettrico attraverso una superficie chiusa** alla carica contenuta al suo interno. È particolarmente utile per ricavare il campo elettrico quando la distribuzione di carica presenta una simmetria cilindrica, piana o sferica. La formulazione locale costituisce la prima equazione di Maxwell.

## 2. Flusso del campo elettrostatico (p. 3)

Consideriamo un elemento di superficie $dS$ con versore normale $\hat n$. Il flusso elementare è il prodotto scalare:

$$
d\Phi=\vec E\cdot\hat n\,dS=E\cos\theta\,dS
$$

Dove $\theta$ è l'angolo tra il campo e la **normale**, non tra il campo e la superficie. Per una superficie chiusa la normale è orientata verso l'esterno.

Integrando su tutta la superficie:

$$
\Phi_S(\vec E)=\int_S\vec E\cdot\hat n\,dS
$$

Per una superficie piana di area $S$ immersa in un campo uniforme:

$$\Phi=ES\cos\theta$$

| Orientamento | Angolo con la normale | Flusso |
|---|---|---|
| Campo uscente perpendicolare alla superficie | $0^\circ$ | $+ES$ |
| Campo tangente alla superficie | $90^\circ$ | $0$ |
| Campo entrante perpendicolare alla superficie | $180^\circ$ | $-ES$ |

Il flusso è una grandezza scalare con unità di misura $\mathrm{N\,m^2/C}$.

> [!tip] Interpretazione geometrica
> La figura a p. 3 mostra il campo inclinato rispetto alla normale: solo la componente normale contribuisce al flusso.

## 3. Teorema di Gauss (p. 4)

> [!important] Enunciato da ricordare
> Nel vuoto, il flusso del campo elettrico attraverso una qualsiasi superficie chiusa è uguale alla somma algebrica delle cariche interne divisa per la permittività elettrica del vuoto.

$$\boxed{\oint_S\vec E\cdot\hat n\,dS=\frac{Q_{\mathrm{int}}}{\varepsilon_0}}$$

- $S$: superficie chiusa (superficie gaussiana).
- $Q_{\mathrm{int}}$: carica totale interna, con segno.
- $\varepsilon_0\simeq8.854\times10^{-12}\ \mathrm{C^2/(N\,m^2)}$: permittività del vuoto.

Se la carica è distribuita continuamente nel volume $V$:

$$Q_{\mathrm{int}}=\int_V\rho\,dV$$

$$\oint_S\vec E\cdot\hat n\,dS=\frac{1}{\varepsilon_0}\int_V\rho\,dV$$

> [!warning] Flusso nullo non significa campo nullo
> Le cariche esterne possono generare un campo non nullo sulla superficie, ma il loro contributo al flusso totale è zero. Anche cariche interne opposte che si compensano danno flusso nullo senza necessariamente annullare il campo.

## 4. Dimostrazione del teorema (pp. 5–8)

### 4.1 Una carica puntiforme interna

Sia $Q$ una carica interna a una superficie chiusa arbitraria. Indichiamo con $r$ la distanza tra la carica e l'elemento $dS$ e con $\hat r$ il versore radiale uscente dalla carica.

Dalla legge di Coulomb:

$$\vec E=\frac{Q}{4\pi\varepsilon_0r^2}\hat r$$

Posto $\theta$ l'angolo tra $\hat r$ e la normale uscente, il flusso è:

$$d\Phi=\frac{Q}{4\pi\varepsilon_0}\frac{dS\cos\theta}{r^2}$$

La proiezione orientata di $dS$ su una superficie perpendicolare alla direzione radiale è $dS_n=dS\cos\theta$. Si introduce l'angolo solido elementare:

$$d\Omega=\frac{dS_n}{r^2}$$

L'angolo solido si misura in steradianti (sr). Per una superficie chiusa che racchiude la carica, il suo integrale orientato è $4\pi$.

$$d\Phi=\frac{Q}{4\pi\varepsilon_0}d\Omega$$

$$\Phi=\frac{Q}{4\pi\varepsilon_0}\oint_S d\Omega=\frac{Q}{4\pi\varepsilon_0}4\pi=\boxed{\frac{Q}{\varepsilon_0}}$$

### 4.2 Più cariche interne

Per il principio di sovrapposizione:

$$\vec E=\sum_i\vec E_i$$

$$\Phi=\oint_S\sum_i\vec E_i\cdot\hat n\,dS=\sum_i\oint_S\vec E_i\cdot\hat n\,dS=\frac{\sum_iQ_i}{\varepsilon_0}$$

Per una distribuzione continua si sostituisce la somma con l'integrale di volume della densità $\rho$.

### 4.3 Carica esterna

Nella figura a p. 8 un cono con vertice nella carica esterna intercetta una porzione entrante e una uscente della superficie. I due contributi hanno uguale modulo, perché sottendono lo stesso angolo solido, ma segno opposto.

$$d\Phi_{\mathrm{tot}}=\frac{Q}{4\pi\varepsilon_0}(d\Omega-d\Omega)=0$$

Integrando, il flusso netto dovuto alla carica esterna è nullo.

## 5. Prima equazione di Maxwell (pp. 10–11)

Il teorema matematico della divergenza collega un integrale di superficie chiusa a un integrale sul volume racchiuso:

$$\oint_S\vec E\cdot\hat n\,dS=\int_V\nabla\cdot\vec E\,dV$$

Dal teorema di Gauss sappiamo anche che:

$$\oint_S\vec E\cdot\hat n\,dS=\int_V\frac{\rho}{\varepsilon_0}\,dV$$

Poiché l'uguaglianza vale per ogni volume (per campi e densità regolari), uguagliamo gli integrandi:

$$\boxed{\nabla\cdot\vec E=\frac{\rho(x,y,z)}{\varepsilon_0}}$$

In coordinate cartesiane:

$$\frac{\partial E_x}{\partial x}+\frac{\partial E_y}{\partial y}+\frac{\partial E_z}{\partial z}=\frac{\rho}{\varepsilon_0}$$

| Forma integrale | Forma locale o differenziale |
|---|---|
| Riguarda una superficie chiusa e il volume racchiuso | Riguarda un punto dello spazio |
| Collega flusso e carica totale | Collega divergenza e densità locale |

> [!note] Significato fisico
> Le cariche positive sono sorgenti del campo elettrico e quelle negative sono pozzi. In una regione priva di carica la divergenza è nulla, ma il campo può essere diverso da zero.

## 6. Come applicare Gauss negli esercizi

1. Identificare la simmetria della distribuzione di carica.
2. Scegliere una superficie gaussiana chiusa coerente con la simmetria.
3. Stabilire direzione del campo e orientamento delle normali.
4. Calcolare il flusso sulle varie parti della superficie.
5. Calcolare esclusivamente la carica racchiusa.
6. Uguagliare il flusso a $Q_{\mathrm{int}}/\varepsilon_0$ e isolare il campo.

> [!important] Gauss vale anche senza simmetria
> La simmetria serve a semplificare il calcolo del campo, non è una condizione di validità del teorema.

## 7. Distribuzione lineare uniforme (pp. 12–14)

Consideriamo un filo rettilineo idealmente infinito con densità lineare costante $\lambda$ (C/m):

$$dq=\lambda\,dl$$

La simmetria cilindrica implica che il campo sia radiale e dipenda solo dalla distanza $r$ dal filo. Nelle figure delle pp. 12–13, i contributi di due elementi simmetrici del filo annullano le componenti lungo il filo, lasciando quella radiale.

Scegliamo una superficie cilindrica coassiale di raggio $r$ e lunghezza $L$.

- Basi: campo tangente, flusso nullo.
- Superficie laterale: campo radiale, componente normale costante.
- Area laterale: $2\pi rL$.
- Carica racchiusa: $\lambda L$.

$$E_r\,2\pi rL=\frac{\lambda L}{\varepsilon_0}$$

$$\boxed{\vec E(r)=\frac{\lambda}{2\pi\varepsilon_0r}\hat r}$$

La lunghezza $L$ si semplifica. Il campo è uscente per $\lambda>0$, entrante per $\lambda<0$; il modulo decresce come $1/r$.

## 8. Distribuzione piana uniforme (p. 16)

Consideriamo un piano infinito con densità superficiale uniforme $\sigma$ (C/m²). Per simmetria il campo è normale al piano e ha lo stesso modulo sui due lati.

Scegliamo un cilindro a pillola con asse perpendicolare al piano, basi equidistanti e area di ciascuna base $A=\pi R^2$.

- Superficie laterale: flusso nullo.
- Due basi: contributi uguali (entrambi positivi se $\sigma>0$).
- Carica racchiusa: $\sigma A$.

$$2E_n A=\frac{\sigma A}{\varepsilon_0}$$

$$\boxed{E_n=\frac{\sigma}{2\varepsilon_0}}$$

Qui $E_n$ è la componente lungo la normale che si allontana dal piano su ciascun lato. Il modulo vale $|\sigma|/(2\varepsilon_0)$.

> [!important] Risultato fondamentale
> Il campo di un piano infinito uniformemente carico non dipende dalla distanza. È uscente sui due lati per carica positiva e diretto verso il piano per carica negativa. Si ritrova il risultato della lezione 51 ottenuto come limite del disco carico.

## 9. Sfera piena con carica volumetrica uniforme (pp. 17–18)

Sia $R$ il raggio della sfera, $\rho$ la densità volumetrica costante e $Q$ la carica totale:

$$Q=\rho\frac{4}{3}\pi R^3$$

Scegliamo una sfera gaussiana concentrica di raggio $r$. Il flusso vale $E_r(r)4\pi r^2$.

### 9.1 Campo interno: $0<r<R$

La carica racchiusa non è tutta la carica della sfera:

$$Q_{\mathrm{int}}=\rho\frac{4}{3}\pi r^3=Q\frac{r^3}{R^3}$$

$$E_r4\pi r^2=\frac{\rho}{\varepsilon_0}\frac{4}{3}\pi r^3$$

$$\boxed{E_r(r)=\frac{\rho r}{3\varepsilon_0}=\frac{Qr}{4\pi\varepsilon_0R^3}}$$

Il campo cresce linearmente in modulo dal centro, dove è nullo.

### 9.2 Campo esterno: $r>R$

La superficie racchiude tutta la carica:

$$E_r4\pi r^2=\frac{Q}{\varepsilon_0}$$

$$\boxed{E_r(r)=\frac{Q}{4\pi\varepsilon_0r^2}=\frac{\rho R^3}{3\varepsilon_0r^2}}$$

All'esterno la sfera si comporta come una carica puntiforme posta nel centro.

### 9.3 Andamento complessivo

$$E_r(r)=\begin{cases} \dfrac{Qr}{4\pi\varepsilon_0R^3} & 0\le r\le R \\ \dfrac{Q}{4\pi\varepsilon_0r^2} & r>R \end{cases}$$

In entrambi i casi $\vec E=E_r\hat r$ per $r>0$. Per $Q>0$ il grafico a p. 18 cresce linearmente fino a $R$, raggiunge il massimo sulla superficie e poi decresce come $1/r^2$. Il campo è continuo in $r=R$.

> [!warning] Refusi nelle dispense
> A p. 18, nella catena di uguaglianze del campo esterno, mancano apparentemente il fattore $1/\varepsilon_0$ in un passaggio e il denominatore $r^2$ nell'espressione intermedia con $\rho V$. La formula finale della slide è coerente con Gauss: $E_r=Q/(4\pi\varepsilon_0r^2)$. A p. 16 il testo inizialmente suggerisce una dipendenza dalla distanza, ma la conclusione corretta della stessa slide è che il campo del piano infinito è costante.

## 10. Esercizio delle dispense: carica puntiforme (p. 19)

**Richiesta:** ricavare il campo di una carica puntiforme $Q$ a distanza $r$ mediante Gauss.

**Soluzione:** scegliamo una superficie sferica centrata sulla carica. Per simmetria il campo è radiale e la sua componente radiale è costante sulla sfera.

$$\oint_S\vec E\cdot\hat n\,dS=E_r4\pi r^2=\frac{Q}{\varepsilon_0}$$

$$\boxed{\vec E=\frac{Q}{4\pi\varepsilon_0r^2}\hat r}$$

Si ritrova il campo di Coulomb ricavato nella lezione 51.

## 11. Esercizio delle dispense: guscio sferico sottile (pp. 21–22)

**Richiesta:** determinare il campo di una carica $Q$ distribuita uniformemente sulla superficie di un guscio sferico di raggio $R$.

### Caso interno ($r<R$)

La superficie gaussiana concentrica non contiene carica:

$$E_r4\pi r^2=0\quad\Rightarrow\quad\boxed{E_r=0}$$

La conclusione sul campo, e non soltanto sul flusso, è possibile grazie alla simmetria sferica.

### Caso esterno ($r>R$)

La superficie contiene tutta la carica $Q$:

$$E_r4\pi r^2=\frac{Q}{\varepsilon_0}\quad\Rightarrow\quad\boxed{E_r=\frac{Q}{4\pi\varepsilon_0r^2}}$$

$$E_r(r)=\begin{cases}0 & r<R \\ \dfrac{Q}{4\pi\varepsilon_0r^2} & r>R\end{cases}$$

Il grafico delle pp. 21–22 è nullo all'interno, presenta un salto in corrispondenza del guscio ideale e decresce come $1/r^2$ all'esterno. La formula non assegna un valore unico esattamente sulla superficie ideale.

> [!warning] Sfera piena ≠ guscio sferico
> Nella sfera piena uniformemente carica il campo interno cresce linearmente. Nel guscio uniformemente carico il campo interno è nullo. All'esterno, a parità di carica totale, i campi sono identici.

## 12. Formulario riepilogativo

Nella tabella le componenti radiali o normali sono orientate verso l'esterno rispetto alla sorgente; per il modulo usare il valore assoluto.

| Sistema | Campo (componente orientata) | Andamento in modulo |
|---|---|---|
| Carica puntiforme | $\dfrac{Q}{4\pi\varepsilon_0r^2}$ | $1/r^2$ |
| Filo infinito | $\dfrac{\lambda}{2\pi\varepsilon_0r}$ | $1/r$ |
| Piano infinito | $\dfrac{\sigma}{2\varepsilon_0}$ | Costante |
| Sfera piena, interno | $\dfrac{\rho r}{3\varepsilon_0}$ | $r$ |
| Sfera piena, esterno | $\dfrac{Q}{4\pi\varepsilon_0r^2}$ | $1/r^2$ |
| Guscio, interno | $0$ | Nullo |
| Guscio, esterno | $\dfrac{Q}{4\pi\varepsilon_0r^2}$ | $1/r^2$ |

$$\boxed{\Phi=\frac{Q_{\mathrm{int}}}{\varepsilon_0}\qquad\nabla\cdot\vec E=\frac{\rho}{\varepsilon_0}}$$

| Densità uniforme | Definizione | Unità SI |
|---|---|---|
| Lineare | $\lambda=Q/L$ | C/m |
| Superficiale | $\sigma=Q/A$ | C/m² |
| Volumetrica | $\rho=Q/V$ | C/m³ |

## 13. Quesiti d'esame delle dispense (pp. 23–24)

> [!question]- Q1. Cosa afferma il teorema di Gauss per il campo elettrostatico nel vuoto?
> Il flusso attraverso una superficie chiusa equivale alla carica netta racchiusa divisa per $\varepsilon_0$. Le cariche esterne non contribuiscono al flusso netto.
> $$\oint_S\vec E\cdot\hat n\,dS=Q_{\mathrm{int}}/\varepsilon_0$$

> [!question]- Q2. Può annullarsi il flusso attraverso una superficie contenente più cariche?
> Sì, quando la somma algebrica delle cariche interne è nulla. Non è necessario che il campo sia nullo.

> [!question]- Q3. Descrivere la prima equazione di Maxwell.
> La divergenza del campo elettrico in un punto è pari alla densità locale di carica divisa per la permittività del vuoto. Si ottiene confrontando il teorema di Gauss con quello della divergenza.
> $$\nabla\cdot\vec E=\rho/\varepsilon_0$$

> [!question]- Q4. Come varia il campo di un piano infinito uniformemente carico con la distanza?
> Non varia: il modulo è costante su entrambi i lati e vale $|\sigma|/(2\varepsilon_0)$.

## 14. Autovalutazione – esercizi aggiuntivi

Questi quesiti sono aggiunti per il ripasso, non sono esercizi originali delle slide.

> [!question]- 1. Una superficie contiene +3 nC e −1 nC. Una carica di +5 nC è esterna. Qual è il flusso?
> $Q_{\mathrm{int}}=2\times10^{-9}\,\mathrm C$.
> $$\Phi=\frac{2\times10^{-9}}{8.854\times10^{-12}}\simeq226\ \mathrm{N\,m^2/C}$$
> La carica esterna non entra nel calcolo.

> [!question]- 2. Un filo infinito ha densità 2 nC/m. Quanto vale il campo a 10 cm?
> $$E=\frac{2\times10^{-9}}{2\pi(8.854\times10^{-12})(0.10)}\simeq360\ \mathrm{N/C}$$
> È diretto radialmente verso l'esterno.

> [!question]- 3. Un piano infinito ha densità 4 nC/m². Quanto vale il campo?
> $$E=\frac{4\times10^{-9}}{2(8.854\times10^{-12})}\simeq226\ \mathrm{N/C}$$
> Il risultato è indipendente dalla distanza.

> [!question]- 4. Per una sfera piena uniforme, quanto vale il rapporto E(R/2)/E(R)?
> Poiché il campo interno è proporzionale a $r$, il rapporto è $1/2$ (per carica totale non nulla).

> [!question]- 5. Quanto vale E(2R)/E(R) per una sfera piena uniforme?
> All'esterno il campo segue $1/r^2$: il rapporto è $1/4$.

> [!question]- 6. Una superficie gaussiana ha flusso nullo. Posso concludere che E è nullo in ogni punto?
> No. Posso soltanto concludere che la carica netta interna è nulla. Un campo uniforme esterno, ad esempio, attraversa una superficie chiusa con flusso entrante e uscente che si compensano.

## 15. Checklist di ripasso

- [ ] So definire il flusso e individuare l'angolo corretto.
- [ ] So enunciare e dimostrare il teorema di Gauss.
- [ ] So spiegare perché le cariche esterne non contribuiscono al flusso netto.
- [ ] Distinguo forma integrale e forma differenziale.
- [ ] So ricavare la prima equazione di Maxwell.
- [ ] So scegliere le superfici gaussiane per filo, piano e sfera.
- [ ] So calcolare la carica interna di una sfera piena.
- [ ] Distinguo il grafico del campo della sfera piena da quello del guscio.
- [ ] Ricordo quando il campo decresce come $1/r$ o $1/r^2$.
- [ ] So rispondere ai quattro quesiti ufficiali senza consultare le formule.
