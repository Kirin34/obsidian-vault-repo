## Carica elettrica

Esistono cariche positive e negative. Cariche dello stesso segno si respingono; cariche di segno opposto si attraggono.

Un corpo neutro non è privo di particelle cariche: ha una carica totale positiva e negativa che si compensano.

| Particella | Carica |
| --- | --- |
| Elettrone | $-e$ |
| Protone | $+e$ |
| Neutrone | $0$ |

Il valore della carica elementare è circa:

$$
e=1.602\cdot10^{-19}\,\mathrm C
$$

Per i corpi ordinari considerati nel corso, la carica netta è quantizzata:

$$
q=Ne,\qquad N\in\mathbb Z
$$

La carica totale di un sistema isolato si conserva: elettrizzare un corpo significa trasferire o ridistribuire cariche.

## Unità di misura

La carica si misura in **coulomb**, simbolo C:

$$
1\,\mathrm C=1\,\mathrm{A\,s}
$$

Una corrente di $1$ A trasporta $1$ C in $1$ s. Conversioni utili: $1\,\mu\mathrm C=10^{-6}$ C e $1\,\mathrm{nC}=10^{-9}$ C.

## Conduttori e isolanti

| Materiale | Comportamento delle cariche |
| --- | --- |
| Conduttore, per esempio metallo | I portatori mobili si ridistribuiscono facilmente |
| Isolante, per esempio vetro o plastica | Le cariche trasferite tendono a rimanere localizzate |

Nei metalli il trasporto è dovuto principalmente agli elettroni mobili.

## Meccanismi di elettrizzazione

- **Strofinio:** trasferimento di elettroni fra materiali; uno acquista elettroni, l'altro ne perde.
- **Contatto:** un corpo carico a contatto con un altro può trasferire parte della carica.
- **Induzione:** un corpo carico vicino a un conduttore provoca separazione delle cariche, senza contatto.

Per caricare un conduttore per induzione: avvicinare il corpo carico, collegare il conduttore a terra, scollegare la terra e infine allontanare il corpo inducente. Rimane una carica netta di segno opposto a quella inducente.

La sola separazione per induzione, senza scambio con terra o altri corpi, non cambia la carica totale del conduttore.

## Legge di Coulomb

Nel vuoto, per due cariche puntiformi distanti $r$:

$$
F=k_e\frac{|q_1q_2|}{r^2},\qquad
k_e=\frac1{4\pi\varepsilon_0}\simeq8.99\cdot10^9\,\mathrm{N\,m^2/C^2}
$$

$$
\varepsilon_0\simeq8.85\cdot10^{-12}\,\mathrm{C^2/(N\,m^2)}
$$

Definendo $\hat{\mathbf r}_{12}$ da $q_1$ verso $q_2$, la forza su $q_2$ è:

$$
\mathbf F_{1\to2}=k_e\frac{q_1q_2}{r^2}\hat{\mathbf r}_{12}
$$

Il prodotto con segno determina il verso. Le due forze reciproche sono uguali e opposte. Raddoppiando la distanza il modulo diventa un quarto.

Con più cariche, le forze si sommano vettorialmente: calcolare prima direzioni e componenti, poi la risultante.

## Esercizi svolti

### 1. Orbita circolare di una particella carica

**Traccia.** Una carica fissa $Q$ è all'origine. Una particella di massa $m=0.8$ g e carica $q=4.0\,\mu$C si trova a $r=20.0$ cm e ha velocità tangenziale iniziale $v=50.0$ m/s. Quale $Q$ consente un moto circolare?

**Soluzione.** La forza deve essere attrattiva e fornire l'accelerazione centripeta:

$$
k_e\frac{|Qq|}{r^2}=\frac{mv^2}{r}
$$

$$
|Q|=\frac{mv^2r}{k_e|q|}
=\frac{(8.0\cdot10^{-4})(50.0)^2(0.200)}{(8.99\cdot10^9)(4.0\cdot10^{-6})}
\simeq1.11\cdot10^{-5}\,\mathrm C
$$

Poiché $q>0$, occorre:

$$
Q\simeq-11.1\,\mu\mathrm C
$$

### 2. Due palline cariche sospese

**Traccia.** Due palline di uguale massa $m$ e carica $q$ sono appese allo stesso punto con fili lunghi $L$. Assumendo un piccolo angolo con la verticale, ricavare la distanza di equilibrio $x$. Trovare $q$ se $L=120$ cm, $m=10$ g e $x=5.0$ cm.

**Soluzione.** Su ciascuna pallina agiscono peso, tensione $\tau$ e repulsione elettrica:

$$
\tau\cos\theta=mg,\qquad
\tau\sin\theta=k_e\frac{q^2}{x^2}
$$

Dividendo le due equazioni:

$$
mg\tan\theta=k_e\frac{q^2}{x^2}
$$

Per piccoli angoli $\tan\theta\simeq\sin\theta=x/(2L)$, quindi:

$$
x^3=\frac{2Lk_eq^2}{mg},\qquad
\boxed{x=\left(\frac{2Lk_eq^2}{mg}\right)^{1/3}}
$$

Ricavando la carica:

$$
|q|=\sqrt{\frac{mgx^3}{2Lk_e}}
\simeq2.38\cdot10^{-8}\,\mathrm C=23.8\,\mathrm{nC}
$$

La distanza determina il modulo: entrambe le cariche possono essere positive oppure entrambe negative.

## Equilibrio di un'asta carica: metodo

Per un'asta isolante incernierata al centro, con cariche alle estremità e un contrappeso, occorre imporre:

$$
\sum\tau_{\mathrm{perno}}=0
$$

Calcolare le forze di Coulomb su ciascuna estremità, includendo tutte le cariche esterne; prendere le componenti perpendicolari all'asta e moltiplicarle per i rispettivi bracci. La reazione del perno ha momento nullo rispetto al perno stesso.

Questo è il procedimento per l'esercizio dell'asticella con cariche $+q$ e $+2q$: la posizione del peso va scelta per contrastare il momento elettrico risultante.

## Domande di ripasso

1. **Un corpo neutro contiene cariche?** Sì, ma la loro somma algebrica è nulla.
2. **Cosa si conserva nell'elettrizzazione?** La carica totale del sistema isolato.
3. **Come dipende Coulomb dalla distanza?** Come $1/r^2$.
4. **Qual è il segno della carica elettronica?** Negativo; $e$ indica il suo modulo positivo.

Fonte: `INIG17_2417a_50.pdf`.
