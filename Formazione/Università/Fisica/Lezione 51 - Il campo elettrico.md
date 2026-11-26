---
tags: [fisica, elettrostatica, campo-elettrico]
lezione: 51
corso: Fisica
---
# Lezione 51 — Il campo elettrico

> [!abstract] Obiettivi
> Definire il campo elettrico, calcolarlo per cariche puntiformi e distribuzioni continue, comprendere il dipolo elettrico e applicare il principio di sovrapposizione ad anelli e dischi carichi.

## 1. Il concetto di campo (pp. 2–5)
Un campo è una funzione delle coordinate spaziali, scalare oppure vettoriale. Il campo elettrico è il mediatore dell'interazione tra cariche: una carica sorgente genera un campo nello spazio e un'altra carica interagisce localmente con esso. Le variazioni dell'interazione non si propagano istantaneamente, in accordo con il limite relativistico della velocità della luce.

Si distingue tra:
- $Q$: carica sorgente, che genera il campo;
- $q$: carica di prova, utilizzata per misurarlo senza alterare significativamente la configurazione delle sorgenti.

$$
\boxed{\vec E=\lim_{q\to 0}\frac{\vec F}{q}}
$$

Per una carica di prova sufficientemente piccola:

$$\vec E=\frac{\vec F}{q},\qquad \vec F=q\vec E$$

Il campo è una grandezza **vettoriale**, misurata in $\mathrm{N/C}$. Non dipende dalla carica di prova. Se questa è positiva, la forza ha lo stesso verso del campo; se negativa, verso opposto.

> [!important] Campo e forza non sono la stessa cosa
> Raddoppiando la carica di prova raddoppia la forza, ma il campo prodotto dalle sorgenti rimane invariato.

## 2. Campo elettrostatico di una carica puntiforme (pp. 6–8)
Una carica ferma genera un campo elettrico stazionario, detto **elettrostatico**. Dalla legge di Coulomb:

$$\vec F=k_e\frac{Qq}{r^2}\hat u_r$$

Dividendo per $q$:

$$\boxed{\vec E=k_e\frac{Q}{r^2}\hat u_r=k_e\frac{Q}{r^3}\vec r}$$

$$k_e=\frac{1}{4\pi\varepsilon_0}\approx 8.99\times10^9\ \mathrm{N\,m^2/C^2}$$

Il modulo è $E=k_e|Q|/r^2$. Il campo è radiale: uscente da una carica positiva, entrante in una negativa. Raddoppiando la distanza, il modulo diventa un quarto.

Se la sorgente si trova in $\vec r_0=(x_0,y_0,z_0)$ e il punto di osservazione in $\vec r=(x,y,z)$:

$$\hat u_0=\frac{\vec r-\vec r_0}{|\vec r-\vec r_0|}$$
$$\vec E(\vec r)=k_e\frac{Q}{|\vec r-\vec r_0|^2}\hat u_0$$

### Linee di campo
La figura di p. 6 confronta cariche discordi e concordi. Nel primo caso le linee collegano la carica positiva a quella negativa; nel secondo, le linee delle due cariche positive si allontanano dalle sorgenti. Il vettore campo è tangente alle linee.

## 3. Principio di sovrapposizione (pp. 9–10)
Per più cariche sorgenti $Q_i$ poste in $\vec r_i$, la forza risultante è la somma vettoriale delle singole forze di Coulomb. Dividendo per la carica di prova si ottiene:

$$\boxed{\vec E_{tot}(\vec r)=\sum_i\vec E_i(\vec r)}$$
$$\vec E_{tot}=k_e\sum_i\frac{Q_i}{|\vec r-\vec r_i|^2}\hat u_i$$

> [!tip] Metodo di calcolo
> Calcola ogni campo separatamente, individua il verso, scomponi lungo gli assi e somma le componenti omologhe. Non sommare semplicemente i moduli.

## 4. Distribuzioni continue di carica (pp. 11–13)
Quando le singole cariche sono numerosissime e piccole rispetto alle dimensioni del sistema, è utile descriverle mediante una densità di carica.

| Distribuzione | Densità (uniforme) | Carica elementare | Unità SI |
|---|---|---|---|
| Volumetrica | $\rho=Q/V$ | $dq=\rho\,dV$ | C/m³ |
| Superficiale | $\sigma=Q/A$ | $dq=\sigma\,dA$ | C/m² |
| Lineare | $\lambda=Q/L$ | $dq=\lambda\,dl$ | C/m |

Per densità volumetrica non uniforme:

$$Q=\int_V\rho(x,y,z)\,dV$$

Un elemento di carica in posizione $\vec r'$ produce nel punto $\vec r$:

$$d\vec E=k_e\frac{dq}{|\vec r-\vec r'|^2}\hat u$$

Per sovrapposizione, passando dalla somma all'integrale:

$$\boxed{\vec E=k_e\int_V\frac{\rho(\vec r')}{|\vec r-\vec r'|^2}\hat u\,dV'}$$

Il versore $\hat u$ va dall'elemento sorgente al punto di osservazione e varia generalmente durante l'integrazione. Per superfici e linee si sostituisce $\rho dV'$ con $\sigma dA'$ o $\lambda dl'$.

## 5. Dipolo elettrico (pp. 15–18)
Un dipolo è formato da due cariche $+q$ e $-q$ di uguale modulo, separate da una distanza fissa $d$.

Il **momento di dipolo elettrico** è:

$$\boxed{\vec p=q\vec d}$$

Il vettore $\vec d$ è orientato dalla carica negativa verso quella positiva. Il modulo è $p=qd$ e l'unità è $\mathrm{C\,m}$.

### Campo sull'asse perpendicolare al dipolo
Come nella figura di p. 16, poniamo le cariche sull'asse $z$ in $\pm d/2$ e il punto P sull'asse $x$. La distanza di P da ciascuna carica è:

$$s=\sqrt{x^2+d^2/4}$$

I due campi hanno uguale modulo $k_eq/s^2$. Le componenti lungo $x$ si annullano, quelle lungo $z$ si sommano verso la carica negativa. Poiché $\sin\theta=d/(2s)$:

$$E_z=-2\frac{k_eq}{s^2}\sin\theta=-\frac{k_eqd}{s^3}$$

$$\boxed{\vec E=-\frac{k_e\vec p}{(x^2+d^2/4)^{3/2}}}$$

A grande distanza ($x\gg d$, con $x>0$):

$$\boxed{\vec E\approx-\frac{k_e\vec p}{x^3}}$$

> [!warning] Nota sulle dispense
> La formula finale di p. 17 presenta un apparente fattore 2 in eccesso rispetto a p. 18. Qui si usa il risultato di p. 18, coerente con la somma delle componenti e con $\sin\theta=d/(2s)$.

Il campo del dipolo, sull'asse perpendicolare e a grande distanza, decresce come $1/x^3$, più rapidamente del campo di una carica puntiforme.

## 6. Esercizio svolto — Anello carico (pp. 19–20)
**Dati:** anello di raggio $a$, carica positiva totale $Q$ uniformemente distribuita. Calcolare il campo in P sull'asse, a distanza $x$ dal centro.

1. Consideriamo un elemento infinitesimo $dq$.
2. La distanza da P è $r=\sqrt{x^2+a^2}$.
3. Per simmetria le componenti trasversali si cancellano; rimane la componente assiale.

$$dE=k_e\frac{dq}{r^2},\qquad \cos\theta=\frac{x}{r}$$
$$dE_x=k_e\frac{x\,dq}{(x^2+a^2)^{3/2}}$$

Integrando sull'intero anello, $\int dq=Q$:

$$\boxed{E_x=k_e\frac{Qx}{(x^2+a^2)^{3/2}}}$$

## 7. Esercizio svolto — Disco carico (pp. 21–22)
**Dati:** disco di raggio $R$, densità superficiale positiva uniforme $\sigma$. Calcolare il campo sull'asse a distanza $x>0$.

Si scompone il disco in anelli concentrici di raggio $r$ e spessore $dr$:

$$dA=2\pi r\,dr,\qquad dq=2\pi\sigma r\,dr$$

Applicando il risultato dell'anello:

$$dE_x=k_e\frac{x\,2\pi\sigma r\,dr}{(x^2+r^2)^{3/2}}$$

Integrando dal centro al bordo del disco:

$$E_x=\frac{\sigma x}{2\varepsilon_0}\int_0^R\frac{r\,dr}{(x^2+r^2)^{3/2}}$$

$$\boxed{E_x=\frac{\sigma}{2\varepsilon_0}\left(1-\frac{x}{\sqrt{x^2+R^2}}\right)}$$

### Limite del piano infinito
Se $R\gg x$, il rapporto $x/\sqrt{x^2+R^2}$ tende a zero:

$$\boxed{E=\frac{\sigma}{2\varepsilon_0}}$$

Il campo del piano infinito è indipendente dalla distanza ed è perpendicolare al piano.

## 8. Formulario rapido
| Grandezza | Formula |
|---|---|
| Definizione di campo | $\vec E=\vec F/q$ |
| Forza elettrica | $\vec F=q\vec E$ |
| Carica puntiforme | $\vec E=k_eQ\hat u_r/r^2$ |
| Sovrapposizione | $\vec E=\sum_i\vec E_i$ |
| Momento di dipolo | $\vec p=q\vec d$ |
| Dipolo lontano, asse perpendicolare | $\vec E\approx-k_e\vec p/x^3$ |
| Anello, asse | $E_x=k_eQx/(x^2+a^2)^{3/2}$ |
| Disco, asse positivo | $E_x=\frac{\sigma}{2\varepsilon_0}(1-\frac{x}{\sqrt{x^2+R^2}})$ |
| Piano infinito, modulo (densità positiva) | $E=\sigma/(2\varepsilon_0)$ |

## 9. Quesiti delle dispense (pp. 23–24)
> [!question]- 1. Come viene definito il campo elettrico?
> È il rapporto vettoriale tra la forza elettrica agente su una carica di prova e la carica stessa, nel limite in cui questa non perturba le sorgenti: $\vec E=\lim_{q\to0}\vec F/q$.

> [!question]- 2. Qual è il campo generato da una carica puntiforme?
> $\vec E=\frac{1}{4\pi\varepsilon_0}\frac{Q}{r^2}\hat u_r$. È radiale e il modulo diminuisce con il quadrato della distanza.

> [!question]- 3. Cos'è un dipolo e come si definisce il suo momento?
> Due cariche uguali in modulo e opposte in segno, a distanza fissa $d$. Il momento è $\vec p=q\vec d$, orientato dalla negativa alla positiva.

## 10. Autovalutazione — domande aggiuntive
> [!question]- Se raddoppia la distanza da una carica puntiforme, cosa succede al campo?
> Diventa un quarto del valore iniziale.

> [!question]- Perché il campo sull'asse dell'anello ha solo componente assiale?
> Le componenti trasversali di elementi diametralmente opposti si cancellano per simmetria.

> [!question]- La carica totale nulla del dipolo implica campo nullo ovunque?
> No. Le due cariche occupano posizioni diverse e i loro contributi non si annullano generalmente.

## Checklist di ripasso
- [ ] Distinguere carica sorgente e carica di prova.
- [ ] Ricavare il campo dalla legge di Coulomb.
- [ ] Applicare la sovrapposizione vettoriale.
- [ ] Distinguere le tre densità di carica.
- [ ] Ricavare il campo del dipolo sull'asse perpendicolare.
- [ ] Ripetere le integrazioni per anello e disco.
- [ ] Rispondere ai tre quesiti delle dispense senza consultare gli appunti.

---
Fonte: eCampus, Fisica, Lezione 51 — Il campo elettrico, sessioni di studio 1 e 3, 24 pagine. Le domande di autovalutazione aggiuntive sono rielaborazioni didattiche.
