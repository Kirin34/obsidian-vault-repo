## 1. Trasformazioni termodinamiche

Una **trasformazione termodinamica** è il passaggio di un sistema da uno stato iniziale a uno stato finale, attraverso la variazione dei suoi parametri di stato (pressione, volume e temperatura).

La termodinamica degli stati di equilibrio studia trasformazioni tra stati iniziali e finali entrambi di equilibrio.

Per modificare lo stato di un sistema inizialmente in equilibrio si possono effettuare scambi di **calore** o **lavoro** con l'ambiente.

### Trasformazioni quasi statiche
Una trasformazione è **quasi statica** quando il sistema passa attraverso una successione molto fitta di stati di equilibrio adiacenti.

### Trasformazioni cicliche
Una trasformazione è **ciclica** quando lo stato finale coincide con quello iniziale.

## 2. Trasformazioni reversibili e irreversibili

**Reversibile:** è possibile ripercorrere a ritroso tutti i passaggi della trasformazione e riportare il sistema perfettamente allo stato iniziale.

**Irreversibile:** non è possibile invertire perfettamente il processo. Può coinvolgere stati intermedi non di equilibrio oppure fenomeni dissipativi, come l'attrito.

Le trasformazioni reversibili costituiscono modelli ideali; i processi reali presentano irreversibilità.

## 3. Trasformazioni spontanee

Un sistema isolato che si trova inizialmente fuori equilibrio tende spontaneamente a raggiungere uno stato di equilibrio.

**Esempio 1 – Sbarretta metallica:** se le estremità sono inizialmente a temperature differenti, dopo aver isolato la sbarretta la temperatura tende a uniformarsi.

**Esempio 2 – Espansione libera:** un gas inizialmente confinato viene lasciato espandere in un volume vuoto. Raggiunge un nuovo equilibrio senza scambiare calore o lavoro.

L'espansione libera non è reversibile e non può essere descritta come successione di stati intermedi di equilibrio.

## 4. Lavoro nelle trasformazioni termodinamiche

Consideriamo un gas contenuto in un cilindro con pistone mobile.

Quando il gas si espande, esercita una forza sul pistone e compie lavoro.

$$
\delta L=F\,dh=P S\,dh=P\,dV
$$

Dove:
- $F$ = forza esercitata dal gas
- $dh$ = spostamento infinitesimo del pistone
- $P$ = pressione
- $S$ = superficie del pistone
- $dV=S\,dh$ = variazione infinitesima del volume

Per una trasformazione quasi statica:

$$
\boxed{L=\int_{V_1}^{V_2}P(V)\,dV}
$$

### Convenzione dei segni
- **Espansione:** $V_2>V_1$ e $L>0$; il gas compie lavoro sull'ambiente.
- **Compressione:** $V_2<V_1$ e $L<0$; l'ambiente compie lavoro sul gas.

Il lavoro dipende dal percorso seguito dalla trasformazione e non soltanto dagli stati iniziale e finale.

Per questo si usa $\delta L$ anziché $dL$: il lavoro non è, in generale, un differenziale esatto.

## 5. Diagramma pressione-volume (P-V)

Lo stato di equilibrio di un gas è descritto mediante pressione $P$, volume $V$ e temperatura $T$.

Nel diagramma $P-V$:
- Asse orizzontale: volume $V$
- Asse verticale: pressione $P$
- Ogni punto rappresenta uno stato di equilibrio.
- Una curva rappresenta una trasformazione quasi statica.

Il lavoro è rappresentato dall'**area con segno sotto la curva**:

$$
L=\int_A^B P\,dV
$$

Due percorsi differenti tra gli stessi stati possono produrre lavori differenti.

## 6. Trasformazioni particolari

### Isocora – Volume costante
Il volume rimane invariato:

$$
V=V_0
$$

$$
\boxed{L=0}
$$

Nel diagramma $P-V$ è una retta verticale.

### Isobara – Pressione costante
La pressione rimane costante:

$$
P=P_0
$$

Il lavoro è:

$$
\boxed{L=P_0(V_2-V_1)=P_0\Delta V}
$$

Nel diagramma $P-V$ è una retta orizzontale.

### Isoterma – Temperatura costante
La temperatura rimane costante:

$$
T=\text{costante}
$$

La forma della curva e l'espressione del lavoro dipendono dal sistema considerato. Per un gas perfetto la curva nel piano $P-V$ è un ramo di iperbole.

## 7. Esercizi svolti

### Esercizio 1 – Espansione contro la pressione atmosferica

**Dati:**
- Bombola: $100\,L$ a $20\,atm$
- Volume del cilindro: $2\,L$
- Pressione esterna: $1.013\times10^5\,Pa$

Il gas riempie lentamente il cilindro sollevando il pistone.

$$
L=P_{atm}\Delta V
$$

Convertiamo il volume:

$$
2\,L=2\times10^{-3}\,m^3
$$

$$
L=1.013\times10^5\times2\times10^{-3}
$$

$$
\boxed{L=202.6\,J}
$$

Il lavoro è positivo perché il gas si espande.

### Esercizio 2 – Compressione del gas

**Dati:**
- $V_i=10\,L$
- $V_f=8\,L$
- $P=1.013\times10^5\,Pa$

$$
\Delta V=8-10=-2\,L=-0.002\,m^3
$$

$$
L=P\Delta V
$$

$$
L=1.013\times10^5\times(-0.002)
$$

$$
\boxed{L=-202.6\,J}
$$

Il lavoro è negativo perché il gas viene compresso.

### Esercizio 3 – Pressione variabile

Un gas si espande in un palloncino con legge:

$$
P(V)=\frac{AV}{B}
$$

**Dati:**
- $A=1.5\,atm$
- $B=V_0=20\,L$
- $V_f=2V_0$

Il lavoro si calcola integrando:

$$
L=\int_{V_0}^{2V_0}\frac{AV}{B}\,dV
$$

$$
L=\frac{A}{2B}[V^2]_{V_0}^{2V_0}
$$

$$
L=\frac{A}{2B}(4V_0^2-V_0^2)
$$

Poiché $B=V_0$:

$$
L=\frac{3}{2}AV_0
$$

Convertendo in unità SI:

$$
L=\frac32(1.5\times101300)(0.020)
$$

$$
\boxed{L=4558.5\,J}
$$

## 8. Trasformazioni cicliche nel diagramma P-V

In una trasformazione ciclica il sistema torna allo stato iniziale.

Il lavoro totale corrisponde all'area con segno racchiusa dalla curva chiusa nel diagramma $P-V$.

- **Ciclo orario:** lavoro totale positivo.
- **Ciclo antiorario:** lavoro totale negativo.

## 9. Quesiti d'esame

**Q1. L'espansione libera di un gas nel vuoto è reversibile?**

No. Non può essere descritta mediante una successione di stati intermedi di equilibrio adiacenti.

**Q2. Quanto vale il lavoro di un gas che si espande a pressione costante $P$ di un volume $\Delta V$?**

$$
\boxed{L=P\Delta V}
$$

**Q3. Quanto vale il lavoro di un gas che percorre un ciclo orario nel diagramma $P-V$?**

È positivo ed è uguale all'area racchiusa dalla curva.

## 10. Formulario finale

| Trasformazione | Condizione | Lavoro |
|---|---|---|
| Generica quasi statica | $P=P(V)$ | $L=\int_{V_1}^{V_2}P\,dV$ |
| Isocora | $V$ costante | $L=0$ |
| Isobara | $P$ costante | $L=P\Delta V$ |
| Isoterma | $T$ costante | Dipende dal sistema |
| Ciclica | Stato finale = iniziale | Area con segno racchiusa nel piano $P-V$ |

### Da ricordare per l'esame

1. Il lavoro è positivo durante un'espansione e negativo durante una compressione.
2. Il lavoro dipende dal cammino della trasformazione.
3. In un'isocora il lavoro è nullo.
4. In un'isobara si usa $L=P\Delta V$.
5. Nel diagramma $P-V$ il lavoro è un'area con segno.
6. Una trasformazione quasi statica attraversa stati di equilibrio adiacenti.
7. L'espansione libera nel vuoto è irreversibile.
8. Un ciclo orario produce lavoro totale positivo.