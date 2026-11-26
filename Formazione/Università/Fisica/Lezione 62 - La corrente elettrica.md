---
title: "Lezione 62 - La corrente elettrica"
lezione: 62
materia: Fisica
argomento: Elettrodinamica
tags: [fisica, elettrodinamica, corrente-elettrica, ecampus]
---
# Lezione 62 – La corrente elettrica

> [!abstract] Obiettivo
> Comprendere il moto ordinato delle cariche, la densità di corrente e la conservazione della carica, fino alla sua formulazione locale mediante l'equazione di continuità.

**Fonte:** dispense eCampus, lezione 62, 21 pagine. Collegamenti: [[Lezione 51 - Il campo elettrico]], [[Lezione 53 - Il teorema di Gauss]], [[Lezione 56 - Conduttori e capacità elettrica]], [[Lezione 61 - Ripasso elettrostatica]].

## 1. Conduzione e corrente elettrica (pp. 3–4)

Nei metalli gli ioni positivi sono legati al reticolo cristallino, mentre gli elettroni di conduzione possono muoversi. In equilibrio elettrostatico il loro moto microscopico è disordinato e la velocità media vettoriale è nulla. Non si osserva quindi una corrente macroscopica.

Applicando una differenza di potenziale si genera un campo elettrico che imprime una direzione privilegiata al movimento delle cariche. La velocità media risultante è chiamata **velocità di deriva** $\vec v_d$.

$$\vec F=q\vec E$$

- Cariche positive: deriva concorde al campo nella conduzione ordinaria.
- Elettroni: deriva opposta al campo.
- Il verso convenzionale della corrente è quello del movimento di cariche positive.

La conduzione è possibile anche nei liquidi e nei gas; le dispense ricordano inoltre isolanti, semiconduttori e superconduttori.

> [!important] Moto microscopico e macroscopico
> La velocità di deriva non coincide con la velocità istantanea dei singoli elettroni. È una media vettoriale del loro movimento.

## 2. Intensità di corrente (pp. 5–6)

L'intensità di corrente è la quantità di carica netta che attraversa una superficie orientata nell'unità di tempo:

$$i=\lim_{\Delta t\to0}\frac{\Delta q}{\Delta t}=\frac{dq}{dt}$$

È una grandezza scalare con segno riferito all'orientazione scelta. Vale anche per correnti variabili nel tempo.

$$1\ \mathrm A=1\ \mathrm{C/s}$$

L'intensità di corrente è una delle sette grandezze fondamentali del SI; la carica è derivata: $[Q]=[I][T]$.

Per corrente costante:

$$\Delta Q=i\Delta t$$

Per corrente variabile (conseguenza della definizione):

$$\Delta Q=\int_{t_1}^{t_2}i(t)\,dt$$

## 3. Vettore densità di corrente (pp. 8–11)

La densità di corrente descrive localmente il trasporto di carica. Per portatori positivi elementari di densità numerica $n_+$:

$$\vec j=n_+e\vec v_d$$

Per una specie di portatori di carica algebrica $q$:

$$\boxed{\vec j=nq\vec v_d}$$

| Simbolo | Significato | Unità SI |
|---|---|---|
| $n$ | Numero di portatori per volume | $\mathrm{m^{-3}}$ |
| $q$ | Carica di un portatore | C |
| $e$ | Modulo della carica elementare, $1.602\times10^{-19}$ | C |
| $v_d$ | Velocità media di deriva | m/s |
| $j$ | Densità di corrente | $\mathrm{A/m^2}$ |

### 3.1 Derivazione geometrica

Nel disegno a pagina 9 la superficie $dS$ ha normale $\hat n$ inclinata di un angolo $\theta$ rispetto alla velocità dei portatori positivi. In un intervallo $dt$ percorrono $h=v_d dt$. Il volume attraversato, per flusso concorde alla normale, è $d\mathcal V=v_d dt\,dS\cos\theta$.

$$dq=n_+e\,v_d dt\,dS\cos\theta$$

Dividendo per $dt$:

$$di=n_+ev_d\cos\theta\,dS=\vec j\cdot\hat n\,dS$$

Il flusso su una superficie finita è quindi:

$$\boxed{i=\int_S\vec j\cdot\hat n\,dS}$$

Se la densità è uniforme e la normale è concorde a $\vec j$:

$$i=jS,\qquad j=\frac{i}{S}$$

Per una superficie piana inclinata e densità uniforme: $i=jS\cos\theta$. Se il campo di corrente è tangente alla superficie il flusso è nullo.

### 3.2 Portatori negativi

Per elettroni con velocità di deriva $\vec v_-$:

$$\vec j=-n_-e\vec v_-$$

Il segno negativo inverte il verso del vettore rispetto alla velocità degli elettroni.

> [!note] Generalizzazione aggiuntiva
> Se coesistono più specie mobili, i contributi si sommano: $\vec j=\sum_s n_s q_s\vec v_s$. Non usare la densità netta dell'intero metallo neutro al posto della densità dei portatori mobili.

## 4. Conservazione della carica (pp. 12–13)

Consideriamo un volume fisso delimitato dalla superficie chiusa $S$, orientata con normale uscente. La corrente netta uscente è:

$$i_{\mathrm{out,net}}=\oint_S\vec j\cdot\hat n\,dS$$

La carica interna diminuisce quando prevale il flusso uscente:

$$\boxed{\oint_S\vec j\cdot\hat n\,dS=-\frac{dQ_{\mathrm{int}}}{dt}}$$

| Bilancio | Conseguenza |
|---|---|
| Corrente uscente maggiore dell'entrante | La carica algebrica interna diminuisce |
| Corrente entrante maggiore dell'uscente | La carica algebrica interna aumenta |
| Flusso netto nullo | La carica interna resta costante |

> [!warning] Segno meno
> Il flusso è definito positivo verso l'esterno: per questo compare il segno meno davanti alla derivata della carica interna.

## 5. Equazione di continuità (p. 15)

La forma locale della conservazione della carica si ricava scrivendo, per un volume fisso $\mathcal V$:

$$Q_{\mathrm{int}}=\int_{\mathcal V}\rho\,d\mathcal V$$

Dunque:

$$\oint_S\vec j\cdot\hat n\,dS=-\int_{\mathcal V}\frac{\partial\rho}{\partial t}\,d\mathcal V$$

Applicando il teorema della divergenza:

$$\oint_S\vec j\cdot\hat n\,dS=\int_{\mathcal V}\nabla\cdot\vec j\,d\mathcal V$$

Uguagliando le due espressioni:

$$\int_{\mathcal V}\left(\nabla\cdot\vec j+\frac{\partial\rho}{\partial t}\right)d\mathcal V=0$$

Poiché vale per ogni volume, si ottiene:

$$\boxed{\nabla\cdot\vec j+\frac{\partial\rho}{\partial t}=0}$$

In coordinate cartesiane:

$$\frac{\partial j_x}{\partial x}+\frac{\partial j_y}{\partial y}+\frac{\partial j_z}{\partial z}=-\frac{\partial\rho}{\partial t}$$

La divergenza positiva indica una diminuzione locale della densità di carica; quella negativa un aumento. Le unità di entrambi i termini sono $\mathrm{C/(m^3\,s)}$.

## 6. Corrente stazionaria (pp. 15–16)

In condizioni stazionarie la densità di carica non varia nel tempo:

$$\frac{\partial\rho}{\partial t}=0\quad\Rightarrow\quad\boxed{\nabla\cdot\vec j=0}$$

Il vettore densità di corrente è detto **solenoidale**. Ciò non significa che sia nullo.

Nel conduttore a sezione variabile illustrato a pagina 16, non c'è flusso attraverso la superficie laterale. La corrente entra dalla sezione $S_1$ ed esce dalla sezione $S_2$:

$$-i_1+i_2=0\quad\Rightarrow\quad i_1=i_2$$

Per densità uniformi e normali alle sezioni (oppure usando le densità normali medie):

$$j_1S_1=j_2S_2$$

```text
       S1                  S2
   ┌───────────╲
 → │  j1 →      ╲  j2 → │ →
   └───────────╱
       ampia             stretta
```

Se la sezione diminuisce, aumenta la densità media di corrente. L'intensità rimane identica lungo un conduttore non ramificato senza perdite laterali. L'analogia delle dispense è con la continuità di un fluido incomprimibile.

## 7. Esercizi delle dispense svolti

### Esercizio 1 – Velocità di deriva (p. 17)

Dati: $S=10\ \mathrm{mm^2}$, $i=2\ \mathrm A$, $n=8.5\times10^{28}\ \mathrm{m^{-3}}$.

**Passaggio 1.** Conversione dell'area:

$$S=10\times10^{-6}=10^{-5}\ \mathrm{m^2}$$

**Passaggio 2.** Densità di corrente:

$$j=\frac{2}{10^{-5}}=2\times10^5\ \mathrm{A/m^2}$$

**Passaggio 3.** Velocità media in modulo:

$$v_d=\frac{j}{ne}=\frac{2\times10^5}{8.5\times10^{28}\cdot1.602\times10^{-19}}$$

$$\boxed{v_d\simeq1.47\times10^{-5}\ \mathrm{m/s}}$$

Equivale a circa $14.7\ \mathrm{\mu m/s}$. Se i portatori sono elettroni, il loro moto medio è opposto alla corrente convenzionale.

### Esercizio 2 – Densità di corrente non uniforme (p. 18)

Dati: $R=2\ \mathrm{mm}=2\times10^{-3}\ \mathrm m$, $j(r)=ar^2$, $a=3\times10^{11}\ \mathrm{A/m^4}$.

Non possiamo usare direttamente $i=jS$ con un unico valore locale di $j$. Suddividiamo la sezione in anelli concentrici di area $dS=2\pi r\,dr$.

$$i=\int_0^R j(r)2\pi r\,dr=2\pi a\int_0^Rr^3\,dr$$

$$i=\frac{\pi aR^4}{2}=\frac{\pi}{2}(3\times10^{11})(2\times10^{-3})^4$$

$$\boxed{i\simeq7.54\ \mathrm A}$$

Controllo aggiuntivo: $j(R)=1.2\times10^6\ \mathrm{A/m^2}$ e $j_{\rm media}=j(R)/2$. Moltiplicando la media per $\pi R^2$ si ottiene lo stesso risultato.

### Esercizio 3 – Carica e potenziale di una sfera (p. 19)

Dati: $R=0.10\ \mathrm m$, corrente entrante $i_0$, corrente uscente $i=i_0+\Delta i$, $\Delta i=-2\ \mathrm{\mu A}$, aumento di potenziale $\Delta V=1000\ \mathrm V$.

**Passaggio 1.** Corrente netta di accumulo:

$$i_{\rm acc}=i_0-i=-\Delta i=2\times10^{-6}\ \mathrm A$$

**Passaggio 2.** Capacità della sfera isolata, con potenziale nullo all'infinito:

$$C=4\pi\varepsilon_0R\simeq1.113\times10^{-11}\ \mathrm F$$

$$\Delta Q=C\Delta V\simeq1.113\times10^{-8}\ \mathrm C$$

**Passaggio 3.** Tempo richiesto:

$$\Delta t=\frac{\Delta Q}{i_{\rm acc}}=\frac{4\pi\varepsilon_0R\Delta V}{-\Delta i}$$

$$\boxed{\Delta t\simeq5.56\ \mathrm{ms}}$$

> [!warning] Precisazione sulla slide 19
> La soluzione usa $i$ per la corrente di accumulo, mentre il testo la definisce come corrente uscente. Il risultato numerico è corretto usando $i_{\rm acc}=i_0-i$. Non si tratta della corrente uscente presa da sola. Si assume trascurabile l'influenza elettrostatica dei fili sulla capacità della sfera.

## 8. Formulario

| Grandezza | Formula |
|---|---|
| Corrente istantanea | $i=dq/dt$ |
| Carica, corrente costante | $\Delta Q=i\Delta t$ |
| Densità di corrente | $\vec j=nq\vec v_d$ |
| Modulo velocità di deriva | $v_d=i/(n\lvert q\rvert S)$, densità uniforme e normale |
| Flusso di corrente | $i=\int_S\vec j\cdot\hat n\,dS$ |
| Corrente uniforme e normale | $i=jS$ |
| Conservazione globale | $\oint_S\vec j\cdot\hat n\,dS=-dQ_{\rm int}/dt$ |
| Continuità locale | $\nabla\cdot\vec j+\partial\rho/\partial t=0$ |
| Regime stazionario | $\nabla\cdot\vec j=0$ |
| Sezione variabile | $j_1S_1=j_2S_2$ (densità normali medie) |
| Capacità sfera isolata | $C=4\pi\varepsilon_0R$ |

Costanti: $e\simeq1.602\times10^{-19}\ \mathrm C$; $\varepsilon_0\simeq8.854\times10^{-12}\ \mathrm{F/m}$.

## 9. Quesiti d'esame delle dispense (pp. 20–21)

> [!question]- Q1. Come è definita l'intensità di corrente in un conduttore e come si misura?
> È la quantità di carica che attraversa una sezione nell'unità di tempo: $i=dq/dt$. È una grandezza fondamentale del SI, misurata in ampere (A), con $1\ \mathrm A=1\ \mathrm{C/s}$.

> [!question]- Q2. Come è definito il vettore densità di corrente?
> Per portatori positivi elementari di densità numerica $n$ e velocità media $\vec v_d$, vale $\vec j=ne\vec v_d$. Per carica generica con segno $q$, vale $\vec j=nq\vec v_d$. La corrente è il flusso di tale vettore attraverso la superficie: $i=\int_S\vec j\cdot\hat n\,dS$. Si misura in $\mathrm{A/m^2}$.

> [!question]- Q3. Cos'è l'equazione di continuità della corrente elettrica?
> È la forma locale della conservazione della carica: $\nabla\cdot\vec j+\partial\rho/\partial t=0$. Deriva dal bilancio integrale $\oint_S\vec j\cdot\hat n\,dS=-dQ_{\rm int}/dt$ applicando il teorema della divergenza. In regime stazionario la divergenza di $\vec j$ è nulla.

## 10. Esercizi aggiuntivi di autovalutazione

Questi esercizi sono aggiunti per il ripasso, non fanno parte delle slide.

> [!question]- 1. Un filo è percorso da 3 A per 20 s. Quanta carica attraversa una sezione?
> $Q=it=3\cdot20=60\ \mathrm C$.

> [!question]- 2. Una corrente di 4 A attraversa normalmente una sezione di 2 mm² con densità uniforme. Quanto vale j?
> $j=4/(2\times10^{-6})=2\times10^6\ \mathrm{A/m^2}$.

> [!question]- 3. Una densità uniforme di 100 A/m² attraversa una superficie piana di 0.02 m². L'angolo con la normale è 60°. Qual è il flusso?
> $i=jS\cos60^\circ=100\cdot0.02\cdot0.5=1\ \mathrm A$.

> [!question]- 4. In un filo senza perdite laterali la sezione si dimezza in regime stazionario. Cosa cambia?
> L'intensità resta invariata, la densità normale media raddoppia: $j_2=2j_1$.

> [!question]- 5. In una regione entrano 5 A ed escono 3 A per 4 s. Quanto cambia la carica interna?
> $\Delta Q=(5-3)\cdot4=+8\ \mathrm C$.

> [!question]- 6. In una regione la divergenza della densità di corrente è 4 C/(m³ s). Come varia la densità di carica?
> Dalla continuità $\partial\rho/\partial t=-4\ \mathrm{C/(m^3\,s)}$. La densità algebrica diminuisce.

## 11. Errori da evitare e precisazioni

- **Pagine 9–11 e 20:** $e$ è il modulo positivo della carica elementare. Per elettroni occorre il segno meno nella relazione vettoriale, oppure lavorare solo con i moduli.
- **Pagina 12:** il flusso uscente è l'opposto della variazione della carica interna, come correttamente mostrato nella formula di pagina 13.
- **Pagina 16:** stazionarietà non significa densità di corrente uniforme nello spazio. L'uguaglianza delle correnti richiede assenza di flussi laterali; per densità non uniformi bisogna integrare.
- **Pagina 19:** distinguere la corrente uscente dalla corrente netta di accumulo.
- Convertire sempre $\mathrm{mm^2}$ in $\mathrm{m^2}$ usando il fattore $10^{-6}$.
- Non scambiare la densità di corrente con la densità volumetrica di carica.

## 12. Checklist di ripasso

- [ ] So spiegare la differenza fra moto casuale e velocità di deriva.
- [ ] Conosco il verso convenzionale della corrente.
- [ ] So ricavare intensità, densità e velocità di deriva.
- [ ] So calcolare il flusso anche per densità non uniforme.
- [ ] So dimostrare l'equazione di continuità.
- [ ] So distinguere conservazione della carica e stazionarietà.
- [ ] So svolgere i tre esercizi senza guardare le soluzioni.
- [ ] So rispondere ai tre quesiti d'esame.

> [!tip] Da ricordare
> La corrente è il flusso della densità di corrente; l'equazione di continuità esprime il fatto che la carica non si crea né si distrugge. In condizioni stazionarie non c'è accumulo locale di carica, ma può esserci una corrente non nulla.
