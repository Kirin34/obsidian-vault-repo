---
lezione: 57
materia: Fisica
argomento: Elettrostatica
tags: [fisica, elettrostatica, condensatori, capacita, circuiti]
---

# Lezione 57 – I condensatori

> [!abstract] Obiettivi
> Comprendere la capacità dei condensatori, le geometrie principali, i collegamenti in serie e parallelo e la redistribuzione della carica.

**Fonte:** dispense eCampus, lezione 57, 24 pagine.

**Prerequisiti:** [[Lezione 53 - Il teorema di Gauss]], [[Lezione 54 - Il potenziale elettrostatico]], [[Lezione 56 - Conduttori e capacità elettrica]].

## 1. Il condensatore (p. 3)

Un **condensatore** è un sistema di due conduttori, chiamati **armature**, in condizioni di induzione completa. Alla carica $+Q$ su un'armatura corrisponde una carica $-Q$ sulla superficie affacciata dell'altra. La carica del condensatore indica il modulo della carica su una armatura, non la somma algebrica delle due.

Le figure di p. 3 illustrano tre geometrie: sferica (sfere concentriche), cilindrica (cilindri coassiali) e piana (piastre parallele molto ravvicinate).

## 2. Capacità elettrica (p. 4)

> [!important] Definizione fondamentale
> $$\boxed{C=\frac{Q}{\Delta V}}$$
> $Q$ è il modulo della carica e $\Delta V$ è la differenza di potenziale tra armatura positiva e negativa.

La capacità dipende dalla geometria e dal mezzo isolante, non dalla carica o dalla tensione nel modello lineare.

$$Q=C\Delta V,\qquad \Delta V=Q/C$$

L'unità di misura è il **farad**: $1\,\mathrm F=1\,\mathrm{C/V}$.

| Unità | Valore in F |
|---|---:|
| mF | $10^{-3}$ |
| µF | $10^{-6}$ |
| nF | $10^{-9}$ |
| pF | $10^{-12}$ |

### Derivazione dai coefficienti di potenziale

Per due conduttori:

$$\begin{cases}V_1=p_{11}Q_1+p_{12}Q_2\\V_2=p_{21}Q_1+p_{22}Q_2\end{cases}$$

Con seconda armatura a terra, $Q_1=Q$, $Q_2=-Q$, $p_{12}=p_{21}$. Sottraendo le equazioni:

$$\Delta V=(p_{11}+p_{22}-2p_{12})Q$$
$$C=\frac1{p_{11}+p_{22}-2p_{12}}$$

## 3. Condensatori in parallelo (pp. 5–6, 16)

Le armature sono collegate a coppie agli stessi due nodi, perciò la tensione è comune.

```text
      ┌──|| C1──┐
 A ───┤         ├─── B
      └──|| C2──┘
```

$$\Delta V_1=\Delta V_2=\Delta V$$
$$Q_1=C_1\Delta V,\quad Q_2=C_2\Delta V$$
$$Q_{tot}=(C_1+C_2)\Delta V$$

Per N condensatori:

$$\boxed{C_{eq}=\sum_{i=1}^N C_i}$$

> [!tip] In parallelo
> Stessa tensione, cariche che si sommano. La capacità equivalente è maggiore di ogni singola capacità (per almeno due capacità positive).

## 4. Condensatori in serie (pp. 8–9, 17)

```text
 A ──|| C1── C ──|| C2── B
```

Il nodo intermedio isolato e inizialmente neutro ha cariche uguali e opposte sulle sue estremità. Le armature dei due condensatori portano lo stesso modulo di carica.

$$Q_1=Q_2=Q$$
$$\Delta V=V_A-V_B=(V_A-V_C)+(V_C-V_B)=\frac Q{C_1}+\frac Q{C_2}$$

$$\boxed{\frac1{C_{eq}}=\sum_{i=1}^N\frac1{C_i}}$$

Per due condensatori:

$$\boxed{C_{eq}=\frac{C_1C_2}{C_1+C_2}}$$

> [!tip] In serie
> Stessa carica, tensioni che si sommano. Il condensatore più piccolo ha la tensione maggiore. La capacità equivalente è inferiore alla più piccola capacità individuale.

| Proprietà | Serie | Parallelo |
|---|---|---|
| Grandezza comune | $Q$ | $\Delta V$ |
| Grandezza additiva | Tensioni | Cariche |
| N condensatori identici | $C/N$ | $NC$ |

## 5. Condensatore sferico (p. 10)

Armatura interna di raggio $R_1$, guscio esterno con raggio interno $R_2>R_1$, posto a terra. Nel vuoto tra le armature il campo è radiale e, per Gauss:

$$\vec E(r)=\frac{Q}{4\pi\varepsilon_0r^2}\hat r$$
$$\Delta V=\int_{R_1}^{R_2}\frac{Q}{4\pi\varepsilon_0r^2}\,dr=\frac{Q}{4\pi\varepsilon_0}\left(\frac1{R_1}-\frac1{R_2}\right)$$
$$\boxed{C=4\pi\varepsilon_0\frac{R_1R_2}{R_2-R_1}}$$

**Deduzione utile:** per $R_2\to\infty$ si ritrova la capacità della sfera isolata, $C=4\pi\varepsilon_0R_1$.

## 6. Condensatore piano (pp. 11, 15)

Due armature parallele di area $S$ distano $d$, molto minore delle loro dimensioni trasversali. Lontano dai bordi, il campo è uniforme e diretto dalla piastra positiva a quella negativa.

$$\sigma=Q/S,\qquad E=\frac{\sigma}{\varepsilon_0}=\frac Q{\varepsilon_0S}$$
$$\Delta V=Ed=\frac{Qd}{\varepsilon_0S}$$
$$\boxed{C=\varepsilon_0\frac Sd}$$

$\varepsilon_0\simeq8.854\times10^{-12}\,\mathrm{F/m}$. La p. 15 riporta anche il caso del dielettrico omogeneo che riempie l'intercapedine:

$$C=\varepsilon_0\varepsilon_r\frac Sd$$

La capacità aumenta con l'area e diminuisce con la distanza. Le linee curve nella figura di p. 15 mostrano gli effetti di bordo, trascurati nella formula ideale.

> [!warning] Fattore 2
> Un piano isolante infinito produce $E=\sigma/(2\varepsilon_0)$ su ciascun lato. Tra le due armature opposte i contributi si sommano: $E=\sigma/\varepsilon_0$.

## 7. Esercizi svolti delle dispense

### Esercizio 1 – Condensatore cilindrico (pp. 12–13)

Due cilindri coassiali di raggi $R_1<R_2$ e altezza $h$, trascurando gli effetti alle estremità. Si richiede la capacità generale e per intercapedine sottile.

Con densità lineare $\lambda=Q/h$, Gauss su un cilindro di lunghezza $\ell$ dà:

$$E(r)2\pi r\ell=\frac{\lambda\ell}{\varepsilon_0}\quad\Rightarrow\quad E(r)=\frac{\lambda}{2\pi\varepsilon_0r}$$
$$\Delta V=\int_{R_1}^{R_2}E(r)\,dr=\frac Q{2\pi\varepsilon_0h}\ln\frac{R_2}{R_1}$$
$$\boxed{C=\frac{2\pi\varepsilon_0h}{\ln(R_2/R_1)}}$$

Se $d=R_2-R_1\ll R_1$, usando $\ln(1+x)\simeq x$:

$$\ln\frac{R_2}{R_1}=\ln\left(1+\frac d{R_1}\right)\simeq\frac d{R_1}$$
$$C\simeq\frac{2\pi\varepsilon_0hR_1}{d}=\frac{\varepsilon_0S}{d}$$

con $S\simeq2\pi R_1h$. Si ritrova la struttura della capacità piana. A p. 15 è riportata la stessa approssimazione con il fattore $\varepsilon_r$.

### Esercizio 2 – Tre condensatori in serie (pp. 18–19)

**Dati:** $V_A-V_B=100\,\mathrm V$, $C_{eq}=100\,\mathrm{pF}$. Le cadute cumulative da A sono 50 V al nodo C e 70 V al nodo D, come si deduce dalla soluzione.

```text
 A ──|| C1── C ──|| C2── D ──|| C3── B
       50 V       20 V        30 V
```

**1. Carica comune:**

$$Q=C_{eq}\Delta V=100\times10^{-12}\cdot100=10^{-8}\,\mathrm C=10\,\mathrm{nC}$$

**2. Cadute di tensione:**

$$\Delta V_1=50\,\mathrm V,\quad \Delta V_2=70-50=20\,\mathrm V,\quad \Delta V_3=100-70=30\,\mathrm V$$

**3. Capacità:**

$$C_1=\frac{10^{-8}}{50}=200\,\mathrm{pF}$$
$$C_2=\frac{10^{-8}}{20}=500\,\mathrm{pF}$$
$$C_3=\frac{10^{-8}}{30}\simeq333.3\,\mathrm{pF}$$

**Verifica:** $1/200+1/500+1/(1000/3)=0.01\,\mathrm{pF}^{-1}$, quindi $C_{eq}=100\,\mathrm{pF}$.

> [!warning] Correzione delle dispense
> A p. 18 il risultato riportato per la carica è $10^{-18}\,\mathrm C$: non è coerente con i dati. Il valore corretto è $10^{-8}\,\mathrm C$, usato anche nella soluzione a p. 19. La notazione dei potenziali intermedi è ambigua: qui 50 e 70 V sono interpretati come cadute cumulative da A, coerentemente con i risultati della dispensa. Le capacità si ricavano usando cadute positive.

### Esercizio 3 – Redistribuzione della carica (pp. 21–22)

**Dati:** $V_0=12\,\mathrm V$, $C_1=4\,\mu\mathrm F$, $C_2=6\,\mu\mathrm F$, $C_3=3\,\mu\mathrm F$.

Nel circuito di p. 21, con l'interruttore in A il generatore carica solo $C_1$. In B il generatore è scollegato: $C_1$ è in parallelo alla serie $C_2$–$C_3$.

**1. Carica iniziale:** $Q_0=C_1V_0=48\,\mu\mathrm C$.

**2. Capacità equivalente della serie:**

$$C_{23}=\frac{6\cdot3}{6+3}=2\,\mu\mathrm F$$

**3. Capacità finale:** $C_{eq}=C_1+C_{23}=6\,\mu\mathrm F$.

**4. Conservazione della carica sul nodo positivo isolato:**

$$Q_0=Q_1+Q_2,\qquad Q_2=Q_3$$
$$V_f=Q_0/C_{eq}=48/6=8\,\mathrm V$$

**5. Cariche finali:**

$$\boxed{Q_1=32\,\mu\mathrm C,\qquad Q_2=Q_3=16\,\mu\mathrm C}$$

**Verifica aggiuntiva:** $V_1=8\,\mathrm V$, $V_2=16/6\simeq2.67\,\mathrm V$, $V_3=16/3\simeq5.33\,\mathrm V$. Quindi $V_1=V_2+V_3$.

Metodo algebrico della dispensa:

$$\frac{Q_1}{C_1}=\frac{Q_2}{C_2}+\frac{Q_2}{C_3}$$
$$Q_2=\frac{C_1V_0}{1+C_1\frac{C_2+C_3}{C_2C_3}}$$

> [!important] Non sommare Q2 e Q3 nella conservazione della carica
> Il nodo intermedio è neutro; Q2 e Q3 sono lo stesso modulo di carica in serie. Si conserva la carica netta del nodo isolato, non la somma dei moduli di tutte le armature.

## 8. Formulario riepilogativo

| Argomento | Formula |
|---|---|
| Capacità | $C=Q/\Delta V$ |
| Parallelo | $C_{eq}=\sum_i C_i$ |
| Serie | $1/C_{eq}=\sum_i 1/C_i$ |
| Serie di due | $C_{eq}=C_1C_2/(C_1+C_2)$ |
| Piano nel vuoto | $C=\varepsilon_0 S/d$ |
| Piano con dielettrico | $C=\varepsilon_0\varepsilon_r S/d$ |
| Sferico | $C=4\pi\varepsilon_0R_1R_2/(R_2-R_1)$ |
| Cilindrico | $C=2\pi\varepsilon_0h/\ln(R_2/R_1)$ |
| Cilindrico sottile | $C\simeq\varepsilon_0 2\pi Rh/d$ |
| Campo tra piastre | $E=Q/(\varepsilon_0 S)$ |

## 9. Quesiti d'esame (pp. 23–24)

> [!question]- Q1. Cosa è un condensatore?
> Un sistema di due conduttori, chiamati armature, in condizioni di induzione completa.

> [!question]- Q2. Come è definita la capacità? Qual è quella di un condensatore piano?
> $$C=\frac Q{\Delta V}$$
> Dipende dalla geometria e dal mezzo. Per due piastre nel vuoto, trascurando gli effetti di bordo:
> $$C=\varepsilon_0\frac Sd$$
> Si misura in farad.

> [!question]- Q3. Come si calcola la capacità equivalente in serie e in parallelo?
> Serie: $1/C_{eq}=1/C_1+1/C_2$, con la stessa carica. Parallelo: $C_{eq}=C_1+C_2$, con la stessa differenza di potenziale.

## 10. Autovalutazione – esercizi aggiuntivi

Questi esercizi sono integrativi, non sono presenti nelle dispense.

> [!question]- 1. Un condensatore da 5 µF è sottoposto a 12 V. Quanto vale Q?
> $Q=CV=5\cdot12=60\,\mu\mathrm C$.

> [!question]- 2. Due condensatori da 3 µF e 6 µF sono in parallelo a 10 V. Capacità e cariche?
> $C_{eq}=9\,\mu\mathrm F$. $Q_1=30\,\mu\mathrm C$, $Q_2=60\,\mu\mathrm C$, $Q_{tot}=90\,\mu\mathrm C$.

> [!question]- 3. Gli stessi condensatori sono in serie a 12 V. Quanto valgono capacità, carica e tensioni?
> $C_{eq}=2\,\mu\mathrm F$. $Q=24\,\mu\mathrm C$. $V_1=8\,\mathrm V$, $V_2=4\,\mathrm V$.

> [!question]- 4. Un condensatore piano nel vuoto ha area 0,02 m² e distanza 1 mm. Capacità?
> $C=8.854\times10^{-12}\cdot0.02/10^{-3}=1.77\times10^{-10}\,\mathrm F\simeq177\,\mathrm{pF}$.

> [!question]- 5. In un condensatore sferico R1 = 2 cm e R2 = 4 cm. Capacità nel vuoto?
> $C=4\pi\varepsilon_0(0.02\cdot0.04)/(0.04-0.02)\simeq4.45\,\mathrm{pF}$.

> [!question]- 6. Un condensatore da 8 µF carico a 10 V viene scollegato dal generatore e collegato in parallelo a uno scarico da 12 µF. Tensione e cariche finali?
> $Q_0=80\,\mu\mathrm C$, $C_{eq}=20\,\mu\mathrm F$, $V_f=4\,\mathrm V$. $Q_1=32\,\mu\mathrm C$, $Q_2=48\,\mu\mathrm C$.

## 11. Errori da evitare

- Confondere le regole di serie e parallelo.
- Sommare le cariche di condensatori in serie come se fossero in parallelo.
- Confondere il potenziale di un nodo con la tensione ai capi del condensatore.
- Dimenticare le conversioni di pF, nF, µF e centimetri.
- Usare la formula cilindrica approssimata quando l'intercapedine non è sottile.
- Applicare il campo uniforme del condensatore piano anche ai bordi.
- Assumere che la tensione resti quella del generatore dopo averlo scollegato.

## 12. Checklist di ripasso

- [ ] So definire condensatore, armature e induzione completa.
- [ ] Conosco $C=Q/\Delta V$ e l'unità di misura.
- [ ] Distinguo serie e parallelo osservando i nodi.
- [ ] So ricavare la capacità di un condensatore piano, sferico e cilindrico.
- [ ] So usare l'approssimazione logaritmica per cilindri vicini.
- [ ] So calcolare tensioni e cariche nei circuiti misti.
- [ ] So applicare la conservazione della carica quando il generatore viene scollegato.
- [ ] Ho rifatto autonomamente i tre esercizi delle dispense.

> [!summary] Da ricordare
> In serie è uguale il modulo di carica di ciascun condensatore (nodi intermedi inizialmente neutri); in parallelo è comune la tensione. Dopo aver scollegato il generatore si conserva la carica netta di ciascun nodo conduttore isolato. La capacità dipende dalla geometria e dal mezzo.
