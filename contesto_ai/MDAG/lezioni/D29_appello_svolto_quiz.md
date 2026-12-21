---
corso: MDAG
modulo: MD
lezione: D29
titolo: Un appello svolto, il quiz
docenti: Andrea Mori, Ignazio Longhi e Lea Terracini
sopratitolo: Parte 1 (modA) · Matematica Discreta · Canali A, B e C · Lezione D29
descrizione: >-
  Appunti della lezione D29 di Matematica Discreta (MDAG, parte 1, canali A, B e C): le dieci domande del quiz
  dell'appello dell'08/06/2026 svolte una per una, con il metodo veloce per ognuna e le domande vere delle altre
  tre versioni per allenarsi.
lede: >-
  Il quiz decide se i problemi vengono corretti: servono almeno 6 risposte giuste su 10. Le dieci domande coprono
  tutto il corso e tornano quasi uguali da un appello all'altro. Qui c'è quello dell'8 giugno 2026, con il conto
  più corto per ogni domanda.
materiale: libro
scheda:
  Libro: A. Mori, Lezioni di Matematica Discreta, capitoli 1–7 (ripasso)
  Docenti: Andrea Mori (canale B), Ignazio Longhi e Lea Terracini (canali A e C) · A.A. 2026/27
  Tempo di studio: 1 ora e mezza
fonte: >-
  Appello di Matematica Discreta dell'08/06/2026: quiz nelle versioni 1, 2, 3 e 4, con le risposte ufficiali;
  A. Mori, Lezioni di Matematica Discreta (testo del canale B), capitoli 1–7; regole d'esame di MDAG
appunti_html: appunti/MDAG/D29_appello_svolto_quiz.html
genera_html: true
---

## In breve

- Il quiz ha **10 domande con 5 risposte**, una sola giusta. Con meno di 6 punti i problemi non vengono corretti: è la parte da non sbagliare.
- Le domande seguono l'ordine del corso: insiemi e funzioni all'inizio, conteggi e permutazioni in mezzo, aritmetica modulare e gruppi alla fine.
- Quasi ogni domanda ha **un conto corto** che la chiude: un esempio che smentisce, un massimo comun divisore, la somma di due esponenti.
- Le risposte sbagliate non sono a caso: ognuna corrisponde a un errore tipico. Riconoscerle fa guadagnare tempo.

> [!CANALI]
> Matematica Discreta ha **lo stesso programma e la stessa prova d'esame** nei canali A, B e C: questi appunti valgono per tutti e tre. Nel canale B è la lezione prevista per lunedì 21/12/2026, dalle 11 alle 13, con Andrea Mori: l'ultima prima delle vacanze.
>
> **Che cosa non so.** Gli argomenti di questa lezione non li ho, e l'ho scritta prima che si svolgesse. Il libro è finito con la [D27](D27_generatori_sottogruppi_ciclici.html): per le ultime ore ho scelto io di svolgere un appello intero. Nella [D28](D28_appello_svolto_problemi.html) ci sono i due problemi, qui il quiz dello stesso giorno.
>
> **Che cosa serve.** Niente di nuovo: ogni domanda rimanda alla lezione dove l'argomento è spiegato.

## Com'è fatto il quiz

Il quiz è un foglio con dieci domande e una tabella in cima, dove si scrive il numero della risposta scelta per ogni domanda.

Ogni risposta giusta vale un punto. Le versioni sono quattro e cambiano i numeri, non il tipo di domanda: la domanda 9, per esempio, chiede in tutte e quattro quante sono le classi invertibili, con un modulo diverso.

Lo scritto dura due ore in tutto. Un piano che funziona: mezz'ora per il quiz, tre minuti a domanda, e il resto per i due problemi. Se una domanda non si sblocca si passa oltre e si torna alla fine.

In questo appello gli argomenti sono distribuiti così:

| Domande | Argomento | Lezione |
|---|---|---|
| 1, 2, 3 | insiemi, prodotto cartesiano, composizione di funzioni | [D01](D01_insiemi_induzione.html), [D03](D03_prodotto_cartesiano_relazioni.html), [D05](D05_composizione_funzioni_inverse.html) |
| 4 | contare le parole | [D07](D07_parole_anagrammi_disposizioni.html) |
| 5, 6 | permutazioni: tipo e periodo | [D12](D12_tipo_periodo_permutazioni.html) |
| 7 | resto di una somma | [D17](D17_congruenze_classi_resto.html) |
| 8, 9, 10 | generatori, classi invertibili, congruenze | [D27](D27_generatori_sottogruppi_ciclici.html), [D18](D18_invertibili_divisori_zero_eulero.html), [D25](D25_congruenze_lineari_criteri_divisibilita.html) |

::: prova Hai risposto con sicurezza a 5 domande e sulle altre 5 hai tirato a caso. Puoi contare sui problemi?
No. Con 5 punti sicuri serve almeno una delle risposte tirate a caso, e non è garantita. Conviene tornare su una delle cinque e fare il conto.
:::

> [!RICORDA]
> - Dieci domande, un punto l'una, soglia a 6.
> - Tre minuti a domanda, poi i problemi.
> - Le quattro versioni hanno le stesse domande con numeri diversi.

## Domande 1, 2 e 3: insiemi e funzioni

Le prime tre domande si risolvono leggendo bene i simboli: non c'è nessun conto lungo.

**Domanda 1.** «Ricordando che $n\mathbb{Z} = \{nk \mid k \in \mathbb{Z}\}$, dire quale delle seguenti affermazioni è vera.» Le cinque affermazioni:

| Affermazione | A parole | Vera? |
|---|---|---|
| $7 \in 3\mathbb{Z} \cup 5\mathbb{Z}$ | 7 è un multiplo di 3 oppure di 5 | no |
| $\{12, 20\} \subset 3\mathbb{Z} \cap 4\mathbb{Z}$ | 12 e 20 sono multipli sia di 3 sia di 4 | no: 20 non è un multiplo di 3 |
| $4\mathbb{Z} \cap 5\mathbb{Z} = \emptyset$ | nessun numero è multiplo sia di 4 sia di 5 | no: 20 lo è, e anche 0 |
| $8 \in 2\mathbb{Z} \cap 5\mathbb{Z}$ | 8 è un multiplo sia di 2 sia di 5 | no |
| $\{10, 21\} \subset 2\mathbb{Z} \cup 7\mathbb{Z}$ | 10 e 21 sono multipli di 2 oppure di 7 | **sì** |

$n\mathbb{Z}$ sono i multipli di $n$. L'unione si legge «oppure», l'intersezione «e». Nell'ultima riga 10 è un multiplo di 2 e 21 è un multiplo di 7: ognuno dei due sta nell'unione, e basta.

```grafico
titolo: I numeri da 0 a 21. In blu i multipli di 2, in ambra i multipli di 7; 0 e 14 sono multipli di tutti e due. I numeri 10 e 21, scritti in alto, stanno nell'unione: uno perché è blu, l'altro perché è ambra
x: -1 22
y: -2 2.4
assi: no
griglia: no
proporzioni: libere
segmento: 0 0 21 0 | grigio
punto: 2 0 | blu
punto: 4 0 | blu
punto: 6 0 | blu
punto: 8 0 | blu
punto: 10 0 | blu
punto: 12 0 | blu
punto: 16 0 | blu
punto: 18 0 | blu
punto: 20 0 | blu
punto: 7 0 | ambra
punto: 21 0 | ambra
punto: 0 0 | verde
punto: 14 0 | verde
testo: 0 -1.1 | verde | "0"
testo: 7 -1.1 | ambra | "7"
testo: 10 1.3 | blu | "10"
testo: 14 -1.1 | verde | "14"
testo: 21 1.3 | ambra | "21"
```

**Domanda 2.** «Siano $X = \{\beta, \delta, \rho, \omega\}$ e $Y = \{2, 3, 6, 8, 9\}$. Allora…» Il prodotto $X \times Y$ è fatto dalle coppie con **prima** un elemento di $X$ e **poi** uno di $Y$. Le cinque risposte:

- $(6, \rho) \in X \times Y$: falsa, l'ordine è rovesciato;
- $\emptyset \in X \times Y$: falsa, gli elementi sono coppie;
- $(\delta, 2) \notin X \times Y$: falsa, quella coppia c'è;
- $\beta \in X \times Y$: falsa, $\beta$ da sola non è una coppia;
- $(\omega, 4) \notin X \times Y$: **vera**, perché 4 non è in $Y$.

**Domanda 3.** «Siano $f(x) = 3x$, $g(x) = -x - 1$ e $h(x) = x + 2$. Allora…», con cinque composizioni. La composizione si legge **da destra**: in $g \circ f \circ h$ si applica prima $h$, poi $f$, poi $g$.

1. $h$: da $x$ a $x + 2$
2. $f$: da $x + 2$ a $3x + 6$
3. $g$: da $3x + 6$ a $-(3x + 6) - 1 = -3x - 7$

La risposta giusta è $(g \circ f \circ h)(x) = -3x - 7$. Tutte e cinque le risposte hanno lo stesso coefficiente, $-3$: cambia solo il termine noto. Un modo veloce di scartarle è calcolare ogni composizione **in 0**, dove resta solo quel termine: $h(0) = 2$, $f(2) = 6$, $g(6) = -7$.

> [!TRAPPOLA] L'ordine della composizione
> $g \circ f \circ h$ non vuol dire «prima $g$». La funzione scritta più a destra è quella che tocca $x$ per prima. Chi legge da sinistra ottiene $h(f(g(x))) = -3x - 1$, che nel foglio è la risposta data per un'altra composizione.

::: prova Con le stesse tre funzioni, quanto vale $(f \circ g \circ h)(x)$? Nel foglio c'è scritto $-3x - 3$: è giusto?
Prima $h$: $x + 2$. Poi $g$: $-(x + 2) - 1 = -x - 3$. Poi $f$: $-3x - 9$. Quella del foglio è sbagliata. Il controllo in 0: $h(0) = 2$, $g(2) = -3$, $f(-3) = -9$.
:::

> [!RICORDA]
> - $n\mathbb{Z}$: i multipli di $n$. Unione «oppure», intersezione «e».
> - Prodotto cartesiano: coppie, prima l'elemento del primo insieme.
> - Composizione: si parte dalla funzione più a destra. Per scartare le risposte, calcola in 0.

## Domanda 4: contare le parole

La quarta domanda è un conteggio diretto: «Quante parole di lunghezza 6 si possono formare con un alfabeto di 15 simboli?».

Una parola è una fila di simboli in cui le ripetizioni sono permesse. Si sceglie un simbolo per ogni posto: 15 scelte per il primo, 15 per il secondo, e così per tutti e sei. Le scelte si moltiplicano.

$$15 \cdot 15 \cdot 15 \cdot 15 \cdot 15 \cdot 15 = 15^6$$

La risposta è $15^6$. È la regola della [D07](D07_parole_anagrammi_disposizioni.html): **numero dei simboli elevato alla lunghezza**.

Le altre quattro risposte, e l'errore che c'è dietro:

| Risposta | Che cosa conta davvero |
|---|---|
| $6^{15}$ | le parole di lunghezza 15 con 6 simboli: base ed esponente scambiati |
| $6 \cdot 15$ | niente di utile: le scelte dei posti si moltiplicano tra loro, non si sommano |
| $15!/6!$ | assomiglia alle file senza ripetizioni, che però sono $15!/9!$ |
| $6! \cdot 15!$ | niente: due fattoriali messi insieme |

> [!TRAPPOLA] Base ed esponente
> È lo scambio più frequente. Un controllo con numeri piccoli: le parole di 2 lettere con 3 simboli sono 9, cioè $3^2$, non $2^3 = 8$.

::: prova Quante parole di lunghezza 4 si formano con un alfabeto di 16 simboli? È la domanda 4 della versione 2.
$16^4$: sedici scelte per ognuno dei quattro posti.
:::

> [!RICORDA]
> - Parole: simboli elevato alla lunghezza.
> - Nel dubbio, prova con una parola di 2 lettere su 3 simboli.

## Domande 5 e 6: permutazioni

Le due domande sulle permutazioni usano il tipo e il periodo della [D12](D12_tipo_periodo_permutazioni.html).

**Domanda 5.** «Sia $\tau$ una permutazione di tipo $(5, 3, 2, 2)$. Allora $\tau^3$ ha tipo…» Il tipo dice le lunghezze dei cicli disgiunti: uno da 5, uno da 3, due da 2. Elevare al cubo vuol dire elevare al cubo ogni ciclo, ognuno per conto suo.

La regola per un ciclo solo: un ciclo lungo $\ell$ elevato alla $k$ si spezza in tanti cicli quanti il massimo comun divisore tra $\ell$ e $k$, tutti lunghi uguali.

| Ciclo | Massimo comun divisore con 3 | Al cubo diventa |
|---|---|---|
| lungo 5 | 1 | un ciclo lungo 5 |
| lungo 3 | 3 | tre punti fermi: sparisce |
| lungo 2 | 1 | un ciclo lungo 2 |
| lungo 2 | 1 | un ciclo lungo 2 |

Il tipo di $\tau^3$ è $(5, 2, 2)$.

```grafico
titolo: Un ciclo lungo 3: ogni freccia è un passo. Fare tre passi riporta ogni punto dov'era: per questo al cubo il ciclo sparisce
x: -3 3
y: -2.2 2.8
assi: no
griglia: no
punto: 0 2 | blu
punto: -1.73 -1 | blu
punto: 1.73 -1 | blu
freccia: 0.3 1.75 1.5 -0.6 | blu
freccia: 1.3 -1.15 -1.3 -1.15 | blu
freccia: -1.5 -0.6 -0.3 1.75 | blu
testo: 0 2.5 | blu | "a"
testo: 2.2 -1.3 | blu | "b"
testo: -2.2 -1.3 | blu | "c"
```

**Domanda 6.** «Sia $\sigma$ una permutazione tale che $\sigma^{10} = \sigma^{-2}$. Allora il periodo di $\sigma$ NON può essere…»

Porto tutto da una parte moltiplicando i due lati per $\sigma^2$: gli esponenti si sommano, e viene $\sigma^{12}$ uguale all'identità. Quando una potenza è l'identità, il periodo **divide** l'esponente. I divisori di 12 sono 1, 2, 3, 4, 6 e 12.

Tra le cinque risposte, cioè 4, 6, 5, 3 e 2, l'unica che non divide 12 è 5.

> [!TRAPPOLA] «Divide», non «è uguale»
> Da $\sigma^{12}$ uguale all'identità non si ricava che il periodo è 12. Può essere un qualsiasi divisore: la domanda è costruita proprio su questo.

::: prova Una permutazione ha tipo $(4, 3, 3, 2)$. Che tipo ha il suo cubo? È la domanda 5 della versione 4.
Il ciclo lungo 4 resta lungo 4, perché 4 e 3 non hanno divisori comuni. I due cicli lunghi 3 spariscono. Il ciclo lungo 2 resta. Il tipo è $(4, 2)$.
:::

> [!RICORDA]
> - Potenza di una permutazione: ogni ciclo per conto suo, con il massimo comun divisore tra lunghezza ed esponente.
> - Un ciclo elevato alla sua lunghezza sparisce.
> - Una potenza uguale all'identità: il periodo divide l'esponente.

## Domanda 7: l'ultima cifra

La settima domanda sembra un conto impossibile: «L'ultima cifra del numero $2! + 3! + 22! + 2026!$ è…».

L'ultima cifra di un numero è il suo resto nella divisione per 10. E il resto di una somma si calcola sommando i resti, come nella [D17](D17_congruenze_classi_resto.html). Basta l'ultima cifra di ogni pezzo.

1. $2! = 2$
2. $3! = 6$
3. $22!$ è il prodotto dei numeri da 1 a 22: dentro ci sono 2 e 5, quindi è un multiplo di 10. Finisce con 0.
4. $2026!$ finisce con 0 per lo stesso motivo.

La somma finisce come $2 + 6 + 0 + 0 = 8$.

Il fatto che serve: **da $5!$ in poi ogni fattoriale finisce con 0**, perché $5! = 120$ e tutti i successivi sono suoi multipli. Contano solo i fattoriali di 1, 2, 3 e 4, che valgono 1, 2, 6 e 24.

::: prova Qual è l'ultima cifra di $2! + 4! + 29! + 2026!$? È la domanda 7 della versione 4.
$2! = 2$ e $4! = 24$, che finisce con 4. Gli altri due finiscono con 0. La somma finisce con $2 + 4 = 6$.
:::

> [!RICORDA]
> - Ultima cifra: resto nella divisione per 10.
> - Da $5!$ in poi i fattoriali finiscono con 0.
> - I primi quattro fattoriali: 1, 2, 6, 24.

## Domande 8, 9 e 10: classi resto

Le ultime tre domande si chiudono tutte con un massimo comun divisore.

**Domanda 8.** «Quale delle seguenti classi NON è un generatore del gruppo additivo $\mathbb{Z}_{102}$?», con le classi di 49, 85, 71, 55 e 91.

Una classe genera $\mathbb{Z}_N$ quando il suo rappresentante non ha divisori comuni con $N$: è la regola della [D27](D27_generatori_sottogruppi_ciclici.html). Prima cosa, i fattori primi del modulo: $102 = 2 \cdot 3 \cdot 17$. Poi cerco il numero che ha uno di quei fattori.

- Sono tutti dispari, e nessuno è un multiplo di 3 (le somme delle cifre sono 13, 13, 8, 10 e 10).
- Resta il 17: $85 = 5 \cdot 17$.

La classe che non genera è quella di 85.

**Domanda 9.** «Determinare il numero delle classi invertibili in $\mathbb{Z}_{88}$.» È la funzione di Eulero della [D18](D18_invertibili_divisori_zero_eulero.html). Spezzo il modulo in potenze di primi diversi e moltiplico:

1. $88 = 8 \cdot 11$
2. per 8, che è $2^3$: $8 - 4 = 4$ classi invertibili
3. per 11, che è primo: $11 - 1 = 10$
4. $4 \cdot 10 = 40$

**Domanda 10.** «Dire quale delle seguenti congruenze ha esattamente una soluzione modulo 66.» La regola è quella della [D25](D25_congruenze_lineari_criteri_divisibilita.html). Chiamo $d$ il massimo comun divisore tra coefficiente e modulo: la congruenza ha soluzioni solo se $d$ divide il numero a destra, e in quel caso ne ha $d$. «Esattamente una» vuol dire $d = 1$: cerco il coefficiente senza divisori comuni con 66, che è $2 \cdot 3 \cdot 11$.

| Congruenza | Massimo comun divisore con 66 | Soluzioni modulo 66 |
|---|---|---|
| $50X \equiv 32$ | 2, che divide 32 | 2 |
| $55X \equiv 40$ | 11, che non divide 40 | nessuna |
| $38X \equiv 15$ | 2, che non divide 15 | nessuna |
| $49X \equiv 12$ | 1 | **1** |
| $21X \equiv 39$ | 3, che divide 39 | 3 |

La risposta è $49X \equiv 12$. Per trovarla non serve risolvere niente: 49 è $7 \cdot 7$, e 7 non è tra i fattori di 66.

> [!TRAPPOLA] Tre gruppi diversi con lo stesso modulo
> I generatori del gruppo additivo $\mathbb{Z}_N$ e le classi invertibili di $\mathbb{Z}_N$ sono le stesse classi: quelle senza divisori comuni con $N$. Ma «generatore di $\mathbb{Z}_N^\times$» è un'altra domanda, su un altro gruppo. Leggi sempre se c'è scritto «additivo».

::: prova Quante sono le classi invertibili in $\mathbb{Z}_{78}$? È la domanda 9 della versione 2.
$78 = 2 \cdot 3 \cdot 13$. I tre fattori danno 1, 2 e 12. Il prodotto è 24.
:::

> [!RICORDA]
> - Generatore di $\mathbb{Z}_N$: nessun divisore comune con $N$. Fattorizza il modulo, poi cerca l'intruso.
> - Classi invertibili: funzione di Eulero, un fattore per ogni potenza di primo.
> - Congruenza con una sola soluzione: coefficiente senza divisori comuni con il modulo.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $n\mathbb{Z}$ | «enne zeta» | i multipli di $n$ | $3\mathbb{Z}$ contiene 0, 3, $-3$, 6 |
| $X \times Y$ | «X per Y» | le coppie con il primo elemento in $X$ e il secondo in $Y$ | $(\omega, 2)$ |
| $g \circ f$ | «g composto f» | prima $f$, poi $g$ | $(g \circ f)(x) = g(f(x))$ |
| $n!$ | «enne fattoriale» | il prodotto degli interi da 1 a $n$ | $4! = 24$ |
| $\sigma^{-2}$ | «sigma alla meno due» | l'inversa di $\sigma$ applicata due volte | $\sigma^2 \circ \sigma^{-2}$ è l'identità |
| $\mathbb{Z}_N$ | «zeta enne» | le classi resto modulo $N$, con la somma | $\mathbb{Z}_{102}$ |

## Verso l'esame

Le dieci domande di questo quiz sono un buon campione: negli appelli dal 2025 al 2026 i tipi di domanda sono quasi sempre gli stessi, con qualche scambio di posto.

1. **Sempre presenti**: una domanda sul tipo o sul periodo di una permutazione, una sui generatori di $\mathbb{Z}_N$ o sulle classi invertibili, una su una congruenza.
2. **Quasi sempre**: una composizione di funzioni, un conteggio con parole o scelte, un resto o un'ultima cifra.
3. **A rotazione**: parità di una permutazione ([D13](D13_scambi_parita.html)), cambi di base ([D14](D14_interi_divisibilita_divisione_euclidea.html)), omomorfismi tra classi resto ([D24](D24_omomorfismi_classi_resto_rsa.html)).

> [!METODO] Una domanda del quiz in tre minuti
> 1. Leggi la domanda e riconosci il tipo: quale conto corto la chiude?
> 2. Fai quel conto prima di guardare le risposte.
> 3. Se il risultato non c'è, hai sbagliato tu: rifai il conto, non scegliere la risposta più vicina.
> 4. Se la domanda chiede quale affermazione è vera, scarta con un esempio le false: ne basta uno per ognuna.

> [!ESAME] Quiz dell'08/06/2026, domanda 6, versione 2
> «Sia $\sigma$ una permutazione tale che $\sigma^{12} = \sigma^{-6}$. Allora il periodo di $\sigma$ NON può essere…», con le risposte 8, 3, 18, 6 e 9. Sommando gli esponenti, $\sigma^{18}$ è l'identità: il periodo divide 18. L'unico numero che non divide 18 è 8.

### Errori da evitare

- Leggere una composizione da sinistra.
- Scambiare base ed esponente nel numero delle parole.
- Elevare alla potenza il tipo intero invece dei cicli uno per uno.
- Concludere che il periodo è uguale all'esponente, quando lo divide soltanto.
- Calcolare un fattoriale grande invece di guardare l'ultima cifra.
- Contare le classi invertibili con $N - 1$: vale solo se $N$ è primo.
- Risolvere tutte e cinque le congruenze, quando basta un massimo comun divisore per ognuna.

## Quiz

Tutte le domande sono vere: vengono dalle versioni 2, 3 e 4 del quiz dell'08/06/2026, con le risposte del foglio. Le risposte giuste sono quelle ufficiali, ricontrollate con un programma.

```quiz
D: Quiz dell'08/06/2026, domanda 1, versione 2. Ricordando che $n\mathbb{Z} = \{nk \mid k \in \mathbb{Z}\}$, quale delle seguenti affermazioni è vera?
+ $\{8, 10\} \subset 4\mathbb{Z} \cup 5\mathbb{Z}$
- $7\mathbb{Z} \cap 11\mathbb{Z} = \emptyset$
- $15 \in 2\mathbb{Z} \cup 13\mathbb{Z}$
- $12 \in 4\mathbb{Z} \cap 9\mathbb{Z}$
- $\{6, 14\} \subset 3\mathbb{Z} \cup 5\mathbb{Z}$
= 8 è un multiplo di 4 e 10 è un multiplo di 5: tutti e due stanno nell'unione. La più insidiosa è quella con l'intersezione vuota: 7 e 11 non hanno divisori comuni, ma i loro multipli comuni esistono, per esempio 0 e 77. 15 è dispari e non è un multiplo di 13; 12 non è un multiplo di 9; 14 non è un multiplo né di 3 né di 5.

D: Quiz dell'08/06/2026, domanda 3, versione 2. Siano $f(x) = x + 3$, $g(x) = -x + 1$ e $h(x) = 2x$. Allora
+ $(h \circ f \circ g)(x) = -2x + 8$
- $(g \circ f \circ h)(x) = -2x + 2$
- $(f \circ h \circ g)(x) = -2x + 3$
- $(f \circ g \circ h)(x) = -2x - 4$
- $(g \circ h \circ f)(x) = -2x + 5$
= In $h \circ f \circ g$ si parte da $g$: $-x + 1$, poi $f$ dà $-x + 4$, poi $h$ raddoppia: $-2x + 8$. Per scartare le altre basta calcolare in 0. Per $g \circ f \circ h$: $h(0) = 0$, $f(0) = 3$, $g(3) = -2$, quindi il termine noto è $-2$ e non 2: è la più insidiosa, sbagliata solo per un segno. Per le altre tre i termini noti giusti sono 5, 4 e $-5$.

D: Quiz dell'08/06/2026, domanda 5, versione 4. Sia $\tau$ una permutazione di tipo $(4, 3, 3, 2)$. Allora $\tau^3$ ha tipo
+ $(4, 2)$
- $(3, 3)$
- è un 4-ciclo
- $(2, 2, 2)$
- $(4, 3, 3, 2)$
= Al cubo i due cicli lunghi 3 spariscono. Il ciclo lungo 4 resta lungo 4, perché 4 e 3 non hanno divisori comuni, e il ciclo lungo 2 resta. La più insidiosa è «è un 4-ciclo», che dimentica il ciclo lungo 2: sparirebbe solo con un esponente pari. $(3, 3)$ tiene proprio i cicli che spariscono.

D: Quiz dell'08/06/2026, domanda 6, versione 3. Sia $\sigma$ una permutazione tale che $\sigma^{14} = \sigma^{-6}$. Allora il periodo di $\sigma$ NON può essere
+ 6
- 10
- 5
- 2
- 4
= Moltiplicando i due lati per $\sigma^6$ viene $\sigma^{20}$ uguale all'identità: il periodo divide 20. I divisori di 20 sono 1, 2, 4, 5, 10 e 20, e 6 non c'è. La più insidiosa è 10: non divide né 14 né 6, ma divide 20, quindi è un periodo possibile.

D: Quiz dell'08/06/2026, domanda 7, versione 4. L'ultima cifra del numero $2! + 4! + 29! + 2026!$ è
+ 6
- 0
- 5
- 1
- 8
= $2! = 2$ e $4! = 24$; da $5!$ in poi i fattoriali finiscono con 0. L'ultima cifra è quella di $2 + 4$, cioè 6. La più insidiosa è 0: è l'ultima cifra dei due fattoriali grandi, ma i due piccoli contano. 8 è la risposta della versione 1, dove i fattoriali piccoli sono $2!$ e $3!$.

D: Quiz dell'08/06/2026, domanda 8, versione 3. Quale delle seguenti classi NON è un generatore del gruppo additivo $\mathbb{Z}_{135}$?
+ 69
- 77
- 52
- 128
- 49
= $135 = 27 \cdot 5$, quindi i fattori primi sono 3 e 5. Nessuno dei cinque numeri finisce con 0 o con 5. Resta il 3: la somma delle cifre di 69 è 15, un multiplo di 3, e infatti $69 = 3 \cdot 23$. La più insidiosa è 49, che non è primo ma è $7 \cdot 7$: conta solo avere un fattore in comune con il modulo.

D: Quiz dell'08/06/2026, domanda 9, versione 2. Determinare il numero delle classi invertibili in $\mathbb{Z}_{78}$
+ 24
- 20
- 36
- 26
- 18
= $78 = 2 \cdot 3 \cdot 13$, e la funzione di Eulero dà $1 \cdot 2 \cdot 12 = 24$. La più insidiosa è 36, che viene da $3 \cdot 12$: usa 3 al posto di 2 per il fattore 3, cioè conta i numeri fino a 3 invece di quelli senza divisori comuni con 3. 26 è 78 diviso 3, un conto che con le classi invertibili non c'entra.

D: Quiz dell'08/06/2026, domanda 10, versione 4. Quale delle seguenti congruenze ha esattamente una soluzione modulo 112?
+ $65X \equiv 24 \pmod{112}$
- $82X \equiv 70 \pmod{112}$
- $36X \equiv 92 \pmod{112}$
- $40X \equiv 44 \pmod{112}$
- $21X \equiv 49 \pmod{112}$
= $112 = 16 \cdot 7$. Il coefficiente 65 è $5 \cdot 13$ e non ha divisori comuni con 112: una soluzione sola. La più insidiosa è quella con 21 e 49: ha soluzioni, perché il massimo comun divisore 7 divide 49, ma sono 7 e non una. Quella con 82 ne ha 2, quella con 36 ne ha 4, quella con 40 nessuna, perché 8 non divide 44.
```

## Esercizi

::: esercizio base Versione 3, domanda 2
Siano $X = \{\alpha, \epsilon, \chi, \psi\}$ e $Y = \{3, 4, 5, 8, 9\}$. Per ognuna di queste affermazioni di' se è vera: $(\epsilon, 8) \notin X \times Y$; $(\beta, 4) \notin X \times Y$; $(5, \chi) \in X \times Y$; $(\psi, 7) \in X \times Y$; $\emptyset \in X \times Y$.
::: soluzione
È vera solo la seconda: $\beta$ non è un elemento di $X$, quindi la coppia non c'è. La prima è falsa, perché quella coppia c'è. La terza ha l'ordine rovesciato. Nella quarta 7 non è in $Y$. L'insieme vuoto non è una coppia.
:::

::: esercizio base Versione 4, domanda 3
Siano $f(x) = x - 4$, $g(x) = 2x$ e $h(x) = -x - 2$. Calcola $g \circ h \circ f$ e $f \circ g \circ h$.
::: soluzione
$g \circ h \circ f$: prima $f$, che dà $x - 4$; poi $h$, che dà $-(x - 4) - 2 = -x + 2$; poi $g$, che dà $-2x + 4$. È la risposta giusta del foglio.

$f \circ g \circ h$: prima $h$, che dà $-x - 2$; poi $g$, che dà $-2x - 4$; poi $f$, che dà $-2x - 8$. Nel foglio c'è scritto $-2x + 8$, sbagliata per il segno.
:::

::: esercizio medio Versioni 2 e 3, domanda 5
Una permutazione ha tipo $(5, 3, 2, 2)$: che tipo ha il suo quadrato? Un'altra ha tipo $(3, 3, 2, 2)$: che tipo ha il suo quadrato?
::: soluzione
Al quadrato i cicli lunghi 2 spariscono; quelli di lunghezza dispari restano della stessa lunghezza. Nel primo caso il tipo è $(5, 3)$, nel secondo $(3, 3)$.
:::

::: esercizio medio Versione 4, domanda 6
Una permutazione $\sigma$ verifica $\sigma^{11} = \sigma^{-7}$. Tra 3, 4, 6, 2 e 9, quale numero non può essere il suo periodo?
::: soluzione
$\sigma^{18}$ è l'identità, quindi il periodo divide 18. I divisori sono 1, 2, 3, 6, 9 e 18: il numero che non può essere il periodo è 4.
:::

::: esercizio medio Versioni 3 e 4, domanda 9
Quante sono le classi invertibili in $\mathbb{Z}_{75}$ e in $\mathbb{Z}_{90}$?
::: soluzione
$75 = 3 \cdot 25$: i fattori danno 2 e $25 - 5 = 20$, il prodotto è 40.

$90 = 2 \cdot 9 \cdot 5$: i fattori danno 1, $9 - 3 = 6$ e 4, il prodotto è 24.
:::

::: esercizio esame Versione 2, domanda 10
Per ognuna di queste congruenze modulo 96 di' quante soluzioni ha: $22X \equiv 34$; $28X \equiv 40$; $81X \equiv 33$; $80X \equiv 44$; $25X \equiv 7$.
::: soluzione
$96 = 32 \cdot 3$. I massimi comuni divisori dei coefficienti con 96 sono 2, 4, 3, 16 e 1.

- 2 divide 34: due soluzioni.
- 4 divide 40: quattro soluzioni.
- 3 divide 33: tre soluzioni.
- 16 non divide 44: nessuna soluzione.
- con 1 la soluzione è una sola: è la risposta giusta del foglio.
:::

## Domande di ripasso

::: domanda Quanti punti servono nel quiz perché i problemi vengano corretti?
Almeno 6 su 10.
:::

::: domanda In quale ordine si applicano le funzioni di una composizione?
Da destra: la funzione scritta più a destra è la prima che si applica.
:::

::: domanda Quante sono le parole di una data lunghezza su un alfabeto?
Il numero dei simboli elevato alla lunghezza.
:::

::: domanda Come si trova il tipo di una potenza di una permutazione?
Ciclo per ciclo: un ciclo lungo ℓ elevato alla k si spezza in tanti cicli quanti il massimo comun divisore tra ℓ e k, tutti della stessa lunghezza.
:::

::: domanda Che cosa si sa del periodo se una potenza è l'identità?
Che divide l'esponente.
:::

::: domanda Come si riconosce la classe che non genera il gruppo additivo delle classi resto?
Si fattorizza il modulo e si cerca il numero che ha in comune uno di quei fattori.
:::

::: domanda Quando una congruenza lineare ha esattamente una soluzione?
Quando il coefficiente non ha divisori comuni con il modulo.
:::

## Glossario

```glossario
Multipli di n | Gli interi che si ottengono moltiplicando n per un intero qualsiasi, zero e negativi compresi.
Prodotto cartesiano | L'insieme delle coppie ordinate con il primo elemento nel primo insieme e il secondo nel secondo.
Composizione | La funzione che si ottiene applicando una funzione dopo l'altra, partendo da quella scritta a destra.
Parola | Una fila di simboli di un alfabeto, con le ripetizioni permesse.
Tipo di una permutazione | L'elenco delle lunghezze dei suoi cicli disgiunti.
Periodo | Il primo esponente positivo che dà l'identità.
Generatore | Un elemento i cui multipli, o le cui potenze, sono tutto il gruppo.
Classe invertibile | Una classe resto che ha un'inversa rispetto al prodotto.
Funzione di Eulero | Per ogni N, il numero delle classi invertibili modulo N.
```

## Checklist

```checklist
- So come è fatto il quiz e quanti punti servono.
- So leggere unione e intersezione di insiemi di multipli.
- So decidere se una coppia sta in un prodotto cartesiano.
- So calcolare una composizione di tre funzioni e scartare le risposte calcolando in 0.
- So contare le parole di una data lunghezza.
- So trovare il tipo di una potenza di una permutazione.
- So ricavare i periodi possibili da un'uguaglianza tra potenze.
- So trovare l'ultima cifra di una somma di fattoriali.
- So trovare la classe che non genera, contare le classi invertibili e riconoscere la congruenza con una sola soluzione.
```

## Fonti

- Appello di Matematica Discreta dell'08/06/2026: quiz, versioni 1, 2, 3 e 4, con le risposte ufficiali. Dal Moodle 2025/26 del corso, aperto agli ospiti.
- A. Mori, *Lezioni di Matematica Discreta* (testo del canale B): capitoli 1–3 (insiemi, funzioni, conteggi), 5 (permutazioni), 6 e 7 (gruppi, aritmetica modulare).
- Regole d'esame di MDAG, parte di Matematica Discreta: struttura dello scritto e punteggi.
- La regola sul tipo delle potenze con il massimo comun divisore non è nel libro in questa forma: è quella della [D12](D12_tipo_periodo_permutazioni.html). Tutte le risposte delle quattro versioni le ho ricontrollate con un programma.
- L'argomento della lezione l'ho scelto io: gli argomenti svolti in aula non li ho, e la lezione è scritta prima che si svolga.
