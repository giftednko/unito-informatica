---
corso: MDAG
modulo: MD
lezione: S12
tipo: riassunto
titolo: "Settimana 12 (MD): generatori dei gruppi ciclici e i problemi d'esame"
data: 2026-12-18
docenti: Andrea Mori, Ignazio Longhi e Lea Terracini
sopratitolo: Riassunto settimanale · Matematica Discreta · Canali A, B e C · 14/12 – 18/12/2026
descrizione: >-
  Riassunto della settimana 12 di Matematica Discreta: generatori, periodi e sottogruppi dei gruppi ciclici, e i due
  problemi dell'appello dell'08/06/2026 svolti (Euclide, Bézout, equazioni con soluzioni intere, congruenze,
  un omomorfismo con nucleo e immagine), con otto domande dei quiz e dei problemi d'esame.
lede: >-
  Due lezioni: la prima chiude il libro, con tutto quello che si sa di un gruppo ciclico a partire da un massimo
  comun divisore; la seconda mette in fila i conti dei due problemi di un appello vero. In tutte e due il conto
  che decide è lo stesso: un massimo comun divisore o un periodo.
materiale: libro
scheda:
  Lezioni: "[D27](D27_generatori_sottogruppi_ciclici.html) lun 14/12 · [D28](D28_appello_svolto_problemi.html) ven 18/12"
  Libro: A. Mori, Lezioni di Matematica Discreta, cap. 6, pp. 124–127, e cap. 7, pp. 134–135
  Tempo di ripasso: 40 minuti
fonte: >-
  Gli appunti delle lezioni D27 e D28 di Matematica Discreta; appello del 10/09/2026 (quiz e problema 2), appello
  dell'08/06/2026 (problemi 1 e 2)
appunti_html: appunti/MDAG/riassunto_settimana_12_MD.html
genera_html: true
---

## In breve

- Una classe genera il gruppo additivo $\mathbb{Z}_N$ **esattamente quando** il suo rappresentante non ha divisori comuni con $N$. I generatori sono quanti dice la funzione di Eulero.
- Il **periodo** di una classe è il modulo diviso per il massimo comun divisore tra modulo e rappresentante. In un gruppo ciclico qualsiasi vale la stessa regola, con gli esponenti.
- Un gruppo ciclico con $n$ elementi ha **un sottogruppo per ogni divisore** di $n$, e uno solo.
- I problemi d'esame valgono 11 punti l'uno e sono **in catena**: il massimo comun divisore del primo punto serve nei successivi.
- Una funzione che manda una classe in una **potenza** è ben definita quando il periodo della base divide il modulo di partenza. Il nucleo sono i multipli del periodo, l'immagine sono le potenze della base.

> [!NOTA] Le lezioni della settimana
> Nel canale B: lunedì 14/12 la D27 e venerdì 18/12 la D28, dal calendario ufficiale. Gli argomenti li ho scelti io: il diario dell'anno scorso finisce alla lezione 24, e con la D27 il libro è finito. La D28 è un appello svolto, quello dell'08/06/2026. Quello che è stato fatto davvero in aula non lo so.

## D27 · Generatori e sottogruppi dei gruppi ciclici (lun 14/12)

Di un gruppo ciclico si sa tutto con un massimo comun divisore.

**Generatori di $\mathbb{Z}_N$.** La classe di $k$ genera il gruppo additivo $\mathbb{Z}_N$ quando $k$ e $N$ non hanno divisori comuni. In $\mathbb{Z}_{12}$ generano le classi di 1, 5, 7 e 11: sono $\varphi(12) = 4$. Per trovare tra cinque numeri quello che **non** genera si fattorizza il modulo e si cerca il numero che ha uno di quei fattori.

**Periodo di una classe.** In $\mathbb{Z}_N$ la classe di $k$ ha periodo $N$ diviso per $\mathrm{MCD}(k, N)$. In $\mathbb{Z}_{40}$ la classe di 15 ha periodo $40 : 5 = 8$.

**Un gruppo ciclico qualsiasi.** Se $g$ genera un gruppo con $n$ elementi, la potenza $g^k$ ha periodo $n$ diviso per $\mathrm{MCD}(k, n)$. Gli altri generatori sono le potenze con esponente senza divisori comuni con $n$. In $\mathbb{Z}_{13}^\times$, che ha 12 elementi ed è generato dalla classe di 2, i generatori sono $2^1$, $2^5$, $2^7$ e $2^{11}$: le classi di 2, 6, 11 e 7.

**Sottogruppi.** Un gruppo ciclico con $n$ elementi ha esattamente un sottogruppo per ogni divisore $d$ di $n$, ed è ciclico: lo genera $g^{n/d}$. In $\mathbb{Z}_{12}$ i sottogruppi sono sei, con 1, 2, 3, 4, 6 e 12 elementi.

**Omomorfismi.** Un omomorfismo che parte da un gruppo ciclico è deciso dall'immagine del generatore. Non tutte le immagini vanno bene: il periodo dell'immagine deve dividere l'ordine del gruppo di partenza.

::: prova Nel gruppo $\mathbb{Z}_{19}^\times$, che ha 18 elementi, che periodo può avere un elemento? Quanti generatori ha il gruppo, sapendo che è ciclico?
Il periodo divide 18: può essere 1, 2, 3, 6, 9 o 18. I generatori sono $\varphi(18) = \varphi(2) \cdot \varphi(9) = 1 \cdot 6 = 6$.
:::

> [!RICORDA]
> - Generatore di $\mathbb{Z}_N$: nessun divisore comune con $N$. Sono $\varphi(N)$.
> - Periodo: ordine del gruppo diviso per il massimo comun divisore con l'esponente.
> - Un sottogruppo per ogni divisore dell'ordine.
> - In $\mathbb{Z}_p^\times$ gli esponenti si confrontano con $p - 1$, non con $p$.

## D28 · Un appello svolto: i due problemi (ven 18/12)

I due problemi dell'8 giugno 2026 mettono in fila quasi tutta l'aritmetica del corso.

**Problema 1, in catena.** I numeri sono 1392 e 120.

1. **Euclide.** $1392 = 11 \cdot 120 + 72$, poi $120 = 72 + 48$, $72 = 48 + 24$, $48 = 2 \cdot 24$. Il massimo comun divisore è 24.
2. **Bézout**, risalendo senza fare i prodotti: $24 = 2 \cdot 1392 - 23 \cdot 120$.
3. **Equazioni.** $1392x + 120y = 10$ non ha soluzioni intere, perché 24 non divide 10. Con 72 al posto di 10 sì: l'identità moltiplicata per 3 dà $x = 6$, $y = -69$.
4. **Congruenza** $1392x \equiv 24^{46} \pmod{120}$. Si divide tutto per 24, modulo compreso: $58x \equiv 24^{45} \pmod 5$. Modulo 5, 58 vale 3 e 24 vale $-1$: resta $3x \equiv -1$, cioè $x \equiv 3 \pmod 5$. Modulo 120 le soluzioni sono 24.

Nella soluzione ufficiale l'ultimo passaggio ha una svista e dà $x \equiv 2$: con $x = 2$ i due lati della congruenza non coincidono, con $x = 3$ sì.

**Problema 2, un omomorfismo.** La funzione manda la classe di $a$ modulo 30 nella classe di $2^a$ modulo 7. Tutto dipende dal **periodo** della classe di 2 modulo 7, che è 3: le potenze sono 2, 4, 1.

- **Ben definita**: il periodo, 3, divide il modulo di partenza, 30.
- **Omomorfismo**: è la regola delle potenze, la somma degli esponenti diventa il prodotto.
- **Nucleo**: le classi multiple di 3, che sono 10.
- **Immagine**: le classi di 1, 2 e 4, che sono 3. Controllo: $10 \cdot 3 = 30$.
- **Controimmagine** di un insieme: per ogni elemento ci si chiede prima se è nell'immagine. La classe di 3 non lo è, e non porta niente.

Il disegno mostra la versione B dello stesso problema: da $\mathbb{Z}_{24}$ a $\mathbb{Z}_5^\times$, dove la classe di 2 ha periodo 4.

```grafico
titolo: La versione B: le 24 classi di partenza divise in quattro file da sei, secondo il resto nella divisione per 4. Ogni fila finisce in una sola classe modulo 5. La fila in verde è il nucleo
x: 0 12
y: 0 8.6
assi: no
griglia: no
proporzioni: libere
poligono: 0.2 6.7 7.2 6.7 7.2 8.2 0.2 8.2 | verde | tenue
poligono: 0.2 4.6 7.2 4.6 7.2 6.1 0.2 6.1 | blu
poligono: 0.2 2.5 7.2 2.5 7.2 4 0.2 4 | blu
poligono: 0.2 0.4 7.2 0.4 7.2 1.9 0.2 1.9 | blu
testo: 3.7 7.45 | verde | "0, 4, 8, …, 20"
testo: 3.7 5.35 | blu | "1, 5, 9, …, 21"
testo: 3.7 3.25 | blu | "2, 6, 10, …, 22"
testo: 3.7 1.15 | blu | "3, 7, 11, …, 23"
freccia: 7.4 7.45 9.6 7.45 | verde
freccia: 7.4 5.35 9.6 5.35 | blu
freccia: 7.4 3.25 9.6 3.25 | blu
freccia: 7.4 1.15 9.6 1.15 | blu
poligono: 9.8 6.85 11.6 6.85 11.6 8.05 9.8 8.05 | verde | tenue
poligono: 9.8 4.75 11.6 4.75 11.6 5.95 9.8 5.95 | ambra
poligono: 9.8 2.65 11.6 2.65 11.6 3.85 9.8 3.85 | ambra
poligono: 9.8 0.55 11.6 0.55 11.6 1.75 9.8 1.75 | ambra
testo: 10.7 7.45 | verde | "1"
testo: 10.7 5.35 | ambra | "2"
testo: 10.7 3.25 | ambra | "4"
testo: 10.7 1.15 | ambra | "3"
```

::: prova Nella versione B, quanti elementi hanno il nucleo e l'immagine? Qual è la controimmagine dell'insieme fatto dalle classi di 2 e di 3 modulo 5?
Il nucleo ha 6 elementi, l'immagine 4: $6 \cdot 4 = 24$. La controimmagine sono le due file che finiscono in 2 e in 3: le classi dispari modulo 24, che sono 12.
:::

> [!RICORDA]
> - Risalita di Bézout: si sostituiscono i resti, non si fanno i prodotti.
> - Congruenza: si divide tutto per il massimo comun divisore, anche il modulo; le potenze si riducono prima.
> - Funzione «classe in potenza»: prima il periodo della base, poi tutto il resto.
> - Ordine del nucleo per ordine dell'immagine: ordine del gruppo di partenza.

## Verso l'esame

- **Quiz**: «quale classe non è un generatore» e «l'inverso moltiplicativo di…» sono due domande del quiz del 10/09/2026. La prima si chiude fattorizzando il modulo, la seconda con Euclide o provando le cinque risposte.
- **Problemi**: aritmetica in catena e omomorfismo tra classi resto sono i due problemi dell'08/06/2026. Nell'appello del 10/09/2026 il problema 2 chiede un inverso, una congruenza e un sottogruppo generato da una classe.
- Nei problemi servono i passaggi e una frase che li giustifica. Il controllo con un numero trova gli errori dell'ultima riga.
- Alla prova di Matematica Discreta sono ammessi libro e appunti.

## Domande di ripasso

::: domanda Quali classi generano il gruppo additivo $\mathbb{Z}_N$, e quante sono?
Quelle il cui rappresentante non ha divisori comuni con $N$. Sono $\varphi(N)$.
:::

::: domanda Come si calcola il periodo di una potenza $g^k$ in un gruppo ciclico con $n$ elementi?
$n$ diviso per il massimo comun divisore tra $k$ e $n$.
:::

::: domanda Quanti sottogruppi ha un gruppo ciclico con $n$ elementi?
Uno per ogni divisore di $n$.
:::

::: domanda Quando un'equazione $ax + by = c$ ha soluzioni intere?
Quando il massimo comun divisore di $a$ e $b$ divide $c$. Una soluzione si ottiene moltiplicando l'identità di Bézout.
:::

::: domanda Come si risolve una congruenza con una potenza grande a destra?
Si divide tutto per il massimo comun divisore, modulo compreso, poi si riduce la base della potenza modulo il nuovo modulo.
:::

::: domanda Come si trovano nucleo e immagine della funzione che manda la classe di $a$ in una potenza con esponente $a$?
Il nucleo sono le classi multiple del periodo della base, l'immagine sono le potenze della base.
:::

## Quiz d'esame

Le prime quattro domande sono vere: quiz dell'appello del 10/09/2026, in versioni diverse da quelle usate nelle lezioni. Le altre quattro sono costruite sui problemi indicati, che nell'appello chiedono una risposta scritta: i numeri sono quelli dei fogli. Le risposte sono ricontrollate con un programma.

```quiz
D: Quiz del 10/09/2026, domanda 8, versione 2. Quale dei seguenti NON è un generatore del gruppo additivo $\mathbb{Z}_{69}$?
+ 33
- 22
- 17
- 40
- 28
= $69 = 3 \cdot 23$. Tra i cinque numeri l'unico multiplo di 3 è 33, e nessuno è multiplo di 23. La più insidiosa è 22: è pari e non è primo, ma con 69 non ha fattori in comune.

D: Quiz del 10/09/2026, domanda 8, versione 4. Quale dei seguenti NON è un generatore del gruppo additivo $\mathbb{Z}_{69}$?
+ 46
- 22
- 52
- 17
- 28
= Qui il fattore in comune è l'altro: $46 = 2 \cdot 23$, e $69 = 3 \cdot 23$. Nessuno dei cinque numeri è un multiplo di 3. La più insidiosa è 52: è pari come 46, ma è $4 \cdot 13$ e con 69 non ha fattori in comune.

D: Quiz del 10/09/2026, domanda 9, versione 2. L'inverso moltiplicativo di 29 modulo 57 è
+ 2
- 13
- 20
- 26
- non esiste
= $29 \cdot 2 = 58$, che supera 57 di 1. La più insidiosa è «non esiste»: 57 non è primo, è $3 \cdot 19$, ma 29 non ha fattori in comune con 57 e quindi l'inverso c'è. Le altre tre risposte sono gli inversi delle altre versioni.

D: Quiz del 10/09/2026, domanda 9, versione 4. L'inverso moltiplicativo di 22 modulo 57 è
+ 13
- 2
- 20
- 26
- non esiste
= $22 \cdot 13 = 286 = 5 \cdot 57 + 1$. Si trova con Euclide oppure provando le risposte: $22 \cdot 2 = 44$, $22 \cdot 20 = 440$, che dà resto 41, e $22 \cdot 26 = 572$, che dà resto 2. La più insidiosa è 26, che dà resto 2: è il doppio di quella giusta.

D: Appello del 10/09/2026, problema 2, punto a), versione B. Qual è l'inverso di 47 nel gruppo $\mathbb{Z}_{125}^\times$?
+ 8
- 12
- 117
- 47
- non esiste
= $47 \cdot 8 = 376 = 3 \cdot 125 + 1$. Con Euclide: $125 = 2 \cdot 47 + 31$, $47 = 31 + 16$, $31 = 16 + 15$, $16 = 15 + 1$, e la risalita dà $1 = 8 \cdot 47 - 3 \cdot 125$. La più insidiosa è 12: è la risposta della versione A, dove il numero è 73. 117 è l'opposto di 8, e darebbe $-1$.

D: Appello del 10/09/2026, problema 2, punto c), versione B. Sia $H$ il sottogruppo generato dalla classe di 7 in $\mathbb{Z}_{19}^\times$. Quanti elementi ha $H$?
+ 3
- 18
- 6
- 9
- 2
= $7^2 = 49$ dà resto 11, e $7^3$ dà $11 \cdot 7 = 77$, cioè 1: il periodo è 3 e $H$ è fatto dalle classi di 1, 7 e 11. La più insidiosa è 18, l'ordine di tutto il gruppo: 7 non è un generatore. L'isomorfismo chiesto dal testo parte da $\mathbb{Z}_3$ e manda la classe di $k$ in $7^k$.

D: Appello dell'08/06/2026, problema 1, punto 2, versione C. Il massimo comun divisore di 936 e 168 è 24, e $24 = 2 \cdot 936 - 11 \cdot 168$. Quale coppia è una soluzione di $936x + 168y = 72$?
+ $x = 6$, $y = -33$
- $x = 2$, $y = -11$
- $x = 6$, $y = 33$
- $x = 3$, $y = -11$
- nessuna: l'equazione non ha soluzioni intere
= 72 è $3 \cdot 24$: si moltiplica l'identità per 3, tutti e due i coefficienti. La più insidiosa è $x = 2$, $y = -11$, che dà 24 e non 72. Con $y = 33$ il segno è sbagliato. Le soluzioni ci sono, perché 24 divide 72.

D: Appello dell'08/06/2026, problema 2, punto c), versione B. La funzione $\varphi \colon \mathbb{Z}_{24} \to \mathbb{Z}_5^\times$ manda $[a]_{24}$ in $[2^a]_5$, e $X = \{[1]_{24}, [4]_{24}, [7]_{24}\}$. Qual è $\varphi(X)$?
+ $\{[1]_5, [2]_5, [3]_5\}$
- $\{[2]_5, [3]_5\}$
- $\{[1]_5, [2]_5, [4]_5\}$
- $\{[2]_5\}$
- $\{[1]_5, [2]_5, [3]_5, [4]_5\}$
= Le potenze di 2 modulo 5 sono 2, 4, 3, 1, con periodo 4. Gli esponenti 1, 4 e 7 danno resto 1, 0 e 3 nella divisione per 4: i valori sono 2, 1 e 3. La più insidiosa è $\{[1]_5, [2]_5, [4]_5\}$: sono le prime potenze di 2 senza la riduzione degli esponenti. L'insieme con quattro classi è tutta l'immagine, non l'immagine di $X$.
```

## Fonti

- Gli appunti delle lezioni [D27](D27_generatori_sottogruppi_ciclici.html) e [D28](D28_appello_svolto_problemi.html), scritti sul libro di A. Mori, *Lezioni di Matematica Discreta*, cap. 6 (pp. 124–127) e cap. 7 (pp. 134–135).
- Appello di Matematica Discreta del 10/09/2026: quiz, domande 8 e 9 (versioni 2 e 4), con le risposte ufficiali; problema 2, punti a) e c), versione B (solo il testo). Appello dell'08/06/2026: problema 1, versione C, e problema 2, versione B (solo i testi); versione A con la soluzione ufficiale.
- Le date delle lezioni vengono dal calendario ufficiale del canale B. Gli argomenti delle due lezioni li ho scelti io.
