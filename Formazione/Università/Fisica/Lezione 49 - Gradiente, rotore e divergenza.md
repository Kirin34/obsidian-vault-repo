## Campi e operatore nabla

Un campo assegna una grandezza a ogni punto dello spazio:

- **Scalare:** un valore, per esempio la temperatura $T(x,y,z)$.
- **Vettoriale:** un vettore, per esempio $\mathbf F(x,y,z)$.

In coordinate cartesiane:

$$
\nabla=\hat{\mathbf x}\frac{\partial}{\partial x}
+\hat{\mathbf y}\frac{\partial}{\partial y}
+\hat{\mathbf z}\frac{\partial}{\partial z}
$$

È un operatore differenziale: i simboli di prodotto indicano come le derivate agiscono sui campi.

| Operazione | Input | Output | Significato |
| --- | --- | --- | --- |
| $\nabla V$ | Scalare | Vettore | Massima crescita locale |
| $\nabla\cdot\mathbf F$ | Vettore | Scalare | Flusso uscente locale per volume |
| $\nabla\times\mathbf F$ | Vettore | Vettore | Circolazione locale per area |

## Flusso

Su una superficie orientata, $d\mathbf S=\hat{\mathbf n}\,dS$:

$$
\Phi=\int_\Sigma\mathbf F\cdot\hat{\mathbf n}\,dS
$$

Su una superficie chiusa la normale positiva è uscente. Per un campo uniforme su una superficie piana:

$$
\Phi=FS\cos\theta
$$

$\theta$ è l'angolo con la **normale**, non con il piano. Campo tangente alla superficie: flusso nullo.

## Gradiente

$$
\nabla V=\left(\frac{\partial V}{\partial x},\frac{\partial V}{\partial y},\frac{\partial V}{\partial z}\right)
$$

Il gradiente è perpendicolare alle superfici di livello $V=\text{costante}$, dove non nullo, e punta nella direzione di massima crescita.

$$
dV=\nabla V\cdot d\mathbf r
$$

**Teorema del gradiente:**

$$
\int_A^B\nabla V\cdot d\mathbf r=V(B)-V(A)
$$

L'integrale dipende solo dagli estremi; lungo un percorso chiuso è nullo. Un campo che è un gradiente è conservativo. In fisica si usa spesso la convenzione $\mathbf F=-\nabla U$, per cui il lavoro è $U(A)-U(B)$.

## Rotore e teorema di Stokes

Per $\mathbf F=(F_x,F_y,F_z)$:

$$
\nabla\times\mathbf F=
\left(
\frac{\partial F_z}{\partial y}-\frac{\partial F_y}{\partial z},
\frac{\partial F_x}{\partial z}-\frac{\partial F_z}{\partial x},
\frac{\partial F_y}{\partial x}-\frac{\partial F_x}{\partial y}
\right)
$$

Il rotore misura la tendenza locale alla circolazione. La sua componente normale è il limite della circuitazione per unità di area.

Il **teorema di Stokes** collega circuitazione sul bordo e flusso del rotore:

$$
\oint_{\partial\Sigma}\mathbf F\cdot d\mathbf r
=\int_\Sigma(\nabla\times\mathbf F)\cdot\hat{\mathbf n}\,dS
$$

L'orientazione del contorno e della normale deve seguire la regola della mano destra.

## Divergenza e teorema di Gauss

$$
\nabla\cdot\mathbf F=
\frac{\partial F_x}{\partial x}+\frac{\partial F_y}{\partial y}+\frac{\partial F_z}{\partial z}
$$

La divergenza misura il flusso netto uscente da un volume infinitesimo, diviso per il volume. Valori positivi indicano una sorgente locale di flusso, negativi un pozzo.

Il **teorema della divergenza**, o di Gauss, è:

$$
\oint_{\partial\mathcal V}\mathbf F\cdot\hat{\mathbf n}\,dS
=\int_{\mathcal V}\nabla\cdot\mathbf F\,dV
$$

## Campi irrotazionali e solenoidali

Un campo è **irrotazionale** se $\nabla\times\mathbf F=0$. Un campo conservativo è irrotazionale; il viceversa richiede, oltre alla regolarità, un dominio semplicemente connesso.

Un campo è **solenoidale** se $\nabla\cdot\mathbf F=0$. Il suo flusso attraverso ogni superficie chiusa che delimita un volume interamente nel dominio regolare è nullo.

Per campi sufficientemente regolari:

$$
\nabla\times(\nabla V)=0,\qquad
\nabla\cdot(\nabla\times\mathbf A)=0
$$

Un campo espresso come $\mathbf F=\nabla\times\mathbf A$ è quindi solenoidale; il viceversa vale localmente e richiede condizioni sul dominio per una rappresentazione globale.

Il potenziale scalare è definito a meno di una costante. Se $\mathbf F=\nabla\times\mathbf A$, aggiungere $\nabla\chi$ ad $\mathbf A$ non cambia $\mathbf F$.

## Esercizio svolto: flusso gravitazionale

**Traccia.** Una massa puntiforme $M$ è all'origine. Calcolare il flusso del suo campo gravitazionale su una sfera di raggio $R$ centrata nell'origine.

**Soluzione.** Con $\hat{\mathbf r}$ diretto verso l'esterno:

$$
\mathbf g=-\frac{GM}{r^2}\hat{\mathbf r}
$$

Sulla sfera il modulo è costante, ma il campo è **entrante**, opposto alla normale uscente:

$$
\Phi_g=-\frac{GM}{R^2}\,4\pi R^2=-4\pi GM
$$

Il risultato non dipende dal raggio ed è negativo. Il campo è singolare nell'origine: la divergenza nulla per $r>0$ non implica flusso nullo su una sfera che racchiude la massa.

> [!note] Precisazioni alle slide
> Il campo gravitazionale di una massa positiva è diretto verso la massa. Inoltre “rotore nullo implica conservatività” richiede le opportune condizioni sul dominio.

## Ripasso rapido

- Gradiente: scalare $\to$ vettore.
- Divergenza: vettore $\to$ scalare.
- Rotore: vettore $\to$ vettore.
- Stokes: circuitazione = flusso del rotore.
- Gauss: flusso chiuso = integrale della divergenza sul volume.

Fonte: `INIG17_2417a_49.pdf`.
