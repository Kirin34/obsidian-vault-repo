---
lezione: 54
materia: Fisica
argomento: Potenziale elettrostatico
tags:
  - fisica
  - elettrostatica
  - universita
---

# Lezione 54 - Il potenziale elettrostatico

**Fonte:** dispense eCampus, lezione 54, pp. 1–26.

**Collegamenti:** [[Lezione 51 - Il campo elettrico]] · [[Lezione 52 - Interazione tra cariche e campo elettrico]] · [[Lezione 53 - Il teorema di Gauss]]

> [!abstract] Obiettivi
> Comprendere il lavoro della forza elettrica, la conservatività del campo elettrostatico, il potenziale, la differenza di potenziale e la conservazione dell'energia. Ripassare inoltre le applicazioni del teorema di Gauss.

## 1. Lavoro della forza elettrica (pp. 3–4)

Una carica di prova $q$ si sposta nel campo generato da una carica puntiforme fissa $Q$. La forza è $\vec F=q\vec E$.

Il lavoro elementare è il prodotto scalare tra forza e spostamento:

$$dL=\vec F\cdot d\vec s=q\vec E\cdot d\vec s$$

Ponendo $k_e=1/(4\pi\varepsilon_0)$ e indicando con $\theta$ l'angolo tra la direzione radiale uscente e lo spostamento, si ha $dr=ds\cos\theta$. Pertanto:

$$dL=k_e\frac{Qq}{r^2}dr$$

Integrando tra le posizioni A e B:

$$L_{AB}=k_eQq\int_{r_A}^{r_B}\frac{dr}{r^2}$$

Poiché $\int r^{-2}dr=-1/r$:

$$\boxed{L_{AB}=k_eQq\left(\frac1{r_A}-\frac1{r_B}\right)}$$

Il disegno delle pp. 3–4 mostra una traiettoria curva: conta soltanto la proiezione radiale dello spostamento, non la forma del percorso.

> [!important] Campo conservativo
> Il lavoro dipende solo dalla posizione iniziale e finale. Per sovrapposizione il risultato si estende a sistemi di cariche fisse, discreti o continui. Su un percorso chiuso il lavoro è nullo:
> $$\oint\vec E\cdot d\vec s=0$$

## 2. Energia potenziale elettrostatica (pp. 5–6)

Si introduce una funzione scalare $U$ tale che:

$$\boxed{L_{AB}=U_A-U_B=-\Delta U}$$

Con $\Delta U=U_B-U_A$. L'energia potenziale si misura in joule (J).

Scegliendo $U(\infty)=0$ per una carica puntiforme sorgente:

$$\boxed{U(r)=k_e\frac{Qq}{r}}$$

- Cariche concordi: $Qq>0$, energia potenziale positiva.
- Cariche discordi: $Qq<0$, energia potenziale negativa.
- All'infinito: $U$ tende a zero.

Per una carica $q$ nel campo di più sorgenti fisse:

$$U(P)=k_e\sum_i\frac{Q_iq}{r_i}$$

$r_i$ è la distanza tra la sorgente $Q_i$ e il punto P. Questa è l'energia di interazione della carica di prova con le sorgenti, non l'energia totale di tutte le coppie di sorgenti.

## 3. Potenziale elettrostatico (p. 8)

> [!definition] Potenziale elettrico
> Energia potenziale per unità di carica di prova:
> $$\boxed{V=\frac Uq}$$

Il potenziale è una grandezza scalare che caratterizza il campo, indipendentemente dalla carica di prova. Si ha $U=qV$.

### Differenza di potenziale

$$\boxed{V_A-V_B=\int_A^B\vec E\cdot d\vec s}$$

Equivalentemente:

$$\Delta V=V_B-V_A=-\int_A^B\vec E\cdot d\vec s$$

$$L_{AB}=q(V_A-V_B)=-q\Delta V$$

> [!warning] Attenzione ai segni
> La differenza $V_A-V_B$ non è uguale a $\Delta V$, se si definisce quest'ultima come valore finale meno iniziale. Il lavoro della forza elettrica è positivo quando diminuisce U, anche se q è negativa.

### Potenziale di una carica puntiforme

Con riferimento $V(\infty)=0$:

$$\boxed{V(r)=k_e\frac Qr}$$

Il segno è quello della sorgente Q. Il potenziale varia come $1/r$, mentre il modulo del campo varia come $1/r^2$.

## 4. Potenziale di un sistema di cariche (p. 9)

### Distribuzione discreta

$$\boxed{V(P)=k_e\sum_{i=1}^{N}\frac{Q_i}{r_i}}$$

Si sommano algebricamente i potenziali, includendo il segno delle cariche. A differenza del campo elettrico, non occorre scomporre vettori in componenti.

### Distribuzione continua

Per densità volumetrica $\rho$:

$$dq=\rho(\vec r\,')d\tau'$$

$$V(\vec r)=k_e\int_{\mathcal V}\frac{\rho(\vec r\,')}{|\vec r-\vec r\,'|}d\tau'$$

In coordinate cartesiane il denominatore è:

$$|\vec r-\vec r\,'|=\sqrt{(x-x')^2+(y-y')^2+(z-z')^2}$$

La formula usa il riferimento all'infinito quando l'integrale converge. Per una distribuzione idealmente infinita può essere necessario scegliere un riferimento finito (precisazione integrativa).

## 5. Volt ed elettronvolt (p. 10)

| Grandezza | Simbolo | Unità SI |
|---|---|---|
| Carica | $q$ | C |
| Energia potenziale | $U$ | J |
| Potenziale | $V$ | V = J/C |
| Campo elettrico | $E$ | N/C = V/m |

$$1\,\mathrm V=1\,\mathrm{J/C}$$

$$1\,\mathrm{N/C}=1\,\mathrm{V/m}$$

L'elettronvolt (eV) è un'unità di energia, pari al modulo del lavoro associato a una carica elementare attraverso una differenza di potenziale di 1 V:

$$1\,\mathrm{eV}\approx1.60\times10^{-19}\,\mathrm J$$

> [!tip] Conversione
> Per passare da eV a J moltiplica per $1.60\times10^{-19}$; per il percorso inverso dividi per lo stesso fattore. Non confondere eV (energia) con V (potenziale).

## 6. Conservazione dell'energia (pp. 11–14)

Se la sola forza agente è quella elettrostatica, il teorema dell'energia cinetica dà:

$$L_{AB}=\frac12mv_B^2-\frac12mv_A^2=q(V_A-V_B)$$

Quindi:

$$\boxed{\frac12mv_A^2+qV_A=\frac12mv_B^2+qV_B}$$

$$\boxed{E_{tot}=K+U=\frac12mv^2+qV=\mathrm{costante}}$$

Formula operativa per la velocità finale (regime non relativistico):

$$v_B=\sqrt{v_A^2+\frac{2q}{m}(V_A-V_B)}$$

La quantità sotto radice deve essere non negativa affinché il punto B sia raggiungibile energeticamente.

### 6.1 Campo uniforme

Se $\vec E=E\hat z$:

$$V_A-V_B=E(z_B-z_A)$$

$$\boxed{V(z)=-Ez+C}$$

$$\frac12mv^2-qEz=\mathrm{costante}$$

Il potenziale diminuisce nella direzione del campo. L'energia potenziale varia linearmente con z, analogamente al caso gravitazionale uniforme.

### 6.2 Campo di una carica puntiforme

$$E_{tot}=\frac12mv^2+k_e\frac{Qq}{r}$$

Per cariche opposte e moto circolare uniforme, la forza attrattiva fornisce la forza centripeta:

$$\frac{mv^2}{r}=k_e\frac{|Qq|}{r^2}$$

$$K=\frac12 k_e\frac{|Qq|}{r},\qquad U=-k_e\frac{|Qq|}{r}$$

$$\boxed{E_{tot}=-\frac{k_e|Qq|}{2r}}$$

L'energia totale è negativa: per portare la particella all'infinito con velocità finale nulla bisogna fornire energia pari a $-E_{tot}$.

### 6.3 Modello di Bohr dell'idrogeno

Nel modello semplificato citato nelle dispense, protone ed elettrone hanno cariche $+e$ e $-e$. Per un'orbita di raggio $r_i$:

$$E_i=-\frac{k_e e^2}{2r_i}$$

L'energia necessaria per liberare l'elettrone da tale stato è $|E_i|$.

> [!warning] Precisazioni alle pp. 13–14
> A p. 13 il prodotto Qq compare senza valore assoluto nell'uguaglianza tra i moduli delle forze. Per cariche opposte occorre usare $|Qq|$, come avviene a p. 14. Inoltre la formula negativa a p. 14 rappresenta l'energia dello stato legato; l'energia da fornire per liberare l'elettrone è positiva. Le correzioni sono esplicitate qui per distinguere le formule dalle imprecisioni delle slide.

## 7. Esercizi svolti delle dispense

### 7.1 Sfera carica con cavità sferica (pp. 17–18)

Una sfera di raggio R e densità uniforme $\rho$ contiene una cavità sferica di raggio r, completamente interna. O è il centro della sfera, O' quello della cavità. Determinare il campo in un punto P' della cavità.

**Metodo:** sovrapposizione di una sfera piena con densità $+\rho$ e una seconda sfera con densità $-\rho$ centrata in O'. La seconda distribuzione cancella la prima nel volume della cavità.

Per il teorema di Gauss, il campo interno a una sfera uniformemente carica è $\vec E=\rho\vec r/(3\varepsilon_0)$.

Definiamo $\vec r_1=\overrightarrow{OP'}$ e $\vec r_2=\overrightarrow{O'P'}$.

$$\vec E_1=\frac{\rho}{3\varepsilon_0}\vec r_1,\qquad \vec E_2=-\frac{\rho}{3\varepsilon_0}\vec r_2$$

$$\vec E=\frac{\rho}{3\varepsilon_0}(\vec r_1-\vec r_2)$$

Dalla geometria del disegno a p. 18, $\vec r_1-\vec r_2=\overrightarrow{OO'}$.

$$\boxed{\vec E=\frac{\rho}{3\varepsilon_0}\overrightarrow{OO'}}$$

Il campo è uniforme in tutta la cavità; per densità positiva è diretto da O verso O'. Se i centri coincidono, il campo è nullo.

> [!important] Flusso nullo non significa campo nullo
> Una cavità priva di cariche può avere un campo non nullo, come mostra questo esercizio.

### 7.2 Sfera isolante uniformemente carica (pp. 19–21)

Dati: raggio a, densità $\rho$ uniforme, carica positiva Q.

$$Q=\frac43\pi a^3\rho$$

Scegliamo una superficie gaussiana sferica concentrica di raggio r. Per simmetria il campo è radiale e il flusso è $E4\pi r^2$.

**Esterno ($r>a$):** tutta Q è racchiusa.

$$E4\pi r^2=\frac Q{\varepsilon_0}\quad\Rightarrow\quad \boxed{E=\frac{Q}{4\pi\varepsilon_0r^2}}$$

**Interno ($r<a$):** la carica racchiusa è soltanto quella contenuta nel volume gaussiano.

$$q_{int}=\rho\frac43\pi r^3=Q\frac{r^3}{a^3}$$

$$E4\pi r^2=\frac{q_{int}}{\varepsilon_0}$$

$$\boxed{E=\frac{\rho r}{3\varepsilon_0}=\frac{Qr}{4\pi\varepsilon_0a^3}}$$

Come nel grafico a p. 21, E parte da zero, cresce linearmente fino alla superficie e decresce come $1/r^2$ all'esterno. Le due formule coincidono in $r=a$.

### 7.3 Filo infinito uniformemente carico (pp. 22–23)

Densità lineare positiva $\lambda$. Scegliamo un cilindro gaussiano coassiale al filo, di raggio r e lunghezza l.

- Basi: flusso nullo perché il campo è tangente alle basi.
- Superficie laterale: campo normale e costante in modulo, area $2\pi rl$.
- Carica interna: $q_{int}=\lambda l$.

$$E(2\pi rl)=\frac{\lambda l}{\varepsilon_0}$$

$$\boxed{E=\frac{\lambda}{2\pi\varepsilon_0r}}$$

Il campo è radiale uscente e decresce come $1/r$, più lentamente del campo della carica puntiforme. La figura a p. 22 illustra la superficie cilindrica.

### 7.4 Piano isolante infinito (pp. 24–26)

Densità superficiale uniforme $\sigma$. Si sceglie un cilindro che attraversa il piano simmetricamente, con basi di area A e asse perpendicolare al piano (figura p. 24).

Per simmetria, il campo è perpendicolare al piano. Per $\sigma>0$ è uscente su entrambi i lati. Il flusso laterale è nullo; le due basi forniscono $2EA$.

$$q_{int}=\sigma A$$

$$2EA=\frac{\sigma A}{\varepsilon_0}$$

$$\boxed{E=\frac{\sigma}{2\varepsilon_0}}$$

Il modulo non dipende dalla distanza dal piano (per densità negativa, usare $|\sigma|$ nel modulo e invertire il verso). Il campo è uniforme separatamente in ciascun semispazio.

## 8. Formulario riepilogativo

| Concetto | Formula |
|---|---|
| Costante di Coulomb | $k_e=1/(4\pi\varepsilon_0)$ |
| Lavoro elementare | $dL=q\vec E\cdot d\vec s$ |
| Lavoro tra A e B | $L_{AB}=q(V_A-V_B)=-\Delta U$ |
| Energia potenziale puntiforme | $U=k_eQq/r$ |
| Potenziale puntiforme | $V=k_eQ/r$ |
| Potenziale di più cariche | $V=k_e\sum_i Q_i/r_i$ |
| Differenza di potenziale | $V_A-V_B=\int_A^B\vec E\cdot d\vec s$ |
| Energia totale | $E_{tot}=mv^2/2+qV$ |
| Potenziale in campo uniforme lungo z | $V=-Ez+C$ |
| Energia orbitale circolare | $E_{tot}=-k_e|Qq|/(2r)$ |
| Gauss | $\oint\vec E\cdot d\vec S=q_{int}/\varepsilon_0$ |
| Sfera piena, interno | $E=\rho r/(3\varepsilon_0)$ |
| Sfera piena, esterno | $E=k_eQ/r^2$ |
| Filo infinito | $E=\lambda/(2\pi\varepsilon_0r)$ |
| Piano infinito | $E=\sigma/(2\varepsilon_0)$ |

## 9. Quesiti d'esame delle dispense (pp. 15–16)

> [!question]- 1. Come si definisce la differenza di potenziale tra due punti?
> $$V_A-V_B=\int_A^B\vec E\cdot d\vec s$$
> È il lavoro compiuto dal campo per unità di carica durante lo spostamento da A a B.

> [!question]- 2. Qual è il potenziale di una carica puntiforme e la sua unità di misura?
> Con riferimento nullo all'infinito:
> $$V(r)=\frac{Q}{4\pi\varepsilon_0r}$$
> Si misura in volt, equivalenti a J/C.

> [!question]- 3. Quale energia si conserva per una carica in moto sotto la sola azione del campo elettrico?
> Si conserva l'energia meccanica totale, somma di energia cinetica ed energia potenziale:
> $$E_{tot}=\frac12mv^2+qV=\mathrm{costante}$$

## 10. Autovalutazione (esercizi aggiuntivi, non presenti nelle slide)

Usa $k_e\approx9.0\times10^9\,\mathrm{N\,m^2/C^2}$.

> [!question]- 1. Una carica sorgente di 2 µC genera quale potenziale a 30 cm?
> $$V=9.0\times10^9\frac{2\times10^{-6}}{0.30}=6.0\times10^4\,\mathrm V$$

> [!question]- 2. Una carica positiva di 3 µC passa da 100 V a 40 V. Quanto lavoro compie il campo?
> $$L=q(V_A-V_B)=3\times10^{-6}(100-40)=1.8\times10^{-4}\,\mathrm J$$
> L'energia potenziale diminuisce della stessa quantità.

> [!question]- 3. Un elettrone parte da fermo e attraversa una differenza di potenziale finale meno iniziale di +200 V. Quale energia cinetica acquista?
> Poiché $q=-e$, $\Delta K=-q\Delta V=e\cdot200\,\mathrm V=200\,\mathrm{eV}\approx3.2\times10^{-17}\,\mathrm J$.

> [!question]- 4. Due sorgenti +Q e -Q sono equidistanti da P. Quanto vale il potenziale in P?
> È zero con riferimento all'infinito, perché i contributi scalari si cancellano. Il campo elettrico non è necessariamente nullo.

> [!question]- 5. In un campo uniforme di 500 V/m diretto lungo +z, quanto varia il potenziale per uno spostamento di 4 cm lungo +z?
> $$\Delta V=-E\Delta z=-500\cdot0.04=-20\,\mathrm V$$

> [!question]- 6. Se raddoppia la distanza da un filo infinito, come cambiano il suo campo e quello di una carica puntiforme?
> Il campo del filo si dimezza ($1/r$); quello della carica puntiforme diventa un quarto ($1/r^2$).

## 11. Errori da evitare

- Confondere potenziale V ed energia potenziale U.
- Dimenticare il segno di q o di Q nelle somme algebriche.
- Invertire $V_A-V_B$ e $\Delta V$.
- Confondere il volt con l'elettronvolt.
- Usare la carica totale al posto di quella racchiusa in una superficie gaussiana interna.
- Concludere che un flusso nullo implichi sempre un campo nullo.
- Applicare la conservazione dell'energia meccanica senza verificare l'assenza di lavori non conservativi.

## 12. Checklist di ripasso

- [ ] So ricavare il lavoro della forza elettrica integrando la legge di Coulomb.
- [ ] So spiegare perché il campo elettrostatico è conservativo.
- [ ] Distinguo campo, potenziale ed energia potenziale.
- [ ] So calcolare il potenziale di più cariche.
- [ ] So convertire eV in J.
- [ ] So applicare la conservazione dell'energia e gestire il segno della carica.
- [ ] So ricavare l'energia di un'orbita circolare attrattiva.
- [ ] So risolvere i quattro esercizi sul teorema di Gauss.
- [ ] So rispondere ai tre quesiti delle dispense senza consultare gli appunti.
