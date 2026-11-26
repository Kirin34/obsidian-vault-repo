## Perché serve il secondo principio

Il primo principio esprime la conservazione dell'energia, ma non stabilisce quali trasformazioni avvengano spontaneamente. Il secondo principio ne descrive il **verso**: per esempio, il calore passa spontaneamente da un corpo caldo a uno freddo.

## Entropia

L'entropia $S$ è una **funzione di stato**: la sua variazione dipende soltanto dagli stati iniziale e finale.

$$
\Delta S=S_B-S_A=\int_A^B\frac{\delta Q_{\mathrm{rev}}}{T}
$$

L'unità di misura è J/K. Il percorso usato per calcolare l'integrale deve essere reversibile, anche quando il processo reale è irreversibile.

Per un'isoterma reversibile:

$$
\Delta S=\frac{Q_{\mathrm{rev}}}{T}
$$

Non si può applicare automaticamente $\Delta S=Q/T$ a qualsiasi processo irreversibile.

### Entropia di un gas ideale

Con $C_V$ costante:

$$
\Delta S=nC_V\ln\frac{T_f}{T_i}+nR\ln\frac{V_f}{V_i}
$$

La formula vale fra stati di equilibrio anche se il processo effettivo è irreversibile. Una forma equivalente è:

$$
\Delta S=nC_P\ln\frac{T_f}{T_i}-nR\ln\frac{P_f}{P_i}
$$

| Trasformazione del gas ideale | Variazione di entropia |
| --- | --- |
| Isocora | $nC_V\ln(T_f/T_i)$ |
| Isobara | $nC_P\ln(T_f/T_i)$ |
| Isoterma | $nR\ln(V_f/V_i)$ |
| Adiabatica reversibile | $0$ |
| Ciclo completo | $0$, perché il sistema torna allo stato iniziale |

Un'espansione libera adiabatica di un gas ideale ha $Q=L=0$ e $T_f=T_i$, ma $\Delta S=nR\ln(V_f/V_i)>0$: **adiabatico non significa sempre isoentropico**.

## Secondo principio in termini di entropia

Per un sistema isolato:

$$
\Delta S_{\mathrm{isolato}}\geq0
$$

- Trasformazione reversibile: $\Delta S=0$.
- Trasformazione irreversibile: $\Delta S>0$.

L'entropia di un singolo sistema può diminuire se cede calore; va considerato il bilancio complessivo:

$$
\Delta S_{\mathrm{tot}}=\Delta S_{\mathrm{sistema}}+\Delta S_{\mathrm{ambiente}}\geq0
$$

Per un calore $Q>0$ trasferito da una sorgente calda a una fredda:

$$
\Delta S_{\mathrm{tot}}=-\frac{Q}{T_h}+\frac{Q}{T_c}>0
\qquad (T_h>T_c)
$$

### Enunciati classici

**Kelvin-Planck:** è impossibile costruire una macchina ciclica il cui unico risultato sia assorbire calore da una sola sorgente e convertirlo interamente in lavoro.

**Clausius:** è impossibile un processo il cui unico risultato sia trasferire calore da un corpo freddo a uno caldo.

La parola **unico** è decisiva: un frigorifero trasferisce calore dal freddo al caldo, ma richiede lavoro esterno.

## Macchine termiche e rendimento

In un ciclo completo $\Delta U=0$, quindi il lavoro netto prodotto equivale al calore netto assorbito.

Indicando con $Q_h>0$ il calore assorbito e con $|Q_c|$ il modulo di quello ceduto:

$$
L=Q_h-|Q_c|,\qquad
\eta=\frac{L}{Q_h}=1-\frac{|Q_c|}{Q_h}
$$

Nel piano $P$-$V$ un ciclo motore è percorso in senso orario; il lavoro netto è l'area racchiusa.

## Ciclo di Carnot

È un ciclo completamente reversibile fra due sorgenti a temperature $T_h>T_c$.

| Fase | Trasformazione | Calore | Effetto |
| --- | --- | --- | --- |
| $A\to B$ | Espansione isoterma a $T_h$ | Assorbito | Il gas compie lavoro |
| $B\to C$ | Espansione adiabatica reversibile | $0$ | La temperatura scende a $T_c$ |
| $C\to D$ | Compressione isoterma a $T_c$ | Ceduto | Il gas subisce lavoro |
| $D\to A$ | Compressione adiabatica reversibile | $0$ | La temperatura risale a $T_h$ |

Per le due isoterme di un gas ideale:

$$
Q_h=nRT_h\ln\frac{V_B}{V_A},\qquad
|Q_c|=nRT_c\ln\frac{V_C}{V_D}
$$

Le adiabatiche impongono $V_B/V_A=V_C/V_D$. Il bilancio entropico reversibile dà:

$$
\frac{Q_h}{T_h}=\frac{|Q_c|}{T_c}
$$

Quindi:

$$
\boxed{\eta_C=1-\frac{T_c}{T_h}}
$$

Le temperature vanno sempre espresse **in kelvin**. Il rendimento dipende soltanto dalle temperature delle sorgenti.

Il teorema di Carnot stabilisce che nessuna macchina operante fra le stesse due sorgenti può superare questo rendimento:

$$
\eta\leq\eta_C
$$

## Frigorifero e pompa di calore

Il ciclo frigorifero usa lavoro per trasferire calore dalla sorgente fredda a quella calda. Usando quantità tutte positive:

$$
Q_h=Q_c+L_{\mathrm{in}}
$$

Il **coefficiente di prestazione del frigorifero** è:

$$
\mathrm{COP}_{\mathrm{frigo}}=\frac{Q_c}{L_{\mathrm{in}}},\qquad
\mathrm{COP}_{\mathrm{frigo,C}}=\frac{T_c}{T_h-T_c}
$$

Per la **pompa di calore**, l'effetto utile è il calore fornito all'ambiente caldo:

$$
\mathrm{COP}_{\mathrm{pompa}}=\frac{Q_h}{L_{\mathrm{in}}},\qquad
\mathrm{COP}_{\mathrm{pompa,C}}=\frac{T_h}{T_h-T_c}
$$

Il COP può superare 1 perché la macchina trasferisce calore oltre all'energia fornita come lavoro.

## Esercizi svolti

Convenzione: $Q>0$ se assorbito, $L>0$ se compiuto dal gas, $\Delta U=Q-L$.

### 1. Moli da una variazione di entropia

**Traccia.** Espansione isoterma reversibile a $320$ K da $1.40$ L a $3.20$ L; $\Delta S=20.0$ J/K. Quante moli sono presenti?

**Soluzione.**

$$
n=\frac{\Delta S}{R\ln(V_f/V_i)}
=\frac{20.0}{8.314\ln(3.20/1.40)}\simeq2.91\,\mathrm{mol}
$$

### 2. Ciclo rettangolare di un gas monoatomico

**Traccia.** Una mole compie un ciclo orario con $A=(V_A,P_A)$, $B=(V_A,2P_A)$, $C=(2V_A,2P_A)$ e $D=(2V_A,P_A)$. Sono dati $P_A=1$ atm e $V_A=0.0225$ m³. Trovare lavoro netto, calore assorbito lungo $ABC$, rendimento e confronto con Carnot.

**Soluzione.** Il lavoro è l'area del rettangolo:

$$
L=(2P_A-P_A)(2V_A-V_A)=P_AV_A\simeq2.28\,\mathrm{kJ}
$$

Da $PV=nRT$: $T_B=2T_A$ e $T_C=4T_A$. Quindi:

$$
Q_{AB}=\frac32P_AV_A,\qquad Q_{BC}=5P_AV_A
$$

$$
Q_{\mathrm{ass}}=\frac{13}{2}P_AV_A\simeq14.82\,\mathrm{kJ},
\qquad\eta=\frac2{13}\simeq15.4\%
$$

Le temperature estreme sono $T_A$ e $T_C=4T_A$:

$$
\eta_C=1-\frac{T_A}{T_C}=\frac34=75\%,\qquad
\frac{\eta_C}{\eta}=\frac{39}{8}=4.875
$$

### 3. Espansione isobara seguita da adiabatica

**Traccia.** Due moli di gas monoatomico passano da $A$ a $B$ con un'espansione isobara e da $B$ a $C$ con un'espansione adiabatica reversibile. $T_A=T_C=18\,^{\circ}\mathrm C$, $P_A=2\cdot10^5$ Pa e $V_B=2V_A$. Trovare gli stati e il calore totale.

**Soluzione.** $\gamma=5/3$, $T_A=T_C=291.15$ K. Dall'isobara $T_B=2T_A=582.30$ K.

$$
V_A=\frac{nRT_A}{P_A}\simeq0.02421\,\mathrm{m^3},\qquad V_B=2V_A
$$

L'adiabatica impone $T_BV_B^{2/3}=T_CV_C^{2/3}$:

$$
V_C=2^{3/2}V_B\simeq0.1369\,\mathrm{m^3},\qquad
P_C=\frac{nRT_C}{V_C}\simeq3.54\cdot10^4\,\mathrm{Pa}
$$

| Stato | $P$ (Pa) | $V$ (m³) | $T$ (K) |
| --- | --- | --- | --- |
| A | $2.00\cdot10^5$ | $0.02421$ | $291.15$ |
| B | $2.00\cdot10^5$ | $0.04841$ | $582.30$ |
| C | $3.54\cdot10^4$ | $0.1369$ | $291.15$ |

Nel piano $P$-$V$, $AB$ è un segmento orizzontale verso destra; $BC$ è un'adiabatica discendente verso destra.

$$
Q_{AC}=Q_{AB}=n\frac52R(T_B-T_A)\simeq12.10\,\mathrm{kJ}
$$

> [!note] Correzione alle slide
> Il dato iniziale indica $18\,^{\circ}\mathrm C$. La pressione finale è circa $3.54\cdot10^4$ Pa, non $0.35$ Pa.

### 4. Ciclo con isocora, isoterma e isobara

**Traccia.** Gas monoatomico in $A$: $V_A=5.00$ L, $P_A=1$ atm, $T_A=300$ K. Viene riscaldato a volume costante fino a $P_B=3$ atm, poi si espande isotermicamente fino a $P_C=1$ atm e torna ad $A$ con una compressione isobara. Trovare stati, calore, lavoro e variazione di energia interna.

**Soluzione.**

$$
n=\frac{P_AV_A}{RT_A}\simeq0.2031\,\mathrm{mol}
$$

| Stato | Pressione | Volume | Temperatura |
| --- | --- | --- | --- |
| A | $1$ atm | $5$ L | $300$ K |
| B | $3$ atm | $5$ L | $900$ K |
| C | $1$ atm | $15$ L | $900$ K |

Nel piano $P$-$V$: $AB$ verticale verso l'alto, $BC$ iperbole verso destra, $CA$ orizzontale verso sinistra.

Si usano $\Delta U=\frac32nR\Delta T$, $L_{BC}=nRT_B\ln3$ e $L_{CA}=P_A(V_A-V_C)$.

| Tratto | $L$ (kJ) | $\Delta U$ (kJ) | $Q$ (kJ) |
| --- | --- | --- | --- |
| $A\to B$ | $0$ | $+1.520$ | $+1.520$ |
| $B\to C$ | $+1.670$ | $0$ | $+1.670$ |
| $C\to A$ | $-1.013$ | $-1.520$ | $-2.533$ |
| Ciclo | $+0.657$ | $0$ | $+0.657$ |

### 5. Ciclo Otto

**Traccia.** Ciclo con due isocore ($1\to2$, $3\to4$) e due adiabatiche reversibili ($2\to3$, $4\to1$). Il rapporto di compressione è $r=V_4/V_1=4$ e $P_2=3P_1$. Esprimere pressioni, temperature e rendimento in funzione di $P_1$, $T_1$ e $\gamma$; confrontare con Carnot.

**Soluzione.** Dalle isocore $P/T$ è costante; dalle adiabatiche $PV^\gamma$ e $TV^{\gamma-1}$ sono costanti.

| Stato | Volume | Pressione | Temperatura |
| --- | --- | --- | --- |
| 1 | $V_1$ | $P_1$ | $T_1$ |
| 2 | $V_1$ | $3P_1$ | $3T_1$ |
| 3 | $rV_1$ | $3P_1r^{-\gamma}$ | $3T_1r^{1-\gamma}$ |
| 4 | $rV_1$ | $P_1r^{-\gamma}$ | $T_1r^{1-\gamma}$ |

Il calore viene scambiato soltanto nelle isocore:

$$
Q_{\mathrm{ass}}=nC_V(T_2-T_1),\qquad
|Q_{\mathrm{ced}}|=nC_V(T_3-T_4)
$$

$$
\eta_{\mathrm{Otto}}=1-\frac1{r^{\gamma-1}},\qquad
\eta_C=1-\frac{T_4}{T_2}=1-\frac1{3r^{\gamma-1}}
$$

Pertanto $\eta_C>\eta_{\mathrm{Otto}}$ per le stesse temperature estreme.

### 6. Riconoscere il gas dalle adiabatiche

**Traccia.** Una mole compie un ciclo con isoterme $AB$ e $CD$ e adiabatiche reversibili $BC$ e $DA$. Sono dati $V_B=2V_A$, $V_D=8V_A$, $V_C=16V_A$ e $P_D=P_A/32$. Trovare tipo di gas e rendimento.

**Soluzione.** Dall'adiabatica $DA$:

$$
P_AV_A^\gamma=P_DV_D^\gamma
\quad\Rightarrow\quad 8^\gamma=32
\quad\Rightarrow\quad\gamma=\frac53
$$

Il gas è **monoatomico** nel modello studiato. Le temperature delle isoterme soddisfano:

$$
\frac{T_c}{T_h}=\frac{P_DV_D}{P_AV_A}=\frac8{32}=\frac14
$$

Essendo un ciclo di Carnot:

$$
\eta=1-\frac{T_c}{T_h}=\frac34=75\%
$$

## Metodo per un'espansione con legge $P(V)$ assegnata

Per una mole di gas monoatomico, noti $P_i$, $T_i$, $V_f$ e la legge della trasformazione:

$$
V_i=\frac{RT_i}{P_i},\qquad P_f=P(V_f),\qquad T_f=\frac{P_fV_f}{R}
$$

$$
L=\int_{V_i}^{V_f}P(V)\,dV,\qquad
\Delta S=\frac32R\ln\frac{T_f}{T_i}+R\ln\frac{V_f}{V_i}
$$

Per il lavoro occorre conoscere il percorso $P(V)$; per l'entropia bastano gli stati estremi. Se $P$ è in kPa e $V$ in m³, l'integrale del lavoro restituisce kJ.

## Domande di ripasso

1. **Come si definisce $\Delta S$?** Come integrale di $\delta Q_{\mathrm{rev}}/T$ lungo un percorso reversibile fra gli stessi stati.
2. **Cosa accade all'entropia di un sistema isolato?** Non diminuisce: resta costante nei processi reversibili e aumenta in quelli irreversibili.
3. **L'entropia del fluido torna al valore iniziale dopo un ciclo reale?** Sì; l'aumento di entropia complessiva riguarda anche l'ambiente.
4. **Da cosa dipende il rendimento di Carnot?** Soltanto dalle temperature assolute delle due sorgenti.
5. **Perché il COP può superare 1?** Perché il lavoro serve a trasferire calore fra due ambienti.

Fonte: slide della lezione 40, `INIG17_2417a_40.pdf`. Notazione dei calori e risultati numerici uniformati.
