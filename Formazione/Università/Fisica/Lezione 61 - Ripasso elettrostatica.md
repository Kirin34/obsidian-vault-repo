---
titolo: Ripasso elettrostatica
lezione: 61
materia: Fisica
fonte: Dispense eCampus, lezione 61
tags: [fisica, elettrostatica, condensatori, dielettrici]
---
# Lezione 61 – Ripasso elettrostatica

#fisica #elettrostatica #condensatori #dielettrici

Collegamenti: [[Lezione 53 - Il teorema di Gauss]] · [[Lezione 57 - I condensatori]] · [[Lezione 58 - Energia elettrostatica nei condensatori]]

> [!abstract] Obiettivo
> Ripassare capacità, energia, dielettrici, circuiti misti e polarizzazione attraverso i quattro esercizi e i sei quesiti delle dispense (21 pagine).

## 1. Richiami e formulario

La capacità misura quanta carica viene accumulata per unità di differenza di potenziale. Un dielettrico lineare, omogeneo e isotropo aumenta la capacità quando riempie completamente lo spazio tra le armature.

| Grandezza | Formula | Unità SI |
|---|---|---|
| Capacità | $C=Q/\Delta V$ | F |
| Permittività assoluta | $\varepsilon=\varepsilon_0\varepsilon_r$ | F/m |
| Capacità con dielettrico | $C=\varepsilon_r C_0$ | F |
| Condensatore piano | $C=\varepsilon S/d$ | F |
| Condensatore cilindrico | $C=2\pi\varepsilon h/\ln(R_2/R_1)$ | F |
| Parallelo | $C_{eq}=\sum_i C_i$ | F |
| Serie | $1/C_{eq}=\sum_i 1/C_i$ | 1/F per l'inverso |
| Energia | $U=Q^2/(2C)=CV^2/2=QV/2$ | J |
| Polarizzazione | $\vec P=\varepsilon_0\chi_e\vec E$ | C/m² |
| Induzione elettrica | $\vec D=\varepsilon_0\vec E+\vec P$ | C/m² |

Costante del vuoto: $\varepsilon_0\simeq 8.854\times10^{-12}\ \mathrm{F/m}$.

Conversioni: $1\,\mu\mathrm F=10^{-6}\,\mathrm F$, $1\,\mathrm{nF}=10^{-9}\,\mathrm F$, $1\,\mathrm{pF}=10^{-12}\,\mathrm F$, $1\,\mathrm{mF}=10^{-3}\,\mathrm F$, $1\,\mathrm{kV/mm}=10^6\,\mathrm{V/m}$.

> [!important] Serie e parallelo
> In serie, con nodi intermedi inizialmente neutri, le cariche hanno lo stesso modulo e le tensioni si sommano. In parallelo le tensioni sono uguali e le cariche si sommano.

## 2. Esercizio 1 – Condensatore cilindrico in Pyrex (pp. 2–3)

### Dati

- $h=15\,\mathrm{cm}=0.15\,\mathrm m$
- $R_1=3.6\,\mathrm{cm}=0.036\,\mathrm m$
- $R_2=3.8\,\mathrm{cm}=0.038\,\mathrm m$
- $\varepsilon_r=4.7$
- Rigidità dielettrica $E_m=14\,\mathrm{kV/mm}=1.4\times10^7\,\mathrm{V/m}$.

### a) Capacità

$$
C_0=\frac{2\pi\varepsilon_0h}{\ln(R_2/R_1)}\simeq 1.54\times10^{-10}\,\mathrm F
$$

$$
C=\varepsilon_r C_0\simeq 7.25\times10^{-10}\,\mathrm F=\boxed{0.725\,\mathrm{nF}}
$$

### b) Tensione massima secondo le dispense

Lo spessore è $d=R_2-R_1=2\,\mathrm{mm}$. Le slide utilizzano l'approssimazione di campo uniforme nello spessore:

$$E\approx\frac{V}{R_2-R_1}$$

$$V_m\approx E_m d=14\cdot2=\boxed{28\,\mathrm{kV}}$$

> [!warning] Precisazione aggiuntiva – campo cilindrico esatto
> Il campo cilindrico non è uniforme: $E(r)=V/[r\ln(R_2/R_1)]$. Il massimo è sulla superficie interna. Il limite ideale esatto è quindi $V_m=E_mR_1\ln(R_2/R_1)\simeq27.25\,\mathrm{kV}$. Il risultato di 28 kV delle slide è un'approssimazione per piccolo spessore, non un limite operativo sicuro per un dispositivo reale.

## 3. Esercizio 2 – Lastra dielettrica inserita parzialmente (pp. 4–6)

Un condensatore piano isolato ha armature quadrate di lato $L$, distanza $d$ e carica fissa $Q$. Una lastra di permittività relativa $\varepsilon_r$ entra per una lunghezza $x$, con $0\le x\le L$.

La figura di p. 4 mostra la lastra che entra lateralmente: le due zone, vuota e riempita, condividono le armature e sono equivalenti a due condensatori in parallelo. Si trascurano gli effetti di bordo nel calcolo della capacità.

### a) Campo e densità di carica

Le armature sono equipotenziali e il campo è tangente all'interfaccia vuoto-dielettrico, quindi è uguale nelle due regioni.

$$E=\frac{\sigma_0}{\varepsilon_0}=\frac{\sigma_1}{\varepsilon_0\varepsilon_r}\quad\Rightarrow\quad\sigma_1=\varepsilon_r\sigma_0$$

$$Q=\sigma_0 L(L-x)+\sigma_1 Lx$$

Ponendo $B(x)=L+(\varepsilon_r-1)x$:

$$\sigma_0=\frac{Q}{LB(x)},\qquad \sigma_1=\frac{\varepsilon_rQ}{LB(x)}$$

$$E(x)=\frac{Q}{\varepsilon_0LB(x)},\qquad \Delta V=E(x)d$$

### b) Capacità equivalente

Le aree delle zone sono $S_0=L(L-x)$ e $S_1=Lx$.

$$C(x)=\frac{\varepsilon_0L(L-x)}d+\frac{\varepsilon_0\varepsilon_rLx}d$$

$$\boxed{C(x)=\frac{\varepsilon_0 L}{d}[L+(\varepsilon_r-1)x]}$$

Controlli: $C(0)=\varepsilon_0L^2/d$ e $C(L)=\varepsilon_r C(0)$.

### c) Energia e forza

A carica costante:

$$U(x)=\frac{Q^2}{2C(x)}=\frac{Q^2d}{2\varepsilon_0L B(x)}$$

$$F_x=-\frac{dU}{dx}=\boxed{\frac{Q^2d(\varepsilon_r-1)}{2\varepsilon_0L[L+(\varepsilon_r-1)x]^2}}$$

Per $\varepsilon_r>1$, la forza è positiva: la lastra viene attirata all'interno e l'energia diminuisce.

> [!warning] Correzione della slide 6
> La formula della forza stampata nelle dispense manca del quadrato al denominatore. Derivando $1/B(x)$ si ottiene $-B'(x)/B(x)^2$, non $-B'(x)/B(x)$. Il verso indicato dalle dispense è corretto.

> [!tip] Approfondimento aggiuntivo: tensione costante
> Se invece il condensatore resta collegato a un generatore ideale, occorre includere il lavoro del generatore. A tensione fissa si ottiene $F_x=\tfrac12 V^2\,dC/dx=\varepsilon_0 L(\varepsilon_r-1)V^2/(2d)$. Anche in questo caso la lastra è attratta all'interno.

## 4. Esercizio 3 – Circuito misto con dielettrico (pp. 8–12)

### Dati e schema

Le soluzioni delle slide usano $C_1=0.7\,\mu\mathrm F$, $C_2=0.3\,\mu\mathrm F$, $C_3=0.4\,\mu\mathrm F$, $V_0=24\,\mathrm V$. Il dielettrico successivamente inserito in $C_2$ ha $\varepsilon_r=2$.

```text
 A ──┬── || C1 ── || C2 ──┬── B
     └──────── || C3 ──────┘
```

> [!warning] Unità ambigua nelle dispense
> A p. 8 compare la notazione «m F», mentre le soluzioni da p. 9 a p. 12 utilizzano microfarad. Seguiamo l'interpretazione coerente con i risultati delle slide. Se fossero realmente millifarad, capacità e cariche sarebbero 1000 volte maggiori, mentre le tensioni resterebbero identiche.

### a) Capacità equivalente

$$C_{12}=\frac{C_1C_2}{C_1+C_2}=\frac{0.7\cdot0.3}{0.7+0.3}=0.21\,\mu\mathrm F$$

$$C_{eq}=C_{12}+C_3=\boxed{0.61\,\mu\mathrm F=6.1\times10^{-7}\,\mathrm F}$$

### b) Tensioni iniziali

$$V_3=V_1+V_2=24\,\mathrm V$$

$$Q_1=Q_2\Rightarrow C_1V_1=C_2V_2$$

$$V_1=V_0\frac{C_2}{C_1+C_2}=\boxed{7.2\,\mathrm V}$$

$$V_2=V_0\frac{C_1}{C_1+C_2}=\boxed{16.8\,\mathrm V}$$

$$V_3=\boxed{24\,\mathrm V}$$

Controllo: $Q_1=Q_2=5.04\,\mu\mathrm C$; $Q_3=9.6\,\mu\mathrm C$.

### c) Inserimento del dielettrico a tensione costante

$$C'_2=\varepsilon_r C_2=0.6\,\mu\mathrm F$$

$$V'_1=24\frac{0.6}{0.7+0.6}=11.0769\,\mathrm V$$

$$V'_2=24\frac{0.7}{0.7+0.6}=12.9231\,\mathrm V$$

$$Q'_1=C_1V'_1\simeq\boxed{7.75\,\mu\mathrm C}$$

$$Q'_2=C'_2V'_2=\boxed{7.75\,\mu\mathrm C}$$

$$Q'_3=C_3V_0=\boxed{9.6\,\mu\mathrm C}$$

| Grandezza | Prima | Dopo |
|---|---:|---:|
| $C_2$ | 0.3 µF | 0.6 µF |
| $V_1$ | 7.2 V | 11.08 V |
| $V_2$ | 16.8 V | 12.92 V |
| $V_3$ | 24 V | 24 V |
| $Q_1=Q_2$ | 5.04 µC | 7.75 µC |
| $Q_3$ | 9.6 µC | 9.6 µC |

Il ramo in parallelo contenente $C_3$ non cambia perché la tensione del generatore è fissa.

## 5. Esercizio 4 – Energia di due condensatori in parallelo (pp. 14–16)

Dati: $C_1=4\,\mu\mathrm F$, $C_2=8\,\mu\mathrm F$, $V=100\,\mathrm V$.

La figura di p. 14 mostra due rami collegati agli stessi morsetti.

$$Q_1=C_1V=4\times10^{-4}\,\mathrm C=\boxed{400\,\mu\mathrm C}$$

$$Q_2=C_2V=8\times10^{-4}\,\mathrm C=\boxed{800\,\mu\mathrm C}$$

$$C_{eq}=4+8=12\,\mu\mathrm F$$

$$U=\frac12 C_{eq}V^2=\frac12(12\times10^{-6})(100)^2=\boxed{0.06\,\mathrm J}$$

Controllo: $U_1=0.02\,\mathrm J$, $U_2=0.04\,\mathrm J$.

> [!note] Precisazione sulla slide 16
> L'energia immagazzinata coincide con il lavoro di carica reversibile. Una sorgente ideale a tensione costante che carica da zero attraverso una resistenza fornisce invece $CV^2$, di cui metà viene dissipata. Questa distinzione non modifica il risultato dell'esercizio.

## 6. Quesiti d'esame (pp. 18–21)

> [!question]- Q1. Come si definisce la polarizzazione di un dielettrico?
> È la densità volumetrica del momento di dipolo elettrico: $\vec P=n\langle\vec p\rangle$, dove $n$ è il numero di molecole per unità di volume. In un mezzo lineare e isotropo:
> $$\vec P=\varepsilon_0(\varepsilon_r-1)\vec E=\varepsilon_0\chi_e\vec E$$
> $\chi_e=\varepsilon_r-1$ è la suscettività elettrica.

> [!question]- Q2. Il campo elettrostatico in un dielettrico polarizzato è conservativo?
> Sì. Anche nel mezzo isolante, in condizioni elettrostatiche, il lavoro non dipende dal percorso: $\oint\vec E\cdot d\vec l=0$ e $\vec E=-\nabla V$.

> [!question]- Q3. Come si definisce il vettore induzione elettrica?
> $$\vec D=\varepsilon_0\vec E+\vec P$$
> In un dielettrico lineare isotropo: $\vec D=\varepsilon_0\varepsilon_r\vec E=\varepsilon\vec E$.

> [!question]- Q4. Come si definiscono la costante dielettrica relativa e quella assoluta?
> $$\varepsilon_r=\frac{C}{C_0},\qquad \varepsilon=\varepsilon_0\varepsilon_r$$
> Il rapporto presuppone la stessa geometria e riempimento completo. La relativa è adimensionale; l'assoluta si misura in F/m.

> [!question]- Q5. Come cambia il campo se si riempie un condensatore scollegato con un dielettrico?
> La carica libera rimane costante; il campo diminuisce:
> $$E=\frac{E_0}{\varepsilon_r}$$
> Anche la tensione diminuisce dello stesso fattore, per geometria invariata.

> [!question]- Q6. Che cos'è la rigidità dielettrica?
> È il valore limite del campo elettrico oltre il quale può verificarsi una scarica e il materiale perde le sue proprietà isolanti. Si misura in V/m o kV/mm.

## 7. Schema mentale – generatore collegato o scollegato?

Approfondimento riepilogativo derivato dalle formule, per riempimento completo e geometria invariata.

| Grandezza | Scollegato ($Q$ fisso) | Collegato ($V$ fisso) |
|---|---|---|
| Capacità | $\varepsilon_r C_0$ | $\varepsilon_r C_0$ |
| Carica | $Q_0$ | $\varepsilon_r Q_0$ |
| Tensione | $V_0/\varepsilon_r$ | $V_0$ |
| Campo | $E_0/\varepsilon_r$ | $E_0$ |
| Energia del condensatore | $U_0/\varepsilon_r$ | $\varepsilon_r U_0$ |

## 8. Autovalutazione – esercizi aggiuntivi

> [!question]- 1. Due condensatori da 6 e 3 µF in serie sono alimentati a 12 V. Quanto valgono capacità, carica e tensioni?
> $C_{eq}=2\,\mu\mathrm F$, $Q=24\,\mu\mathrm C$, $V_1=4\,\mathrm V$, $V_2=8\,\mathrm V$.

> [!question]- 2. Un condensatore da 5 µF scollegato, carico a 20 V, viene riempito con un dielettrico di costante relativa 4. Quali sono capacità, tensione ed energia finali?
> $Q=100\,\mu\mathrm C$, $C'=20\,\mu\mathrm F$, $V'=5\,\mathrm V$, $U'=2.5\times10^{-4}\,\mathrm J$.

> [!question]- 3. Stesso condensatore dell'esercizio 2, ma con generatore collegato. Quanto valgono carica ed energia finali?
> $Q'=400\,\mu\mathrm C$, $U'=4\times10^{-3}\,\mathrm J$.

> [!question]- 4. Un dielettrico ha costante relativa 5 e campo interno di 2000 V/m. Calcola polarizzazione e induzione.
> $\chi_e=4$; $P=\varepsilon_0\cdot4\cdot2000\simeq7.08\times10^{-8}\,\mathrm{C/m^2}$; $D=\varepsilon_0\cdot5\cdot2000\simeq8.85\times10^{-8}\,\mathrm{C/m^2}$, entrambi paralleli al campo.

> [!question]- 5. Un condensatore piano ideale ha distanza di 0.5 mm e rigidità dielettrica di 10 kV/mm. Qual è il limite teorico di tensione?
> $V_m=E_md=5\,\mathrm{kV}$; è un limite teorico, non una tensione di esercizio raccomandata.

> [!question]- 6. Una lastra con costante relativa 3 occupa metà dell'area di un condensatore piano. Di quanto aumenta la capacità?
> Per $x=L/2$, $C/C_0=1+(3-1)/2=2$. La capacità raddoppia.

## 9. Checklist finale

- [ ] So riconoscere serie e parallelo dai nodi del circuito.
- [ ] So calcolare la capacità cilindrica e distinguere campo esatto e approssimato.
- [ ] So convertire microfarad, nanofarad, millimetri e kV/mm.
- [ ] Distinguo carica costante da tensione costante.
- [ ] So ricavare la forza sulla lastra dal gradiente dell'energia a carica fissa.
- [ ] So spiegare polarizzazione, induzione elettrica e rigidità dielettrica.
- [ ] So rifare i quattro esercizi senza consultare la soluzione.
- [ ] So rispondere ai sei quesiti delle dispense.

> [!success] Da ricordare
> Il dielettrico aumenta la capacità. In serie è comune la carica, in parallelo la tensione. Prima di usare una formula energetica, identifica quale grandezza rimane costante.
