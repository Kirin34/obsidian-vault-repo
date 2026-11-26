---
lezione: 55
materia: Fisica
argomento: Derivazione del campo elettrico dal potenziale
tags:
  - fisica
  - elettrostatica
  - universita
---

# Lezione 55 - Derivazione del campo elettrico dal potenziale

**Fonte:** dispense eCampus, lezione 55, pp. 1–25.

**Collegamenti:** [[Lezione 51 - Il campo elettrico]] · [[Lezione 52 - Interazione tra cariche e campo elettrico]] · [[Lezione 53 - Il teorema di Gauss]] · [[Lezione 54 - Il potenziale elettrostatico]]

> [!abstract] Obiettivi
> Ricavare il campo elettrico da un potenziale noto, interpretare le superfici equipotenziali, comprendere il teorema di Stokes e l'irrotazionalità, ricavare le equazioni di Poisson e Laplace e applicare il gradiente al dipolo e alle distribuzioni di carica.

## 1. Relazione locale tra campo e potenziale (pp. 3–4)

Nella lezione precedente abbiamo ricavato la differenza di potenziale integrando il campo lungo un percorso:

$$V_B-V_A=-\int_A^B\vec E\cdot d\vec s$$

Ora affrontiamo il problema inverso: noto $V(x,y,z)$, vogliamo determinare il campo in ogni punto.

Il differenziale totale del potenziale è:

$$dV=\frac{\partial V}{\partial x}dx+\frac{\partial V}{\partial y}dy+\frac{\partial V}{\partial z}dz$$

Dalla definizione di differenza di potenziale:

$$dV=-\vec E\cdot d\vec s=-E_xdx-E_ydy-E_zdz$$

Confrontando i coefficienti dei differenziali indipendenti:

$$E_x=-\frac{\partial V}{\partial x},\qquad E_y=-\frac{\partial V}{\partial y},\qquad E_z=-\frac{\partial V}{\partial z}$$

> [!important] Formula fondamentale
> $$\boxed{\vec E=-\nabla V=-\operatorname{grad}V}$$
> Il campo elettrico è l'opposto del gradiente del potenziale. Il potenziale è scalare, il campo è vettoriale.

In coordinate cartesiane:

$$\nabla V=\frac{\partial V}{\partial x}\hat x+\frac{\partial V}{\partial y}\hat y+\frac{\partial V}{\partial z}\hat z$$

Le unità sono coerenti: $[E]=\mathrm{V/m}=\mathrm{N/C}$.

Il teorema del gradiente stabilisce che:

$$\int_A^B\nabla V\cdot d\vec s=V_B-V_A$$

L'integrale dipende soltanto dagli estremi. Il campo elettrostatico è quindi conservativo. La relazione geometrica $dV=\nabla V\cdot d\vec s$ non dipende dal sistema di coordinate scelto; cambiano invece le componenti e le formule operative.

> [!tip] Come ricordare il segno
> Il gradiente punta verso la crescita più rapida di $V$. Il campo punta verso la diminuzione più rapida di $V$.

## 2. Superfici equipotenziali (pp. 5–6)

Sono le superfici sulle quali il potenziale ha lo stesso valore:

$$V(x,y,z)=C$$

Per uno spostamento tangente alla superficie:

$$dV=0=\nabla V\cdot d\vec s=-\vec E\cdot d\vec s$$

Pertanto, dove il campo è non nullo, esso è ortogonale alla superficie equipotenziale. Il lavoro elettrico lungo la superficie è nullo:

$$L_{AB}=q(V_A-V_B)=0$$

La figura a p. 6 confronta le linee di campo e le equipotenziali in tre configurazioni:

| Configurazione | Superfici equipotenziali | Campo |
|---|---|---|
| Campo uniforme | Piani paralleli | Rettilineo e normale ai piani |
| Carica puntiforme | Sfere concentriche (cerchi in sezione) | Radiale |
| Sistema di due cariche | Superfici curve | Normale alle equipotenziali |

> [!note] Interpretazione aggiuntiva
> A parità di intervallo di potenziale tra superfici successive, equipotenziali più ravvicinate indicano un campo più intenso: localmente $E\simeq |\Delta V|/\Delta n$, dove $\Delta n$ è la distanza normale.

## 3. Teorema di Stokes (pp. 7–8)

La circuitazione è l'integrale di linea del campo lungo un percorso chiuso $\gamma$.

Per il campo elettrostatico, essendo il punto iniziale coincidente con quello finale:

$$\boxed{\oint_\gamma\vec E\cdot d\vec s=0}$$

Il teorema di Stokes collega la circuitazione al flusso del rotore attraverso una superficie orientata $\Sigma$ delimitata da $\gamma$:

$$\oint_\gamma\vec E\cdot d\vec s=\int_\Sigma(\nabla\times\vec E)\cdot\hat n\,d\Sigma$$

La figura a p. 7 mostra il contorno chiuso, la superficie e il versore normale. L'orientazione del contorno e della normale è legata dalla regola della mano destra.

### Irrotazionalità

Poiché la circuitazione elettrostatica è nulla per ogni contorno ammissibile, si ottiene localmente (nelle regioni regolari):

$$\boxed{\nabla\times\vec E=0}$$

Il campo elettrostatico è irrotazionale. Si tratta di una delle equazioni di Maxwell nel caso elettrostatico.

In coordinate cartesiane il rotore è:

$$\nabla\times\vec E=\left(\frac{\partial E_z}{\partial y}-\frac{\partial E_y}{\partial z}\right)\hat x+\left(\frac{\partial E_x}{\partial z}-\frac{\partial E_z}{\partial x}\right)\hat y+\left(\frac{\partial E_y}{\partial x}-\frac{\partial E_x}{\partial y}\right)\hat z$$

> [!warning] Non confondere flusso e circuitazione
> Gauss riguarda il flusso attraverso una superficie chiusa e la divergenza. Stokes riguarda la circuitazione lungo una linea chiusa e il rotore. Rotore nullo non significa campo nullo. In un dominio semplicemente connesso e con campo regolare, rotore nullo implica conservatività.

## 4. Equazione di Poisson (p. 9)

Riprendiamo la prima equazione di Maxwell dalla lezione 53:

$$\nabla\cdot\vec E=\frac{\rho}{\varepsilon_0}$$

Sostituendo $\vec E=-\nabla V$:

$$\nabla\cdot(-\nabla V)=\frac{\rho}{\varepsilon_0}$$

$$\boxed{\nabla^2V=-\frac{\rho}{\varepsilon_0}}$$

Questa è l'equazione di Poisson per il potenziale elettrostatico nel vuoto. Collega la densità volumetrica di carica $\rho$ al potenziale. Con condizioni al contorno adeguate permette di determinare $V$ (per condizioni di Neumann pure, a meno di una costante e con compatibilità dei dati), e quindi $\vec E$.

Il Laplaciano in coordinate cartesiane è:

$$\nabla^2V=\frac{\partial^2V}{\partial x^2}+\frac{\partial^2V}{\partial y^2}+\frac{\partial^2V}{\partial z^2}$$

## 5. Equazione di Laplace (p. 10)

Se nella regione studiata non ci sono cariche, $\rho=0$. Poisson diventa:

$$\boxed{\nabla^2V=0}$$

> [!important] Poisson vs Laplace
> - Poisson: $\nabla^2V=-\rho/\varepsilon_0$.
> - Laplace: $\nabla^2V=0$ nella regione senza cariche.
> - L'assenza di carica locale non implica necessariamente $V=0$ o $\vec E=0$: possono essere presenti sorgenti esterne.

## 6. Gradiente in altri sistemi di coordinate (p. 11)

La scelta del sistema di coordinate deve sfruttare la simmetria del problema.

### Coordinate sferiche (polari tridimensionali)

$r$ è la distanza dall'origine, $\theta$ l'angolo polare rispetto all'asse z, $\phi$ l'angolo azimutale nel piano xy.

$$d\vec s=dr\hat r+r\,d\theta\hat\theta+r\sin\theta\,d\phi\hat\phi$$

$$dV=\frac{\partial V}{\partial r}dr+\frac{\partial V}{\partial\theta}d\theta+\frac{\partial V}{\partial\phi}d\phi$$

Dal prodotto scalare $dV=\nabla V\cdot d\vec s$ segue:

$$\nabla V=\frac{\partial V}{\partial r}\hat r+\frac{1}{r}\frac{\partial V}{\partial\theta}\hat\theta+\frac{1}{r\sin\theta}\frac{\partial V}{\partial\phi}\hat\phi$$

In simmetria sferica pura, $V=V(r)$ e $\vec E=-\frac{dV}{dr}\hat r$.

### Coordinate cilindriche

Indicando con $r$ la distanza dall'asse, con $\theta$ l'angolo nel piano trasversale e con $z$ la coordinata assiale:

$$\nabla V=\frac{\partial V}{\partial r}\hat r+\frac{1}{r}\frac{\partial V}{\partial\theta}\hat\theta+\frac{\partial V}{\partial z}\hat z$$

> [!warning] Fattori geometrici
> Non dimenticare $1/r$ e $1/(r\sin\theta)$ nelle componenti angolari. Non basta derivare rispetto all'angolo come se fosse una distanza.

## 7. Potenziale del dipolo elettrico (pp. 12–13)

Un dipolo ha due cariche $+q$ e $-q$ separate da una distanza $d$. Il momento $\vec p=q\vec d$ punta dalla carica negativa alla positiva. Nella figura a p. 12 il dipolo è orientato lungo z, con cariche a $z=\pm d/2$.

Poniamo $k_e=1/(4\pi\varepsilon_0)$. Il potenziale esatto, con zero all'infinito, è:

$$V=k_eq\left(\frac{1}{r_+}-\frac{1}{r_-}\right)=k_eq\frac{r_--r_+}{r_-r_+}$$

Dove $r_+$ e $r_-$ sono le distanze del punto P dalle due cariche.

Per $r\gg d$, i segmenti che congiungono le cariche a P sono quasi paralleli e:

$$r_--r_+\simeq d\cos\theta,\qquad r_-r_+\simeq r^2$$

$$\boxed{V(r,\theta)\simeq k_e\frac{p\cos\theta}{r^2}=k_e\frac{\vec p\cdot\vec r}{r^3}}$$

Il potenziale lontano dal dipolo decresce come $1/r^2$, più velocemente rispetto al potenziale di una carica puntiforme ($1/r$). Sul piano equatoriale, $\theta=\pi/2$, il potenziale è nullo per simmetria anche nel caso esatto.

## 8. Campo generato dal dipolo (p. 15)

Applicando il gradiente sferico al potenziale approssimato:

$$E_r=-\frac{\partial V}{\partial r}=2k_e\frac{p\cos\theta}{r^3}$$

$$E_\theta=-\frac{1}{r}\frac{\partial V}{\partial\theta}=k_e\frac{p\sin\theta}{r^3}$$

$$E_\phi=-\frac{1}{r\sin\theta}\frac{\partial V}{\partial\phi}=0$$

Quindi, per $r\gg d$:

$$\boxed{\vec E=\frac{k_ep}{r^3}(2\cos\theta\hat r+\sin\theta\hat\theta)}$$

Sul piano equatoriale $\theta=\pi/2$: $E_r=0$, $E_\theta=k_ep/r^3$. In tale posizione $\hat\theta$ punta in verso opposto a $\vec p$:

$$\vec E=-k_e\frac{\vec p}{r^3}$$

Sull'asse positivo del dipolo ($\theta=0$): $\vec E=2k_ep\hat z/r^3$.

> [!important] Potenziale nullo non equivale a campo nullo
> Sul piano equatoriale del dipolo $V=0$, ma $\vec E\ne0$: il potenziale varia nella direzione normale al piano.

## 9. Esercizio svolto – Disco uniformemente carico (pp. 16–17)

**Testo:** disco di raggio $R$, densità superficiale uniforme $\sigma$, centrato nell'origine del piano xy. Determinare il potenziale e il campo sull'asse z.

### Passo 1 – Scomposizione in anelli

Come nella figura a p. 16, un anello elementare di raggio $s$ e spessore $ds$ ha area $dA=2\pi s\,ds$ e carica $dq=2\pi\sigma s\,ds$. Ogni punto dell'anello dista $\sqrt{s^2+z^2}$ dal punto P.

$$dV=k_e\frac{dq}{\sqrt{s^2+z^2}}=\frac{\sigma}{2\varepsilon_0}\frac{s\,ds}{\sqrt{s^2+z^2}}$$

### Passo 2 – Integrazione

$$V(z)=\frac{\sigma}{2\varepsilon_0}\int_0^R\frac{s\,ds}{\sqrt{s^2+z^2}}$$

$$V(z)=\frac{\sigma}{2\varepsilon_0}\left[\sqrt{s^2+z^2}\right]_0^R$$

$$\boxed{V(z)=\frac{\sigma}{2\varepsilon_0}(\sqrt{R^2+z^2}-|z|)}$$

### Passo 3 – Derivazione del campo

Per simmetria sull'asse $E_x=E_y=0$. Per $z>0$:

$$\boxed{E_z=-\frac{dV}{dz}=\frac{\sigma}{2\varepsilon_0}\left(1-\frac{z}{\sqrt{R^2+z^2}}\right)}$$

Per $z\ne0$, su entrambi i lati:

$$E_z=\frac{\sigma}{2\varepsilon_0}\left(\operatorname{sgn}(z)-\frac{z}{\sqrt{R^2+z^2}}\right)$$

Per $R\to\infty$ a z fissato e positivo, $E_z\to\sigma/(2\varepsilon_0)$, come per il piano infinito della lezione 53. Il potenziale con riferimento all'infinito, invece, diverge in tale limite se $\sigma\ne0$.

> [!note] Precisazione rispetto alla slide 17
> La formula del campo riportata nella dispensa vale sul lato $z>0$. Il termine $\sqrt{z^2}=|z|$ permette di estenderla correttamente all'altro lato. Sul disco ideale il campo normale presenta un salto.

## 10. Esercizio svolto – Quattro cariche ai vertici di un quadrato (pp. 20–21)

**Dati:** lato $d=1.3\,\mathrm m$; $q_1=12\,\mathrm{nC}$, $q_2=-24\,\mathrm{nC}$, $q_3=31\,\mathrm{nC}$, $q_4=17\,\mathrm{nC}$.

Trovare il potenziale al centro P. Tutti i vertici sono equidistanti dal centro:

$$r=\sqrt{(d/2)^2+(d/2)^2}=\frac{d}{\sqrt2}\simeq0.919\,\mathrm m$$

Il potenziale è una somma algebrica, non vettoriale:

$$V=k_e\frac{q_1+q_2+q_3+q_4}{r}$$

$$q_{\rm somma}=(12-24+31+17)10^{-9}=36\cdot10^{-9}\,\mathrm C$$

$$V=8.99\cdot10^9\frac{36\cdot10^{-9}}{1.3/\sqrt2}\simeq\boxed{352\,\mathrm V}$$

## 11. Esercizio svolto – Tre cariche ai vertici di un triangolo (pp. 22–23)

Triangolo isoscele di base 2.00 cm e lati uguali 4.00 cm. Carica $+q$ al vertice superiore e due cariche $-q$ agli estremi della base; $q=7.00\,\mu\mathrm C$. P è il punto medio della base.

### a) Potenziale in P

$$r_1=\sqrt{0.04^2-0.01^2}=\sqrt{0.0015}\simeq0.03873\,\mathrm m$$

$$r_2=r_3=0.01\,\mathrm m$$

$$V=k_eq\left(\frac{1}{r_1}-\frac{1}{r_2}-\frac{1}{r_3}\right)$$

$$V=8.99\cdot10^9\cdot7.00\cdot10^{-6}\left(\frac{1}{0.03873}-200\right)\simeq\boxed{-1.10\cdot10^7\,\mathrm V}$$

### b) Campo in P

I campi delle due cariche negative hanno uguale modulo e versi opposti lungo la base: si annullano. Rimane il contributo della carica positiva superiore, diretto verso il basso. Ponendo y positivo verso l'alto:

$$\vec E=-k_e\frac{q}{r_1^2}\hat y=-\frac{8.99\cdot10^9\cdot7.00\cdot10^{-6}}{0.0015}\hat y$$

$$\boxed{\vec E\simeq-4.20\cdot10^7\,\hat y\,\mathrm{N/C}}$$

> [!warning] Refusi nelle dispense (pp. 22–23)
> A p. 22 si parla di quattro cariche nella soluzione, ma le cariche sono tre. A p. 23 il risultato stampato del campo è $-4.2\cdot10^6\,\mathrm{N/C}$: sostituendo i dati si ottiene invece $-4.2\cdot10^7\,\mathrm{N/C}$. Il potenziale riportato è coerente.

## 12. Esercizio svolto – Anello uniformemente carico (pp. 24–25)

Anello sottile di raggio $R$ con carica totale $q$. Si vuole il potenziale sull'asse x.

$$\lambda=\frac{q}{2\pi R},\qquad dq=\lambda\,dl$$

Tutti gli elementi dell'anello distano $r=\sqrt{R^2+x^2}$ dal punto P. Pertanto:

$$V=k_e\int\frac{dq}{r}=\frac{k_e\lambda}{\sqrt{R^2+x^2}}\oint dl$$

Poiché $\oint dl=2\pi R$:

$$\boxed{V(x)=k_e\frac{q}{\sqrt{R^2+x^2}}}$$

Per $q>0$, il potenziale è massimo al centro: $V(0)=k_eq/R$. Per $|x|\gg R$, $V\simeq k_eq/|x|$.

Il campo è assiale per simmetria:

$$E_x=-\frac{dV}{dx}=\boxed{k_e\frac{qx}{(R^2+x^2)^{3/2}}},\qquad E_y=E_z=0$$

Al centro $E_x=0$, anche se $V$ è diverso da zero. Per grandi distanze il campo si avvicina a quello di una carica puntiforme. Per $q<0$ il potenziale al centro è invece minimo.

## 13. Formulario riepilogativo

| Grandezza | Formula |
|---|---|
| Differenza di potenziale | $V_B-V_A=-\int_A^B\vec E\cdot d\vec s$ |
| Campo dal potenziale | $\vec E=-\nabla V$ |
| Lavoro elettrico | $L_{AB}=q(V_A-V_B)$ |
| Equipotenziale | $V=C$ |
| Circuitazione elettrostatica | $\oint\vec E\cdot d\vec s=0$ |
| Rotore | $\nabla\times\vec E=0$ |
| Gauss locale | $\nabla\cdot\vec E=\rho/\varepsilon_0$ |
| Poisson | $\nabla^2V=-\rho/\varepsilon_0$ |
| Laplace | $\nabla^2V=0$ |
| Dipolo lontano: potenziale | $V\simeq k_ep\cos\theta/r^2$ |
| Dipolo lontano: campo radiale | $E_r=2k_ep\cos\theta/r^3$ |
| Dipolo lontano: campo polare | $E_\theta=k_ep\sin\theta/r^3$ |
| Disco: potenziale assiale | $V=\sigma(\sqrt{R^2+z^2}-|z|)/(2\varepsilon_0)$ |
| Disco: campo assiale ($z>0$) | $E_z=\sigma(1-z/\sqrt{R^2+z^2})/(2\varepsilon_0)$ |
| Anello: potenziale assiale | $V=k_eq/\sqrt{R^2+x^2}$ |
| Anello: campo assiale | $E_x=k_eqx/(R^2+x^2)^{3/2}$ |

Costanti: $k_e\simeq8.99\cdot10^9\,\mathrm{N\,m^2/C^2}$, $\varepsilon_0\simeq8.85\cdot10^{-12}\,\mathrm{F/m}$.

## 14. Quesiti d'esame delle dispense (pp. 18–19)

> [!question]- Q1. Come si determina il campo elettrostatico noto il potenziale?
> Si calcola l'opposto del gradiente del potenziale: $\vec E=-\nabla V$. Le componenti sono le derivate parziali di V cambiate di segno.

> [!question]- Q2. Cosa afferma il teorema di Stokes per il campo elettrostatico?
> $$\oint_\gamma\vec E\cdot d\vec s=\int_\Sigma(\nabla\times\vec E)\cdot\hat n\,d\Sigma$$
> La circuitazione elettrostatica è nulla lungo ogni percorso chiuso. Ne consegue che il campo è irrotazionale: $\nabla\times\vec E=0$.

> [!question]- Q3. Quale equazione mette in relazione il potenziale e la distribuzione di carica?
> L'equazione di Poisson: $\nabla^2 V=-\rho/\varepsilon_0$. Si ricava sostituendo $\vec E=-\nabla V$ nella legge di Gauss locale. Se $\rho=0$, diventa l'equazione di Laplace.

## 15. Autovalutazione – Esercizi aggiuntivi

Questi esercizi sono aggiunti per il ripasso e non provengono direttamente dalle dispense. Si usano unità SI.

> [!question]- 1. Dato V(x,y,z)=3x²−2y+5, calcola il campo.
> Derivando rispetto a ogni coordinata: $\vec E=-6x\hat x+2\hat y$. La componente z è nulla. Nel punto x=2 m: $\vec E=-12\hat x+2\hat y\,\mathrm{V/m}$.

> [!question]- 2. Un campo uniforme di 200 V/m è diretto lungo x positivo. Qual è la variazione di potenziale per uno spostamento di 0.30 m nel medesimo verso?
> $\Delta V=-E\Delta x=-60\,\mathrm V$. Per uno spostamento perpendicolare la variazione sarebbe nulla.

> [!question]- 3. Dato V=4x²+2y²−6z², verifica se la regione contiene carica volumetrica.
> $\nabla^2V=8+4-12=0$. Per Poisson $\rho=0$, ma il campo non è necessariamente nullo.

> [!question]- 4. Dato V=5x², determina la densità di carica.
> $\nabla^2V=10\,\mathrm{V/m^2}$. Quindi $\rho=-10\varepsilon_0\simeq-8.85\cdot10^{-11}\,\mathrm{C/m^3}$.

> [!question]- 5. Per un anello di raggio 0.20 m e carica 4 nC, calcola potenziale e campo al centro.
> $V(0)=k_eq/R=179.8\,\mathrm V$. Per simmetria $\vec E(0)=0$.

> [!question]- 6. A grande distanza da un dipolo, cosa accade al potenziale e al campo sul piano equatoriale?
> Il potenziale è nullo per simmetria. Il campo è opposto al momento di dipolo: $\vec E=-k_e\vec p/r^3$. Raddoppiando r il modulo diventa un ottavo, se resta valida l'approssimazione di grande distanza.

## 16. Precisazioni ed errori da evitare

- P. 4: il campo conservativo è $\vec E=-\nabla V$; la scrittura “campo ΔV” nella slide è impropria.
- P. 13 e p. 15: nella convenzione geometrica delle figure e della formula del gradiente, $\theta$ è l'angolo polare, non azimutale. L'angolo azimutale è $\phi$.
- P. 17: il campo del disco riportato è riferito al semiasse positivo; usare il valore assoluto nel potenziale.
- Pp. 22–23: tre cariche, non quattro; il campo numerico corretto è $4.2\cdot10^7\,\mathrm{N/C}$ in modulo.
- P. 25: massimo del potenziale al centro dell'anello solo per carica positiva.
- Non confondere $V=0$ con $\nabla V=0$.
- Non confondere derivata prima (gradiente) con derivata seconda (Laplaciano).
- Il potenziale si somma algebricamente; il campo si somma vettorialmente.
- Le formule approssimate del dipolo richiedono $r\gg d$.

## 17. Checklist di ripasso

- [ ] So dimostrare $\vec E=-\nabla V$ dal differenziale.
- [ ] So calcolare tutte le componenti cartesiane del campo.
- [ ] So spiegare perché le linee di campo sono ortogonali alle equipotenziali.
- [ ] So enunciare Stokes e spiegare l'irrotazionalità.
- [ ] So ricavare Poisson dalla legge di Gauss locale.
- [ ] So riconoscere quando applicare Laplace.
- [ ] So usare il gradiente sferico e cilindrico.
- [ ] So ricavare le componenti del campo di un dipolo lontano.
- [ ] So svolgere gli esercizi su disco, quadrato, triangolo e anello.
- [ ] So rispondere ai tre quesiti d'esame senza consultare gli appunti.
