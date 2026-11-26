---
tags: [fisica, elettrostatica, campo-elettrico, dipolo, millikan]
lezione: 52
corso: Fisica
---


> [!abstract] Obiettivi
> Comprendere le linee di forza, studiare il moto di una carica e di un dipolo in un campo uniforme, conoscere l'esperimento di Millikan e applicare il principio di sovrapposizione.

**Prerequisiti:** [[Lezione 51 - Il campo elettrico]], legge di Coulomb, secondo principio della dinamica, moto uniformemente accelerato.

## 1. Linee di forza del campo (pp. 2–5)

Le linee di forza sono curve orientate che rappresentano graficamente il campo elettrico $\vec E$. In ogni punto in cui il campo non è nullo, la tangente alla linea indica la direzione del campo e la freccia ne indica il verso.

### Regole di costruzione

- Le linee sono tangenti e concordi al campo locale.
- Sono più fitte nelle regioni dove il campo è più intenso.
- Non si incrociano: il campo in un punto ha un'unica direzione.
- Escono dalle cariche positive ed entrano in quelle negative; possono partire dall'infinito o estendersi all'infinito.
- In un campo uniforme sono parallele, equidistanti e orientate nello stesso verso.

| Sorgente | Aspetto delle linee |
| --- | --- |
| Carica positiva | Radiali uscenti |
| Carica negativa | Radiali entranti |
| Dipolo | Curve dal positivo al negativo |
| Campo uniforme | Rette parallele ed equidistanti |

La figura di p. 3 confronta il campo radiale di una carica positiva con il campo a lobi del dipolo. Sul piano perpendicolare al dipolo passante per il suo centro, il campo è antiparallelo al momento di dipolo.

> [!warning] Refuso a p. 5
> La dispensa afferma in un passaggio che una linea uscente da una carica positiva termina su una positiva. La regola corretta, indicata anche nel punto precedente della stessa slide, è che termina su una negativa oppure si estende all'infinito. Per due cariche isolate uguali e opposte le linee collegano idealmente le due sorgenti.

## 2. Moto di una carica in un campo elettrostatico (p. 6)

Una particella di massa $m$ e carica $q$, soggetta soltanto alla forza elettrica, obbedisce al secondo principio della dinamica:

$$\boxed{\vec F=q\vec E=m\vec a}$$

$$\boxed{\vec a=\frac{q}{m}\vec E}$$

- $q>0$: accelerazione concorde al campo.
- $q<0$: accelerazione opposta al campo.
- In un campo uniforme l'accelerazione è costante.

### 2.1 Velocità iniziale parallela al campo

Il moto è rettilineo uniformemente accelerato. Se velocità e accelerazione hanno verso opposto, la particella rallenta e può eventualmente invertire il moto.

Scegliendo un asse orientato lungo il campo:

$$a=\frac{qE}{m}$$

$$v(t)=v_0+at$$

$$s(t)=s_0+v_0t+\frac12at^2$$

### 2.2 Velocità iniziale ortogonale al campo

Si scelga il campo lungo $y$ e la velocità iniziale lungo $x$, con origine nella posizione iniziale. Il moto lungo $x$ è uniforme, mentre lungo $y$ è uniformemente accelerato.

$$\begin{cases}x=v_0t\\y=\frac{qE}{2m}t^2\end{cases}$$

Eliminando il tempo ($t=x/v_0$) si ricava la traiettoria:

$$\boxed{y=\frac{qE}{2mv_0^2}x^2}$$

È una parabola, analoga a quella del moto di un proiettile in un campo gravitazionale uniforme.

> [!tip] Caso generale (sviluppo delle equazioni della slide)
> Se anche la velocità iniziale lungo $y$ è diversa da zero, si usa $y=y_0+v_{0y}t+\frac12 a_yt^2$ e $v_y=v_{0y}+a_yt$. La componente $v_x$ resta costante se il campo è esclusivamente lungo $y$.

## 3. Dipolo in un campo elettrico esterno (p. 7)

Un dipolo è formato da due cariche $+q$ e $-q$ separate da una distanza $d$. Il suo momento di dipolo è:

$$\vec p=q\vec d$$

Il vettore $\vec d$ è orientato dalla carica negativa verso quella positiva. L'unità di misura di $p$ è $\mathrm{C\,m}$.

In un campo uniforme le forze sono uguali e opposte:

$$\vec F_+=q\vec E,\qquad \vec F_-=-q\vec E$$

$$\boxed{\vec F_{\text{tot}}=0}$$

Le forze possono però avere rette d'azione diverse e produrre una coppia. Se $\theta$ è l'angolo tra $\vec p$ e $\vec E$, il momento torcente rispetto al centro è:

$$M=2F\frac d2\sin\theta=qEd\sin\theta=pE\sin\theta$$

$$\boxed{\vec M=\vec p\times\vec E}$$

Unità di misura: $\mathrm{N\,m}$.

| Angolo | Modulo del momento |
| --- | --- |
| $0^\circ$ | $0$ |
| $90^\circ$ | $pE$ (massimo) |
| $180^\circ$ | $0$ |

> [!important] Effetto del campo uniforme
> La forza risultante è nulla, ma il momento torcente può essere diverso da zero. Il dipolo tende a orientarsi lungo il campo. Non confondere il momento di dipolo $\vec p$ con il momento torcente $\vec M$.

## 4. Esperimento di Millikan (pp. 8–10)

L'esperimento permette di determinare la carica elementare e mostra che la carica elettrica varia per quantità discrete.

### Apparato sperimentale

- Goccioline d'olio elettricamente cariche introdotte in un contenitore.
- Due placche metalliche parallele generano un campo elettrico verticale uniforme.
- Un microscopio consente di osservare il moto delle gocce.

Nelle figure delle pp. 8–10 la placca superiore è positiva, quella inferiore negativa: il campo è diretto verso il basso.

### 4.1 Moto senza campo elettrico

Assumendo positivo il verso verso il basso, nel modello della dispensa agiscono il peso e la resistenza viscosa dell'aria (legge di Stokes):

$$ma=mg-6\pi\eta rv$$

Dove $r$ è il raggio della goccia, $\eta$ la viscosità dinamica dell'aria, $\rho$ la densità dell'olio e $g$ l'accelerazione di gravità.

Alla velocità limite $v_0$ l'accelerazione è nulla. Usando $m=\rho V=\rho\frac43\pi r^3$:

$$mg=6\pi\eta rv_0$$

$$\boxed{v_0=\frac{2\rho r^2g}{9\eta}}$$

Da questa relazione si ricava il raggio:

$$r=\sqrt{\frac{9\eta v_0}{2\rho g}}$$

### 4.2 Moto con campo elettrico

Per una gocciolina negativa, indichiamo con $q>0$ il modulo della sua carica (carica effettiva $-q$). Il campo è diretto verso il basso, mentre la forza elettrica è verso l'alto.

$$ma=mg-6\pi\eta rv-qE$$

A regime:

$$\boxed{v_l=v_0-\frac{qE}{6\pi\eta r}}$$

Misurando le due velocità limite si ottiene:

$$q=\frac{6\pi\eta r}{E}(v_0-v_l)$$

Regolando il campo è possibile rallentare, fermare o invertire il moto della gocciolina. Nel caso di equilibrio statico, $qE=mg$.

> [!note] Ipotesi del modello
> Le equazioni seguono il modello semplificato delle dispense, che trascura la spinta di Archimede. Qui $v_l$ è una velocità con segno, positiva verso il basso.

### 4.3 Quantizzazione della carica

Ripetendo le misure, Millikan osservò che le variazioni di carica erano sempre multipli interi di un valore elementare:

$$\boxed{\Delta q=ne,\qquad n=\pm1,\pm2,\ldots}$$

$$e\approx1.60\times10^{-19}\ \mathrm C$$

La carica dell'elettrone è $-e$. La dispensa riporta una precisione storica entro l'1% delle misurazioni più accurate. L'introduzione cita anche la massa dell'elettrone, ma non ne sviluppa una determinazione sperimentale separata.

## 5. Esercizio svolto — Moto di un elettrone (p. 11)

**Dati:**

- $E=120\ \mathrm{N/C}$ lungo $+y$.
- $v_{0x}=1.5\times10^5\ \mathrm{m/s}$.
- $v_{0y}=3.0\times10^5\ \mathrm{m/s}$.
- $\Delta x=2.0\ \mathrm{cm}=0.020\ \mathrm m$.
- $q=-1.60\times10^{-19}\ \mathrm C$.
- $m_e=9.11\times10^{-31}\ \mathrm{kg}$.

**Richieste:** accelerazione e velocità dopo lo spostamento indicato.

### Passaggio 1 — Accelerazione

$$a_x=0,\qquad a_y=\frac{qE}{m_e}$$

$$a_y=\frac{-1.60\times10^{-19}\cdot120}{9.11\times10^{-31}}\approx-2.11\times10^{13}\ \mathrm{m/s^2}$$

Il segno negativo indica che l'accelerazione è opposta al campo.

### Passaggio 2 — Tempo

Poiché il moto orizzontale è uniforme:

$$t=\frac{\Delta x}{v_{0x}}=\frac{0.020}{1.5\times10^5}\approx1.33\times10^{-7}\ \mathrm s$$

### Passaggio 3 — Componenti della velocità

$$v_x=v_{0x}=1.5\times10^5\ \mathrm{m/s}$$

$$v_y=v_{0y}+a_yt\approx-2.51\times10^6\ \mathrm{m/s}$$

$$\boxed{\vec v\approx(1.5\times10^5\hat i-2.51\times10^6\hat j)\ \mathrm{m/s}}$$

Come sviluppo aggiuntivo, il modulo è $v=\sqrt{v_x^2+v_y^2}\approx2.52\times10^6\ \mathrm{m/s}$.

> [!warning] Discrepanza numerica nella dispensa
> A p. 11 è indicato $v_y=-2.8\times10^6\ \mathrm{m/s}$. Sostituendo tutti i dati, inclusa la velocità iniziale positiva lungo $y$, si ottiene invece circa $-2.5\times10^6\ \mathrm{m/s}$. Il valore $-2.8\times10^6$ corrisponde approssimativamente alla sola variazione $a_yt$.

## 6. Esercizio svolto — Campo del dipolo sull'asse ortogonale (pp. 14–15)

Due cariche $+q$ e $-q$ si trovano rispettivamente in $x=-a$ e $x=+a$. Si vuole calcolare il campo nel punto $P=(0,y)$, con $y>0$.

La distanza da ciascuna carica è:

$$r=\sqrt{a^2+y^2}$$

Per la legge di Coulomb:

$$E_1=E_2=k_e\frac{q}{a^2+y^2},\qquad k_e=\frac{1}{4\pi\varepsilon_0}$$

Come mostra la figura di p. 14, le componenti lungo $y$ si cancellano, mentre quelle lungo $x$ si sommano. Dalla geometria:

$$\cos\theta=\frac{a}{\sqrt{a^2+y^2}}$$

$$E_x=2E_1\cos\theta$$

$$\boxed{\vec E=k_e\frac{2qa}{(a^2+y^2)^{3/2}}\hat i}$$

Il campo è diretto lungo $+x$, cioè dalla carica positiva verso quella negativa, in verso opposto al momento di dipolo.

### Approssimazione a grande distanza

Per $y\gg a$ si trascura $a^2$ rispetto a $y^2$:

$$E\approx k_e\frac{2qa}{y^3}=k_e\frac{p}{y^3}$$

Dove $p=2qa$.

> [!important] Dipolo e carica puntiforme a confronto
> A grande distanza il campo del dipolo decresce come $1/y^3$, più rapidamente del campo di una carica puntiforme ($1/y^2$). I contributi delle due cariche opposte tendono a elidersi.

## 7. Esercizio svolto — Due piani infiniti paralleli (pp. 16–18)

I piani sono non conduttori, con densità superficiali uniformi e uguali in modulo $\sigma$. Si sceglie $+x$ verso destra e si individuano tre regioni: 1 a sinistra, 2 tra i piani, 3 a destra.

Il modulo del campo di un singolo piano infinito è:

$$E_0=\frac{\sigma}{2\varepsilon_0}$$

Il campo esce da un piano positivo ed entra in un piano negativo. Per trovare il campo totale si sommano vettorialmente i due contributi.

### Caso A — Segni opposti (+σ, −σ)

```text
Regione 1       Regione 2       Regione 3
   E = 0    + |  → → →  | −     E = 0
```

| Regione | Campo del piano + | Campo del piano − | Risultante |
| --- | --- | --- | --- |
| 1 | $-E_0\hat i$ | $+E_0\hat i$ | $0$ |
| 2 | $+E_0\hat i$ | $+E_0\hat i$ | $2E_0\hat i$ |
| 3 | $+E_0\hat i$ | $-E_0\hat i$ | $0$ |

$$\boxed{\vec E_2=\frac{\sigma}{\varepsilon_0}\hat i}$$

Il campo è uniforme tra i piani e nullo all'esterno (figura di p. 17).

### Caso B — Stesso segno (+σ, +σ)

```text
Regione 1       Regione 2       Regione 3
 ← ← ←      + |   E=0   | +      → → →
```

| Regione | Campo primo piano | Campo secondo piano | Risultante |
| --- | --- | --- | --- |
| 1 | $-E_0\hat i$ | $-E_0\hat i$ | $-2E_0\hat i$ |
| 2 | $+E_0\hat i$ | $-E_0\hat i$ | $0$ |
| 3 | $+E_0\hat i$ | $+E_0\hat i$ | $+2E_0\hat i$ |

$$\boxed{\vec E_1=-\frac{\sigma}{\varepsilon_0}\hat i,\quad \vec E_2=0,\quad \vec E_3=\frac{\sigma}{\varepsilon_0}\hat i}$$

Se entrambi i piani sono negativi, i versi esterni si invertono (estensione per simmetria).

> [!warning] Refuso a p. 18
> Nel testo del caso con segni uguali compare la coppia $+\sigma$ e $-\sigma$. La figura mostra invece due piani positivi e le formule finali sono coerenti con due densità $+\sigma$.

## 8. Formulario riepilogativo

| Grandezza | Formula |
| --- | --- |
| Forza elettrica | $\vec F=q\vec E$ |
| Accelerazione | $\vec a=q\vec E/m$ |
| Moto ortogonale | $x=v_0t$, $y=qEt^2/(2m)$ |
| Momento di dipolo | $\vec p=q\vec d$ |
| Momento torcente | $\vec M=\vec p\times\vec E$ |
| Modulo del momento torcente | $M=pE\sin\theta$ |
| Resistenza viscosa (modulo) | $F_v=6\pi\eta rv$ per $v\geq0$ |
| Millikan senza campo | $v_0=2\rho r^2g/(9\eta)$ |
| Millikan con campo | $v_l=v_0-qE/(6\pi\eta r)$ |
| Quantizzazione | $\Delta q=ne$ |
| Dipolo sul piano mediano | $E=k_ep/(a^2+y^2)^{3/2}$ con $d=2a$ |
| Dipolo lontano | $E\approx k_ep/y^3$ |
| Piano infinito | $E=\lvert\sigma\rvert/(2\varepsilon_0)$ |

## 9. Quesiti delle dispense (p. 12)

> [!question]- Q1 — Quale forza agisce su una carica puntiforme in un campo elettrico?
> La forza elettrostatica è $\vec F=q\vec E$. Un campo uniforme può modificare il modulo della velocità o deflettere la traiettoria della particella. Per una carica negativa la forza è opposta al campo.

> [!question]- Q2 — Quale effetto dinamico si produce su un dipolo in un campo costante?
> Le due cariche subiscono forze uguali e opposte. La risultante è nulla, ma può esserci un momento torcente $\vec M=\vec p\times\vec E$, che tende a orientare il dipolo.

## 10. Autovalutazione (quesiti aggiuntivi)

> [!question]- Perché due linee di campo non si incrociano?
> Perché in un punto con campo non nullo il vettore campo ha una sola direzione; due tangenti diverse sarebbero incompatibili.

> [!question]- Una carica negativa entra perpendicolarmente in un campo uniforme. Che traiettoria segue?
> Una parabola, con accelerazione opposta al campo e componente della velocità ortogonale al campo costante.

> [!question]- Un dipolo perpendicolare al campo ha forza risultante e momento torcente nulli?
> No. La forza risultante è nulla ma il modulo del momento torcente è massimo: $M=pE$.

> [!question]- Se la distanza di osservazione da un dipolo raddoppia nel regime lontano, quanto vale il nuovo campo?
> Un ottavo di quello iniziale, perché $E\propto1/y^3$.

> [!question]- Due piani infiniti positivi identici hanno campo nullo dove?
> Tra i piani, perché i due contributi sono opposti e uguali. All'esterno si sommano.

> [!question]- Che cosa dimostrano le variazioni discrete osservate da Millikan?
> La quantizzazione della carica: le variazioni sono multipli interi della carica elementare.

## 11. Checklist di ripasso

- [ ] So descrivere le proprietà delle linee di campo.
- [ ] So determinare direzione e verso della forza su una carica.
- [ ] So distinguere il moto parallelo da quello ortogonale al campo.
- [ ] So calcolare il momento torcente di un dipolo.
- [ ] So spiegare le due fasi dell'esperimento di Millikan.
- [ ] So risolvere l'esercizio dell'elettrone senza dimenticare la velocità iniziale.
- [ ] So ricavare il campo del dipolo usando la simmetria.
- [ ] So calcolare il campo nelle tre regioni di due piani paralleli.

---
**Fonte:** dispense eCampus, Fisica, Lezione 52 — Interazione tra cariche e campo elettrico, sessioni 1 e 2, pp. 1–18. Le derivazioni esplicitate, i quesiti aggiuntivi e le correzioni motivate sono integrazioni didattiche, distinte dai risultati originali.
