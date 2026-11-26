---
title: Lezione 58 - Energia elettrostatica nei condensatori
lezione: 58
materia: Fisica
tags:
  - fisica
  - elettrostatica
  - condensatori
  - energia
---
# Lezione 58 — Energia elettrostatica nei condensatori

**Fonte:** dispense eCampus, lezione 58, pp. 1–20.

**Prerequisiti:** [[Lezione 54 - Il potenziale elettrostatico]], [[Lezione 56 - Conduttori e capacità elettrica]], [[Lezione 57 - I condensatori]].

> [!abstract] Obiettivi
> - Ricavare l'energia immagazzinata durante la carica di un condensatore.
> - Interpretare l'energia come proprietà del campo elettrico.
> - Calcolare forza e pressione sulle armature, distinguendo carica costante e tensione costante.

## 1. Energia elettrostatica di un condensatore (pp. 3–5)

Un condensatore inizialmente scarico viene caricato trasferendo progressivamente carica da un'armatura all'altra. Le armature acquisiscono cariche $+Q$ e $-Q$. Quando è già stata trasferita una carica $q$, la differenza di potenziale istantanea è $V'=q/C$.

Per trasferire un ulteriore elemento di carica $dq$ contro il campo occorre il lavoro elementare:

$$dL=V'dq=\frac{q}{C}dq$$

Integrando dalla situazione scarica fino alla carica finale, a capacità costante:

$$L=\int_0^Q\frac{q}{C}dq=\frac{Q^2}{2C}$$

Il lavoro contro la forza elettrostatica conservativa viene immagazzinato come energia potenziale del sistema. Poiché $Q=CV$:

> [!important] Formula fondamentale
> $$\boxed{U_e=\frac{Q^2}{2C}=\frac12 CV^2=\frac12 QV}$$
> L'energia si misura in joule (J). Qui $V$ è la differenza di potenziale tra le armature e $Q$ è il modulo della carica di una singola armatura.

Il fattore $1/2$ nasce dal fatto che durante la carica la tensione aumenta da zero al valore finale: non è costante. Nel diagramma ideale $V'(q)$, il lavoro è l'area del triangolo sotteso dalla retta $q/C$.

| Dati disponibili | Formula più comoda |
|---|---|
| $Q,C$ | $U_e=Q^2/(2C)$ |
| $C,V$ | $U_e=CV^2/2$ |
| $Q,V$ | $U_e=QV/2$ |

La stessa espressione vale per un conduttore isolato carico, assumendo il potenziale nullo all'infinito: si può interpretare come un condensatore con seconda armatura all'infinito.

> [!note] Precisazione
> L'energia finale immagazzinata dipende dallo stato finale, ma il lavoro totale fornito da un generatore reale può includere dissipazioni. L'integrale precedente rappresenta il lavoro contro il campo elettrostatico.

## 2. Energia di un sistema di cariche (pp. 6–7)

Per assemblare un sistema di cariche puntiformi si portano le cariche dall'infinito alle rispettive posizioni. Il potenziale $V_i$ nella posizione della carica $q_i$ è quello prodotto da tutte le altre cariche.

$$V_i=\sum_{j\ne i}\frac{q_j}{4\pi\varepsilon_0r_{ij}}$$

$$U_{tot}=\frac12\sum_i q_iV_i=\frac12\sum_i\sum_{j\ne i}\frac{q_iq_j}{4\pi\varepsilon_0r_{ij}}$$

Forma equivalente, contando ogni coppia una sola volta:

$$U_{tot}=\frac{1}{4\pi\varepsilon_0}\sum_{i<j}\frac{q_iq_j}{r_{ij}}$$

Il fattore $1/2$ impedisce di conteggiare due volte la medesima interazione. Si esclude l'auto-interazione ($i=j$).

Per una distribuzione continua regolare, la somma si trasforma in integrale:

$$U_e=\frac12\int \rho V\,d\mathcal V$$

Per un conduttore equipotenziale con densità superficiale $\sigma$:

$$U_e=\frac12\int_S V\sigma\,dS=\frac12 VQ$$

Per un sistema di conduttori $U_e=\frac12\sum_i Q_iV_i$. Nel condensatore a due armature:

$$U_e=\frac12(QV_1-QV_2)=\frac12 Q(V_1-V_2)$$

Si ritrova quindi la formula precedente.

## 3. Densità di energia elettrostatica (pp. 9–11)

L'energia può essere associata al campo anziché direttamente alle cariche. Consideriamo un condensatore piano ideale nel vuoto, con armature di area $S$ e distanza $d$, trascurando gli effetti di bordo.

$$C=\frac{\varepsilon_0 S}{d},\qquad V=Ed,\qquad \mathcal V=Sd$$

Qui $\mathcal V$ indica il volume, mentre $V$ indica la tensione (nelle dispense la stessa lettera è usata anche per il volume).

Sostituendo nella formula energetica:

$$U_e=\frac12\frac{\varepsilon_0S}{d}(Ed)^2=\frac12\varepsilon_0E^2Sd=\frac12\varepsilon_0E^2\mathcal V$$

> [!important] Densità di energia nel vuoto
> $$\boxed{u_e=\frac{U_e}{\mathcal V}=\frac12\varepsilon_0E^2}$$
> Unità SI: $\mathrm{J/m^3}$. È una grandezza scalare non negativa.

La formula locale è valida anche se il campo non è uniforme:

$$dU_e=u_e\,d\mathcal V=\frac12\varepsilon_0E^2\,d\mathcal V$$

$$\boxed{U_e=\int_{\mathcal V}\frac12\varepsilon_0E^2\,d\mathcal V}$$

Per l'energia totale bisogna integrare su tutto lo spazio in cui il campo è presente. Se il campo raddoppia, la densità energetica quadruplica.

> [!note] Precisazione sulle cariche puntiformi
> L'integrale del campo totale può divergere per cariche puntiformi ideali, a causa dell'autoenergia; la somma delle energie di interazione del paragrafo 2 esclude invece i termini di auto-interazione.

## 4. Forza tra le armature (pp. 12–14)

Le armature di carica opposta si attraggono. Il diagramma a p. 12 mostra l'armatura negativa fissa a sinistra e quella positiva mobile a destra. Indichiamo con $x$ la separazione, positiva verso destra, così una forza attrattiva ha componente $F_x<0$.

### 4.1 Condensatore isolato: carica costante

Quando il generatore è scollegato, $Q$ resta costante, mentre capacità e tensione possono cambiare.

$$C(x)=\frac{\varepsilon_0S}{x},\qquad U_e(x)=\frac{Q^2x}{2\varepsilon_0S}$$

$$dU_e=\frac{Q^2}{2\varepsilon_0S}dx=\frac{\sigma^2S}{2\varepsilon_0}dx$$

La forza conservativa è l'opposto della derivata dell'energia rispetto alla separazione:

$$\boxed{F_x=-\frac{dU_e}{dx}=-\frac{Q^2}{2\varepsilon_0S}=-\frac{\sigma^2S}{2\varepsilon_0}}$$

Il segno negativo indica attrazione; il modulo è positivo. Avvicinando le armature ($dx<0$), la capacità aumenta, la tensione diminuisce e l'energia immagazzinata diminuisce. Nel modello ideale il campo $E=Q/(\varepsilon_0S)$ e il modulo della forza restano costanti.

### 4.2 Condensatore collegato al generatore: tensione costante

Il generatore mantiene $V$ costante. Ora $Q=CV$ varia con la separazione.

$$U_e=\frac12 CV^2=\frac{\varepsilon_0SV^2}{2x}$$

$$dC=-\frac{\varepsilon_0S}{x^2}dx,\qquad dU_e=\frac12 V^2dC=-\frac{\varepsilon_0SV^2}{2x^2}dx$$

Quando le armature si avvicinano, $dC>0$ e $dU_e>0$. Ciò non significa che la forza sia repulsiva: il generatore fornisce energia.

Lavoro elettrico fornito dal generatore:

$$dL_{gen}=VdQ=V^2dC,\qquad dU_{gen}=-V^2dC$$

Bilancio energetico (sistema condensatore + generatore):

$$dU_{sist}=dU_e+dU_{gen}=-\frac12V^2dC$$

Il lavoro meccanico della forza attrattiva è quindi:

$$dL_{mecc}=-dU_{sist}=\frac12V^2dC=dU_e$$

$$\boxed{F_x=\frac12 V^2\frac{dC}{dx}=-\frac{\varepsilon_0SV^2}{2x^2}=-\frac{\sigma^2S}{2\varepsilon_0}}$$

La metà dell'energia fornita dal generatore aumenta l'energia del campo, l'altra metà corrisponde al lavoro meccanico di avvicinamento (nel bilancio ideale delle dispense).

> [!warning] Errore da evitare
> A tensione costante non applicare direttamente $F_x=-dU_e/dx$ considerando il solo condensatore: si otterrebbe il verso sbagliato. Bisogna includere lo scambio energetico con il generatore.

### 4.3 Confronto quando la distanza diminuisce

| Grandezza | $Q$ costante (isolato) | $V$ costante (collegato) |
|---|---|---|
| Capacità $C$ | aumenta | aumenta |
| Carica $Q$ | costante | aumenta |
| Tensione $V$ | diminuisce | costante |
| Campo $E$ | costante | aumenta |
| Energia $U_e$ | diminuisce | aumenta |
| Modulo della forza | costante | aumenta |
| Verso della forza | attrattivo | attrattivo |

## 5. Pressione elettrostatica (p. 16)

La pressione elettrostatica è il modulo della forza per unità di superficie. Per le armature ideali:

$$P_e=\frac{|F_x|}{S}=\frac{\sigma^2}{2\varepsilon_0}$$

Poiché $E=\sigma/\varepsilon_0$ in modulo:

$$\boxed{P_e=\frac12\varepsilon_0E^2=u_e}$$

L'unità di misura è il pascal: $1\,\mathrm{Pa}=1\,\mathrm{N/m^2}=1\,\mathrm{J/m^3}$.

La relazione vale localmente sulla superficie di un conduttore in equilibrio elettrostatico nel vuoto, dove il campo appena esterno è normale alla superficie. Nel caso delle due armature la forza è attrattiva.

> [!tip] Interpretazione del fattore 1/2 (approfondimento)
> Ogni armatura subisce il campo prodotto dall'altra, pari a $E/2$ nel modello di piani infiniti; non si deve usare l'intero campo tra le piastre come campo agente sulla stessa armatura. Pertanto $|F|=Q E/2$.

## 6. Esercizi delle dispense svolti

Usiamo $\varepsilon_0=8.854\times10^{-12}\,\mathrm{F/m}$ e $g=9.81\,\mathrm{m/s^2}$.

### Esercizio 1 — Elettrometro a bilancia (p. 17)

**Dati:** $S=400\,\mathrm{cm^2}=0.04\,\mathrm{m^2}$, $d=5\,\mathrm{mm}=0.005\,\mathrm m$, $m=20\,\mathrm g=0.020\,\mathrm{kg}$. Determinare la tensione $V$.

La figura mostra una bilancia a bracci uguali, con una massa da un lato e un'armatura mobile dall'altro. All'equilibrio il peso bilancia la forza elettrostatica.

$$mg=|F|=\frac12\varepsilon_0 E^2S=\frac12\varepsilon_0\frac{V^2}{d^2}S$$

Isolando $V$:

$$V=\sqrt{\frac{2mgd^2}{\varepsilon_0S}}$$

$$V=\sqrt{\frac{2(0.020)(9.81)(0.005)^2}{(8.854\times10^{-12})(0.04)}}$$

$$\boxed{V\approx5.26\times10^3\,\mathrm V=5.26\,\mathrm{kV}}$$

### Esercizio 2 — Condensatore piano (p. 18)

**Dati:** $S=40\,\mathrm{cm^2}=4\times10^{-3}\,\mathrm{m^2}$, $d=1\,\mathrm{mm}=10^{-3}\,\mathrm m$, $V_0=600\,\mathrm V$.

**a) Capacità**

$$C=\frac{\varepsilon_0S}{d}=3.5416\times10^{-11}\,\mathrm F=\boxed{35.4\,\mathrm{pF}}$$

**b) Carica su ciascuna armatura**

$$Q=CV_0=(3.5416\times10^{-11})(600)=2.125\times10^{-8}\,\mathrm C$$

$$\boxed{Q\approx21.2\,\mathrm{nC}}$$

Le armature hanno cariche $+Q$ e $-Q$.

**c) Energia immagazzinata**

$$U_e=\frac12 CV_0^2=\frac12(3.5416\times10^{-11})(600)^2\approx\boxed{6.4\times10^{-6}\,\mathrm J}$$

**d) Campo elettrico**

$$E=\frac{V_0}{d}=\boxed{6\times10^5\,\mathrm{V/m}}$$

Diretto dalla piastra positiva alla negativa.

**e) Densità di energia**

$$u_e=\frac12\varepsilon_0E^2\approx\boxed{1.6\,\mathrm{J/m^3}}$$

Verifica: $\mathcal V=Sd=4\times10^{-6}\,\mathrm{m^3}$, quindi $U_e=u_e\mathcal V\approx6.4\times10^{-6}\,\mathrm J$.

### Esercizio 3 — Sfera metallica isolata (p. 19)

**Dati:** diametro $d=10\,\mathrm{cm}$, raggio $R=d/2=0.05\,\mathrm m$, potenziale $V_0=8000\,\mathrm V$ rispetto all'infinito. Determinare la densità di energia appena fuori dalla superficie.

Per una sfera conduttrice isolata:

$$V_0=\frac{Q}{4\pi\varepsilon_0R},\qquad E(R^+)=\frac{Q}{4\pi\varepsilon_0R^2}=\frac{V_0}{R}$$

$$E(R^+)=\frac{8000}{0.05}=1.6\times10^5\,\mathrm{V/m}$$

$$u_e=\frac12(8.854\times10^{-12})(1.6\times10^5)^2\approx\boxed{0.11\,\mathrm{J/m^3}}$$

All'interno del metallo in equilibrio $E=0$, perciò la densità di energia elettrica è nulla.

## 7. Formulario riepilogativo

| Grandezza | Formula | Unità SI |
|---|---|---|
| Capacità | $C=Q/V$ | F |
| Energia del condensatore | $U_e=Q^2/(2C)=CV^2/2=QV/2$ | J |
| Energia di conduttori | $U_e=\frac12\sum_iQ_iV_i$ | J |
| Capacità piana nel vuoto | $C=\varepsilon_0S/d$ | F |
| Campo tra le armature | $E=V/d=\sigma/\varepsilon_0$ (moduli) | V/m |
| Densità energetica | $u_e=\varepsilon_0E^2/2$ | J/m³ |
| Energia del campo | $U_e=\int u_e\,d\mathcal V$ | J |
| Forza attrattiva (modulo) | $\lvert F\rvert=\sigma^2S/(2\varepsilon_0)=\varepsilon_0SE^2/2$ | N |
| Pressione | $P_e=\lvert F\rvert/S=\varepsilon_0E^2/2$ | Pa |

## 8. Quesiti d'esame delle dispense (p. 20)

> [!question]- Q1. A quanto equivale l'energia elettrostatica di un condensatore carico?
> L'energia immagazzinata è il lavoro speso contro il campo per caricare il condensatore. Vale:
> $$U_e=\frac12CV^2=\frac12QV=\frac{Q^2}{2C}$$

> [!question]- Q2. Come si esprime la densità di energia elettrostatica in una regione in cui è presente un campo E?
> Nel vuoto l'energia per unità di volume è:
> $$u_e=\frac12\varepsilon_0E^2$$

## 9. Autovalutazione — esercizi aggiuntivi

Questi esercizi sono aggiunti per il ripasso, non fanno parte delle slide.

> [!question]- 1. Un condensatore da 10 µF è caricato a 12 V. Qual è la sua energia?
> $U_e=CV^2/2=0.00072\,\mathrm J=0.72\,\mathrm{mJ}$.

> [!question]- 2. Un condensatore da 4 µF immagazzina 8 µC. Calcola tensione ed energia.
> $V=Q/C=2\,\mathrm V$; $U_e=QV/2=8\,\mu\mathrm J$.

> [!question]- 3. Un campo uniforme vale 100 000 V/m. Quanto valgono densità energetica e pressione su una superficie conduttrice normale al campo?
> $u_e=\varepsilon_0E^2/2\approx0.0443\,\mathrm{J/m^3}$; $P_e\approx0.0443\,\mathrm{Pa}$.

> [!question]- 4. La distanza tra le armature di un condensatore isolato si dimezza. Come variano capacità, tensione, energia e forza?
> La capacità raddoppia, tensione ed energia si dimezzano, campo e forza restano costanti (modello ideale).

> [!question]- 5. Stessa variazione, ma con il generatore collegato.
> Capacità, carica, campo ed energia raddoppiano; la forza quadruplica. La tensione rimane costante.

> [!question]- 6. Due armature di area 0.02 m² distano 2 mm, con tensione di 100 V. Calcola il modulo della forza.
> $E=100/0.002=5\times10^4\,\mathrm{V/m}$.
> $F=\varepsilon_0SE^2/2\approx2.21\times10^{-4}\,\mathrm N$, attrattiva.

## 10. Precisazioni e possibili refusi nelle dispense

- **P. 6:** nella doppia sommatoria va esplicitata l'esclusione $i=j$ per evitare l'auto-interazione.
- **P. 12:** la derivata negativa dell'energia dà la componente orientata della forza, non il suo modulo.
- **P. 13:** il lavoro positivo durante l'avvicinamento non implica una forza repulsiva: il generatore alimenta l'aumento dell'energia elettrostatica. Il simbolo $dV$ alla fine della formula indica una variazione di volume, non di tensione; qui si usa $d\mathcal V$.
- **P. 16:** nella definizione della pressione si usa il modulo della forza, non la componente negativa lungo l'asse.
- **P. 18:** la soluzione indica l'energia con $E$; in questi appunti si usa $U_e$ per distinguerla dal campo elettrico $E$.

## 11. Checklist di ripasso

- [ ] So ricavare $U_e$ integrando il lavoro elementare.
- [ ] So scegliere fra le tre espressioni dell'energia.
- [ ] So spiegare il fattore $1/2$ nella somma delle interazioni.
- [ ] So distinguere tensione, volume e densità energetica.
- [ ] So calcolare $u_e$ e integrare l'energia del campo.
- [ ] So distinguere condensatore isolato e collegato al generatore.
- [ ] So ricavare la forza attrattiva e il suo verso.
- [ ] So spiegare il bilancio energetico a tensione costante.
- [ ] So calcolare la pressione elettrostatica.
- [ ] So risolvere i tre esercizi delle dispense senza consultare le soluzioni.

> [!summary] Da ricordare per l'esame
> $$U_e=\frac12CV^2,\qquad u_e=P_e=\frac12\varepsilon_0E^2$$
> Le armature si attraggono sia a carica costante sia a tensione costante; cambia il bilancio energetico perché nel secondo caso interviene il generatore.
