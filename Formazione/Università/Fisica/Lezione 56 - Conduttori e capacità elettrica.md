---
lezione: 56
materia: Fisica
argomento: Elettrostatica
tags: [fisica, elettrostatica, conduttori, capacita]
---

# Lezione 56 – Conduttori e capacità elettrica

> [!abstract] Obiettivi
> Comprendere l'equilibrio elettrostatico nei conduttori, il teorema di Coulomb, la capacità elettrica, l'induzione completa, la schermatura di Faraday e il potere dispersivo delle punte.

**Fonte:** dispense eCampus, lezione 56, 24 pagine.

**Prerequisiti:** [[Lezione 51 - Il campo elettrico]], [[Lezione 53 - Il teorema di Gauss]], [[Lezione 54 - Il potenziale elettrostatico]], [[Lezione 55 - Derivazione del campo elettrico dal potenziale]].

## 1. Elettrostatica nei conduttori (pp. 3–4)

Un **conduttore** è un sistema nel quale le cariche possono muoversi facilmente. Nei metalli esistono elettroni mobili anche quando il corpo è complessivamente neutro.

Se nel materiale fosse presente un campo elettrico, gli elettroni subirebbero una forza e si muoverebbero. In equilibrio elettrostatico la redistribuzione delle cariche annulla il campo interno.

$$\boxed{\vec E_{\mathrm{in}}=0}$$

Applicando Gauss a una superficie chiusa interamente contenuta nel materiale conduttore:

$$\oint_S\vec E\cdot d\vec S=\frac{Q_{\mathrm{int}}}{\varepsilon_0}=0$$

Poiché questo vale per qualsiasi volume interno al materiale, la densità volumetrica netta di carica è nulla. L'eccesso di carica si distribuisce sulle superfici del conduttore.

$$\sigma=\frac{dq}{dS},\qquad Q=\int_S\sigma\,dS$$

La densità superficiale $\sigma$ si misura in $\mathrm{C/m^2}$ e non è necessariamente uniforme.

> [!warning] Condizioni di validità
> Il campo nullo riguarda il materiale conduttore in equilibrio elettrostatico, non necessariamente una cavità contenente cariche. Per un conduttore senza cavità cariche, l'eccesso di carica si trova sulla superficie esterna.

## 2. Potenziale di un conduttore (p. 5)

Per due punti A e B del medesimo conduttore connesso:

$$V(A)-V(B)=\int_A^B\vec E\cdot d\vec s=0$$

$$\boxed{V(A)=V(B)}$$

Il potenziale è costante in tutto il conduttore, inclusa la sua superficie. La superficie è quindi **equipotenziale**.

Dalla relazione $\vec E=-\nabla V$, il campo appena fuori dalla superficie è ortogonale a essa: una componente tangenziale muoverebbe le cariche superficiali.

> [!important] Campo nullo non significa potenziale nullo
> $\vec E=0$ implica che $V$ è costante, ma tale costante può essere diversa da zero. Il potenziale dipende dal riferimento scelto.

## 3. Teorema di Coulomb (pp. 6–8)

### 3.1 Continuità della componente tangenziale

Si considera un piccolo percorso rettangolare chiuso a cavallo della superficie di separazione. I due lati lunghi sono tangenti alla superficie; i lati normali diventano trascurabili nel limite di altezza nulla.

Poiché il campo elettrostatico è conservativo:

$$\oint\vec E\cdot d\vec s=0$$

$$E_{\mathrm{out},t}\,dl-E_{\mathrm{in},t}\,dl=0$$

$$\boxed{E_{\mathrm{out},t}=E_{\mathrm{in},t}}$$

Nel conduttore $E_{\mathrm{in},t}=0$, quindi anche la componente tangenziale esterna è nulla.

### 3.2 Discontinuità della componente normale

Si usa una superficie gaussiana cilindrica infinitesima, con una base interna al conduttore e una esterna. La figura di p. 8 rappresenta proprio questo cilindro.

- Base interna: flusso nullo, perché $\vec E_{\mathrm{in}}=0$.
- Superficie laterale: contributo trascurabile nel limite.
- Base esterna: flusso $E_{\mathrm{out},n}\,dS$.
- Carica racchiusa: $dq=\sigma\,dS$.

$$E_{\mathrm{out},n}\,dS=\frac{\sigma\,dS}{\varepsilon_0}$$

> [!important] Teorema di Coulomb
> Immediatamente all'esterno di un conduttore in equilibrio, nel vuoto:
> $$\boxed{\vec E_{\mathrm{out}}=\frac{\sigma}{\varepsilon_0}\hat n}$$
> $\hat n$ è la normale uscente. Il campo è uscente per $\sigma>0$, entrante per $\sigma<0$; il modulo è $|\sigma|/\varepsilon_0$.

In generale, per una superficie con densità totale di carica $\sigma$:

$$E_{\mathrm{out},n}-E_{\mathrm{in},n}=\frac{\sigma}{\varepsilon_0}$$

### 3.3 Confronto con il piano isolante infinito

| Sistema | Campo |
| --- | --- |
| Superficie di un conduttore nel vuoto | $\lvert\sigma\rvert/\varepsilon_0$ appena fuori |
| Piano isolante infinito uniforme isolato | $\lvert\sigma\rvert/(2\varepsilon_0)$ su ciascun lato |

Il fattore 2 nasce dal fatto che nel secondo caso il flusso si distribuisce su entrambe le basi della superficie gaussiana, mentre nel primo il campo interno al materiale è nullo.

## 4. Capacità elettrica (pp. 10–11)

Per un conduttore isolato carico, assumendo $V(\infty)=0$:

$$Q=\int_S\sigma\,dS$$

$$V(P)=\frac{1}{4\pi\varepsilon_0}\int_S\frac{\sigma(P')}{|\vec r-\vec r'|}\,dS'$$

Il potenziale è lo stesso in tutti i punti del conduttore. A geometria e mezzo fissati, se la carica raddoppia, raddoppia anche il potenziale.

$$\boxed{C=\frac{Q}{V}}\qquad Q=CV$$

La **capacità elettrica** misura quanta carica può essere accumulata per unità di potenziale. Dipende da forma, dimensioni e mezzo circostante, non dal valore di $Q$ nel regime lineare considerato.

$$1\,\mathrm F=1\,\frac{\mathrm C}{\mathrm V}$$

| Multiplo | Valore |
| --- | --- |
| microfarad ($\mu\mathrm F$) | $10^{-6}\,\mathrm F$ |
| nanofarad ($\mathrm{nF}$) | $10^{-9}\,\mathrm F$ |
| picofarad ($\mathrm{pF}$) | $10^{-12}\,\mathrm F$ |

### Applicazione: sfera conduttrice isolata

Dalla formula del potenziale della sfera, utilizzata anche a p. 20:

$$V=\frac{Q}{4\pi\varepsilon_0R}$$

$$\boxed{C=4\pi\varepsilon_0R}$$

All'aumentare del raggio aumenta la capacità. Per esempio, con $R=0.10\,\mathrm m$, $C\simeq 11.1\,\mathrm{pF}$.

> [!note] Correzione della dispensa (p. 10)
> Nell'integrale del potenziale manca il prefattore $1/(4\pi\varepsilon_0)$, necessario nel SI. È stato esplicitato sopra, coerentemente con la lezione 54.

## 5. Sistemi di conduttori (pp. 12–13)

Quando due conduttori interagiscono, il potenziale di ciascuno dipende anche dalla carica dell'altro. Un conduttore neutro può avere potenziale non nullo.

Se soltanto il primo è carico:

$$V_1=p_{11}Q_1,\qquad V_2=p_{21}Q_1$$

Se soltanto il secondo è carico:

$$V_1'=p_{12}Q_2,\qquad V_2'=p_{22}Q_2$$

Per sovrapposizione:

$$\begin{cases}V_1=p_{11}Q_1+p_{12}Q_2\\V_2=p_{21}Q_1+p_{22}Q_2\end{cases}$$

Per $N$ conduttori:

$$\boxed{V_i=\sum_{j=1}^{N}p_{ij}Q_j}$$

In forma matriciale $\mathbf V=\mathbf P\mathbf Q$. I coefficienti di potenziale dipendono dalla geometria fissata; la matrice è simmetrica.

Invertendo il sistema:

$$\mathbf Q=\mathbf C\mathbf V,\qquad \mathbf C=\mathbf P^{-1}$$

$$\boxed{Q_i=\sum_{j=1}^{N}c_{ij}V_j}$$

- $c_{ii}$: coefficienti di capacità, positivi.
- $c_{ij}$ con $i\ne j$: coefficienti di induzione, non positivi (negativi nei casi di accoppiamento considerati nelle slide).
- $c_{ij}=c_{ji}$: simmetria della matrice.

Le unità dei coefficienti $p_{ij}$ sono V/C; quelle dei coefficienti $c_{ij}$ sono farad.

## 6. Induzione completa (p. 14)

Si introduce un conduttore $C_2$ con carica $Q$ nella cavità di un conduttore $C_1$ inizialmente neutro, senza contatto elettrico fra i due.

Una superficie gaussiana tracciata nel materiale di $C_1$ racchiude $C_2$ e la superficie interna della cavità. Il campo sulla superficie gaussiana è nullo:

$$Q+Q_{\mathrm{parete\ interna}}=0$$

$$Q_{\mathrm{parete\ interna}}=-Q$$

Per conservare la neutralità del guscio:

$$Q_{\mathrm{parete\ esterna}}=+Q$$

| Posizione | Carica totale |
| --- | --- |
| Conduttore nella cavità | $Q$ |
| Parete interna del guscio | $-Q$ |
| Superficie esterna del guscio neutro | $+Q$ |
| Guscio complessivo | $0$ |

Le linee di campo nella cavità collegano le cariche opposte. Il fenomeno si chiama **induzione completa**.

> [!tip] Generalizzazione
> Se il guscio ha carica netta $Q_g$, sulla parete interna resta $-Q$, mentre sulla superficie esterna si trova $Q_g+Q$.

## 7. Gabbia di Faraday (p. 15)

Un involucro conduttore chiuso schermante separa elettrostaticamente l'interno dall'esterno. In presenza di cariche esterne, le cariche superficiali si redistribuiscono in modo da mantenere nullo il campo nel materiale.

Se la cavità è vuota e non contiene cariche, il campo elettrostatico nella cavità è nullo. Se contiene un conduttore carico, può esserci un campo interno alla cavità, ma questo non viene modificato da perturbazioni elettrostatiche esterne nelle condizioni ideali considerate e a cariche interne fissate.

La dispensa osserva che anche una rete metallica con aperture sufficientemente piccole rispetto alla scala del problema può funzionare da schermo approssimato.

> [!warning] Non confondere
> Campo nullo nel metallo e campo nullo nella cavità sono due affermazioni distinte. La schermatura perfetta qui riguarda il caso elettrostatico ideale di un involucro chiuso.

## 8. Potere dispersivo delle punte (p. 17)

Consideriamo due sfere conduttrici molto lontane tra loro, di raggi $R_1$ e $R_2$, collegate tramite un filo conduttore.

In equilibrio hanno lo stesso potenziale. Trascurando l'influenza reciproca e quella del filo:

$$V_1=\frac{Q_1}{4\pi\varepsilon_0R_1}=V_2=\frac{Q_2}{4\pi\varepsilon_0R_2}$$

$$\frac{Q_1}{Q_2}=\frac{R_1}{R_2}$$

Poiché $\sigma_i=Q_i/(4\pi R_i^2)$:

$$\boxed{\frac{\sigma_1}{\sigma_2}=\frac{R_2}{R_1}}$$

$$\frac{E_1}{E_2}=\frac{R_2}{R_1},\qquad E_i=\frac{V}{R_i}$$

Per esempio, se $R_2=4R_1$, la sfera piccola ha un quarto della carica della grande ma una densità superficiale e un campo di modulo quattro volte maggiori.

Le regioni appuntite, caratterizzate da raggi di curvatura piccoli, possono quindi presentare campi particolarmente intensi, favorendo scariche. La relazione inversa esatta appena ricavata vale per il modello delle due sfere lontane; per forme arbitrarie è una spiegazione qualitativa, non una legge universale locale.

---

## 9. Esercizi svolti delle dispense

### Esercizio 1 – Potenziale quadratico (p. 18)

**Dati:** $V(x)=ax^2$, $a=1200\,\mathrm{V/m^2}$, $x=2\,\mathrm{cm}=0.02\,\mathrm m$.

**Richiesta:** modulo e verso del campo.

$$\vec E=-\nabla V=-\frac{dV}{dx}\hat i=-2ax\hat i$$

$$\vec E=-2\cdot1200\cdot0.02\hat i=-48\hat i\,\mathrm{V/m}$$

**Risultato:** $|\vec E|=48\,\mathrm{V/m}$, verso le ascisse negative, cioè verso la superficie nell'origine.

### Esercizio 2 – Forza su una carica negativa (p. 19)

**Dati:** $q=-1\,\mathrm C$, $V=ax+by$, $a=-2500\,\mathrm{V/m}$, $b=1000\,\mathrm{V/m}$.

$$\vec E=-a\hat i-b\hat j=2500\hat i-1000\hat j\,\mathrm{V/m}$$

$$|\vec E|=\sqrt{2500^2+1000^2}\simeq2693\,\mathrm{V/m}$$

Il campo è nel quarto quadrante: angolo $-21.8^\circ$ (oppure $338.2^\circ$) rispetto al semiasse x positivo.

$$\vec F=q\vec E=-2500\hat i+1000\hat j\,\mathrm N$$

$$\boxed{|\vec F|\simeq2700\,\mathrm N}$$

La forza è nel secondo quadrante, angolo $158.2^\circ$.

> [!warning] Correzione (p. 19)
> Le slide assegnano al campo l'angolo $158.2^\circ$, pur descrivendolo nel quarto quadrante. Tale angolo appartiene invece alla forza sulla carica negativa. Le componenti e il modulo riportati sopra chiariscono il verso.

### Esercizio 3 – Coefficienti di capacità di due conduttori concentrici (pp. 20–22)

**Geometria:** sfera interna $C_1$ di raggio $R_1$, guscio esterno $C_2$ di raggi interno $R_2$ ed esterno $R_3$, con $R_1<R_2<R_3$. Indichiamo le cariche nette con $Q_1,Q_2$ e poniamo $k=1/(4\pi\varepsilon_0)$.

La carica sulla parete interna del guscio è $-Q_1$; quella esterna è $Q_1+Q_2$.

**Passaggio 1: campo nelle regioni**

$$E_r(r)=\begin{cases}0&r<R_1\\kQ_1/r^2&R_1<r<R_2\\0&R_2<r<R_3\\k(Q_1+Q_2)/r^2&r>R_3\end{cases}$$

**Passaggio 2: potenziale del guscio**

$$V_2=\int_{R_3}^{\infty}E_r\,dr=k\frac{Q_1+Q_2}{R_3}$$

**Passaggio 3: differenza di potenziale nella cavità**

$$V_1-V_2=\int_{R_1}^{R_2}\frac{kQ_1}{r^2}\,dr=kQ_1\left(\frac1{R_1}-\frac1{R_2}\right)$$

$$V_1=k\left(\frac1{R_3}+\frac1{R_1}-\frac1{R_2}\right)Q_1+\frac{k}{R_3}Q_2$$

**Passaggio 4: matrice dei coefficienti di potenziale**

$$\mathbf P=k\begin{pmatrix}\frac1{R_3}+\frac1{R_1}-\frac1{R_2}&\frac1{R_3}\\\frac1{R_3}&\frac1{R_3}\end{pmatrix}$$

**Passaggio 5: ricavare le cariche in funzione dei potenziali**

Poniamo $A=4\pi\varepsilon_0 R_1R_2/(R_2-R_1)$ e $B=4\pi\varepsilon_0R_3$.

Dalla differenza di potenziale:

$$Q_1=A(V_1-V_2)$$

Dal potenziale esterno:

$$Q_1+Q_2=BV_2\quad\Rightarrow\quad Q_2=-AV_1+(A+B)V_2$$

Quindi la matrice inversa è:

$$\boxed{\mathbf C=\begin{pmatrix}A&-A\\-A&A+B\end{pmatrix}}$$

Esplicitando i coefficienti:

$$c_{11}=4\pi\varepsilon_0\frac{R_1R_2}{R_2-R_1}$$

$$c_{12}=c_{21}=-4\pi\varepsilon_0\frac{R_1R_2}{R_2-R_1}$$

$$c_{22}=4\pi\varepsilon_0\frac{R_1R_2+R_2R_3-R_1R_3}{R_2-R_1}$$

La matrice è simmetrica, con diagonale positiva e coefficienti fuori diagonale negativi.

> [!warning] Correzione (p. 22)
> Nella matrice delle slide l'ultimo termine del numeratore di $c_{22}$ appare come $-R_1R_2$. L'inversione del sistema richiede invece $-R_1R_3$, come si vede sviluppando $A+B$. La forma compatta sopra consente di verificare il risultato direttamente.

---

## 10. Formulario riepilogativo

| Grandezza | Formula |
| --- | --- |
| Campo nel conduttore in equilibrio | $\vec E=0$ |
| Potenziale del conduttore | $V=\mathrm{costante}$ |
| Densità superficiale | $\sigma=dq/dS$ |
| Carica totale | $Q=\int_S\sigma\,dS$ |
| Teorema di Coulomb | $\vec E_{out}=(\sigma/\varepsilon_0)\hat n$ |
| Capacità isolata | $C=Q/V$ |
| Capacità sfera isolata | $C=4\pi\varepsilon_0R$ |
| Coefficienti di potenziale | $V_i=\sum_jp_{ij}Q_j$ |
| Coefficienti di capacità e induzione | $Q_i=\sum_jc_{ij}V_j$ |
| Induzione completa | $Q_{in}=-Q$ |
| Sfere lontane equipotenziali | $Q_1/Q_2=R_1/R_2$ |
| Densità sulle sfere | $\sigma_1/\sigma_2=R_2/R_1$ |
| Campo dal potenziale | $\vec E=-\nabla V$ |
| Forza elettrica | $\vec F=q\vec E$ |

Costanti: $\varepsilon_0\simeq8.854\times10^{-12}\,\mathrm{F/m}$, $k\simeq8.99\times10^9\,\mathrm{N\,m^2/C^2}$.

## 11. Quesiti ufficiali d'esame (pp. 23–24)

> [!question]- Q1. Come varia il potenziale in un conduttore in condizioni elettrostatiche?
> Il campo interno è nullo, perciò il potenziale è costante in tutto il conduttore connesso, superficie inclusa.

> [!question]- Q2. Cosa afferma il teorema di Coulomb per il campo in prossimità della superficie di un conduttore carico?
> Il campo appena fuori dalla superficie, nel vuoto, è normale alla superficie e vale $\vec E=(\sigma/\varepsilon_0)\hat n$. Il modulo è $|\sigma|/\varepsilon_0$.

> [!question]- Q3. Come è definita la capacità elettrica e quale è la sua unità di misura?
> Per un conduttore isolato, con potenziale riferito all'infinito, $C=Q/V$. Dipende dalla geometria e dal mezzo. Si misura in farad: $1\,\mathrm F=1\,\mathrm C/\mathrm V$.

## 12. Autovalutazione – esercizi aggiuntivi

Questi esercizi sono aggiunti per il ripasso e non fanno parte delle dispense.

> [!question]- 1. Un conduttore ha capacità 20 pF e potenziale 500 V. Qual è la carica?
> $Q=CV=20\times10^{-12}\cdot500=10^{-8}\,\mathrm C=10\,\mathrm{nC}$.

> [!question]- 2. Una superficie conduttrice ha densità $-2\,\mu\mathrm{C/m^2}$. Calcolare il campo appena fuori.
> $E_n=-2\times10^{-6}/(8.854\times10^{-12})\simeq-2.26\times10^5\,\mathrm{V/m}$. Il campo è entrante.

> [!question]- 3. Un guscio neutro contiene una carica di +5 nC senza contatto. Quali cariche si inducono?
> Parete interna: -5 nC. Superficie esterna: +5 nC. Il guscio resta neutro.

> [!question]- 4. Due sfere lontane collegate hanno raggi 2 cm e 8 cm, con carica totale 50 nC. Come si distribuisce la carica?
> $Q_1/Q_2=1/4$ e $Q_1+Q_2=50\,\mathrm{nC}$. Quindi $Q_1=10\,\mathrm{nC}$, $Q_2=40\,\mathrm{nC}$; il campo sulla sfera piccola è quattro volte maggiore.

> [!question]- 5. Una sfera isolata di raggio 0.20 m ha carica 4 nC. Calcolare capacità e potenziale.
> $C=4\pi\varepsilon_0R\simeq22.25\,\mathrm{pF}$. $V=Q/C\simeq180\,\mathrm V$.

> [!question]- 6. Due sfere concentriche hanno $R_1=1$ cm, $R_2=2$ cm e $R_3=3$ cm. Trovare i coefficienti della matrice di capacità.
> $A=4\pi\varepsilon_0\cdot0.02\simeq2.23\,\mathrm{pF}$, $B=4\pi\varepsilon_0\cdot0.03\simeq3.34\,\mathrm{pF}$. Quindi $c_{11}=2.23\,\mathrm{pF}$, $c_{12}=c_{21}=-2.23\,\mathrm{pF}$, $c_{22}=5.56\,\mathrm{pF}$ (arrotondamento finale).

## 13. Checklist di ripasso

- [ ] So spiegare perché il campo interno al materiale conduttore è nullo.
- [ ] Distinguo campo nullo e potenziale nullo.
- [ ] So dimostrare il teorema di Coulomb usando Gauss e la circuitazione.
- [ ] Ricordo la differenza rispetto al campo di un piano isolante infinito.
- [ ] So definire la capacità e convertirne le unità.
- [ ] So calcolare la capacità di una sfera isolata.
- [ ] Distinguo coefficienti di potenziale, capacità e induzione.
- [ ] So determinare le cariche indotte in un guscio.
- [ ] So spiegare la gabbia di Faraday e il potere dispersivo delle punte.
- [ ] So svolgere i tre esercizi delle dispense senza consultare la soluzione.

> [!summary] Da ricordare per l'esame
> Un conduttore in equilibrio è equipotenziale, il campo nel materiale è nullo e quello appena fuori è normale alla superficie. La capacità lega carica e potenziale; nei sistemi di più conduttori questo legame diventa matriciale. Gauss e la relazione $\vec E=-\nabla V$ sono gli strumenti fondamentali per ricavare questi risultati.
