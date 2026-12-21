---
corso: MDAG
modulo: MD
lezione: D28
titolo: Un appello svolto, i due problemi
data: 2026-12-18
docenti: Andrea Mori, Ignazio Longhi e Lea Terracini
sopratitolo: Parte 1 (modA) · Matematica Discreta · Canali A, B e C · Lezione D28
descrizione: >-
  Appunti della lezione D28 di Matematica Discreta (MDAG, parte 1, canali A, B e C): i due problemi dell'appello
  dell'08/06/2026 svolti per intero, con massimo comun divisore, identità di Bézout, equazioni con soluzioni intere,
  una congruenza con una potenza, un omomorfismo tra classi resto con nucleo, immagine e controimmagine.
lede: >-
  I problemi dello scritto valgono 22 punti su 32 e mettono in fila sempre gli stessi conti. Qui c'è un appello vero,
  quello dell'8 giugno 2026, svolto riga per riga come va scritto sul foglio, con le altre tre versioni da fare da
  soli.
materiale: libro
scheda:
  Libro: A. Mori, Lezioni di Matematica Discreta, capitoli 4, 6 e 7 (ripasso)
  Docenti: Andrea Mori (canale B), Ignazio Longhi e Lea Terracini (canali A e C) · A.A. 2026/27
  Tempo di studio: 1 ora e mezza
fonte: >-
  Appello di Matematica Discreta dell'08/06/2026: problemi 1 e 2 nelle versioni A, B, C e D, con la soluzione
  ufficiale della versione A; A. Mori, Lezioni di Matematica Discreta (testo del canale B), capitoli 4, 6 e 7;
  regole d'esame di MDAG
appunti_html: appunti/MDAG/D28_appello_svolto_problemi.html
genera_html: true
---

## In breve

- Lo scritto ha un quiz da 10 punti e **due problemi da 11 punti**, ognuno diviso in tre domande. I problemi si correggono solo con almeno 6 punti nel quiz.
- Il primo problema dell'8 giugno 2026 è una catena: massimo comun divisore con l'algoritmo di Euclide, identità di Bézout, due equazioni da risolvere con numeri interi, una congruenza. Ogni punto usa il risultato di quello prima.
- Il secondo problema è su un omomorfismo che manda una classe resto in una potenza: va mostrato che la formula ha senso, poi si trovano nucleo, immagine e controimmagine.
- In tutti e due il conto che decide è **il periodo di una classe** oppure **il massimo comun divisore**: trovato quello, il resto è scrittura.
- Nella soluzione ufficiale del punto 3 del primo problema c'è una svista: la risposta giusta è un'altra, e si controlla in una riga.

> [!CANALI]
> Matematica Discreta ha **lo stesso programma e la stessa prova d'esame** nei canali A, B e C: questi appunti valgono per tutti e tre. Nel canale B è la lezione di venerdì 18/12/2026, dalle 9 alle 11, con Andrea Mori.
>
> **Che cosa non so.** Gli argomenti di questa lezione non li ho: il diario dell'anno scorso finisce alla lezione 24, e il libro è finito con la [D27](D27_generatori_sottogruppi_ciclici.html). Per le ultime ore ho scelto io di svolgere un appello intero: qui i due problemi, nella [D29](D29_appello_svolto_quiz.html) il quiz dello stesso giorno. Se in aula si è fatto altro, questa pagina resta un ripasso per lo scritto.
>
> **Che cosa serve.** Niente di nuovo. Ogni punto rimanda alla lezione dove il metodo è spiegato: [D15](D15_algoritmo_euclide_bezout.html), [D25](D25_congruenze_lineari_criteri_divisibilita.html), [D23](D23_omomorfismi_nucleo.html), [D24](D24_omomorfismi_classi_resto_rsa.html).

## Com'è fatto lo scritto

Lo scritto dura due ore e ha due parti, consegnate insieme.

| Parte | Che cos'è | Punti |
|---|---|---|
| Quiz | 10 domande, 5 risposte, una giusta | 1 per risposta giusta, 10 in tutto |
| Problema 1 | tre domande a risposta aperta | 11 |
| Problema 2 | tre domande a risposta aperta | 11 |

Si passa con 18 punti su 32. Con meno di 6 nel quiz i problemi non vengono nemmeno letti.

Sul foglio dei problemi c'è scritto «motivando adeguatamente le risposte»: il numero finale da solo non prende tutti i punti. Servono i passaggi e una frase che dice quale fatto stai usando. In compenso non serve calcolare potenze, fattoriali e coefficienti binomiali: si lasciano scritti.

Le domande di un problema sono quasi sempre **in catena**. Nel primo problema di questo appello il massimo comun divisore del punto 1 serve nel punto 2 e nel punto 3. Chi sbaglia il primo conto si porta dietro l'errore: conviene ricontrollarlo subito.

::: prova Hai 7 punti nel quiz. Quanti punti ti servono dai due problemi per passare?
Almeno 11, perché $7 + 11 = 18$. È un problema intero, oppure metà di ciascuno.
:::

> [!RICORDA]
> - Quiz 10 punti, due problemi da 11: si passa con 18, e servono almeno 6 nel quiz.
> - Nei problemi contano i passaggi e la frase che li giustifica.
> - Le domande sono in catena: ricontrolla il primo risultato prima di andare avanti.

## Problema 1, punto 1: massimo comun divisore e Bézout

Il testo del primo punto, che vale 3 punti: «Calcolare il massimo comun divisore di 1392 e 120 e esprimerlo con l'identità di Bézout».

**In pratica chiede** due cose: il numero più grande che divide tutti e due, e due interi che, moltiplicati per 1392 e per 120 e sommati, danno proprio quel numero. Il metodo è quello della [D15](D15_algoritmo_euclide_bezout.html): le divisioni in discesa, poi la risalita.

**La discesa.** Divido il più grande per il più piccolo, poi il divisore per il resto, finché il resto è zero.

| Divisione | Quoziente | Resto |
|---|---|---|
| 1392 diviso 120 | 11 | 72 |
| 120 diviso 72 | 1 | 48 |
| 72 diviso 48 | 1 | 24 |
| 48 diviso 24 | 2 | 0 |

L'ultimo resto diverso da zero è 24: è il massimo comun divisore.

**La risalita.** Parto dalla penultima riga, quella che ha 24 come resto, e sostituisco i resti uno alla volta tornando indietro. Ogni riga della tabella, letta al contrario, dice come scrivere un resto: per esempio $72 = 1392 - 11 \cdot 120$.

1. $24 = 72 - 48$
2. $= 72 - (120 - 72)$, perché 48 è 120 meno 72
3. $= 2 \cdot 72 - 120$
4. $= 2 \cdot (1392 - 11 \cdot 120) - 120$, perché 72 è 1392 meno 11 volte 120
5. $= 2 \cdot 1392 - 23 \cdot 120$

L'identità di Bézout è $24 = 2 \cdot 1392 - 23 \cdot 120$.

**Il controllo**, che sul foglio costa dieci secondi: $2 \cdot 1392 = 2784$ e $23 \cdot 120 = 2760$. La differenza è 24.

> [!TRAPPOLA] Nella risalita non si fanno i conti
> I resti 72 e 48 vanno lasciati come lettere finché non li hai sostituiti. Se scrivi $2 \cdot 72 = 144$ perdi il 72, e non puoi più rimpiazzarlo con la riga di sopra. Si raccoglie, non si calcola.

::: prova Nella versione D i numeri sono 1287 e 165. Trova il massimo comun divisore e l'identità di Bézout.
Discesa: $1287 = 7 \cdot 165 + 132$, poi $165 = 1 \cdot 132 + 33$, poi $132 = 4 \cdot 33$. Il massimo comun divisore è 33. Risalita: $33 = 165 - 132 = 165 - (1287 - 7 \cdot 165) = 8 \cdot 165 - 1287$. Controllo: $8 \cdot 165 = 1320$, e $1320 - 1287 = 33$.
:::

> [!RICORDA]
> - Discesa: divisioni una dopo l'altra, il massimo comun divisore è l'ultimo resto non nullo.
> - Risalita: dalla penultima riga all'indietro, sostituendo i resti senza fare i prodotti.
> - Alla fine controlla l'identità con i numeri.

## Problema 1, punto 2: due equazioni con soluzioni intere

Il secondo punto vale 4 punti e usa subito il risultato del primo: «Dire se le equazioni $1392x + 120y = 10$ e $1392x + 120y = 72$ ammettono soluzioni intere, e in caso affermativo determinarne una».

Il lato sinistro, con $x$ e $y$ interi, è sempre un multiplo di 24: 1392 e 120 lo sono tutti e due, quindi lo è ogni loro combinazione. Da qui la regola della [D15](D15_algoritmo_euclide_bezout.html): un'equazione di questo tipo ha soluzioni intere **esattamente quando** il massimo comun divisore dei due coefficienti divide il numero a destra.

**Prima equazione.** A destra c'è 10, che non è un multiplo di 24. Non ci sono soluzioni intere, e la risposta finisce qui: basta scrivere il motivo.

**Seconda equazione.** A destra c'è 72, che è $3 \cdot 24$. Le soluzioni ci sono, e una si costruisce dall'identità di Bézout moltiplicando tutto per 3:

1. $24 = 2 \cdot 1392 - 23 \cdot 120$
2. $72 = 6 \cdot 1392 - 69 \cdot 120$

Una soluzione è $x = 6$, $y = -69$. Il testo ne chiede una sola: non serve la formula per tutte.

> [!TRAPPOLA] Il segno di y
> Nell'identità c'è un meno davanti a 23. Nell'equazione il segno è un più, quindi il meno va dentro la $y$: la soluzione è $y = -69$, non 69.

::: prova Nella versione D le equazioni sono $1287x + 165y = 22$ e $1287x + 165y = 99$. Quale ha soluzioni intere? Trovane una.
Il massimo comun divisore è 33. Non divide 22: la prima non ha soluzioni. Divide 99, che è $3 \cdot 33$: dalla identità $33 = 8 \cdot 165 - 1287$, moltiplicando per 3, viene $99 = 24 \cdot 165 - 3 \cdot 1287$. Una soluzione è $x = -3$, $y = 24$.
:::

> [!RICORDA]
> - Soluzioni intere: solo se il massimo comun divisore divide il numero a destra.
> - Se lo divide $k$ volte, moltiplica l'identità di Bézout per $k$.
> - Se non lo divide, scrivi il motivo e passa oltre.

## Problema 1, punto 3: la congruenza con la potenza

Il terzo punto vale 4 punti e ha un numero che spaventa: «Risolvere la congruenza $1392x \equiv 24^{46} \pmod{120}$».

La potenza non va calcolata. È lì proprio per obbligarti a semplificare prima. Il metodo è quello della [D25](D25_congruenze_lineari_criteri_divisibilita.html) in quattro mosse.

**Mossa 1: ci sono soluzioni?** Il massimo comun divisore tra il coefficiente 1392 e il modulo 120 è ancora 24, quello del punto 1. Il numero a destra è una potenza di 24, quindi è un multiplo di 24. Le soluzioni ci sono, e modulo 120 sono 24.

**Mossa 2: divido tutto per 24**, coefficiente, numero a destra e modulo.

| | Prima | Dopo |
|---|---|---|
| Coefficiente | 1392 | 58 |
| Numero a destra | $24^{46}$ | $24^{45}$ |
| Modulo | 120 | 5 |

Dividere una potenza per la sua base toglie uno all'esponente. La congruenza è diventata $58x \equiv 24^{45} \pmod 5$.

**Mossa 3: riduco modulo 5.** 58 dà resto 3. 24 dà resto 4, che è come dire $-1$: e $-1$ elevato a un esponente dispari resta $-1$. Quindi $24^{45}$ è congruo a $-1$, cioè a 4. La congruenza è $3x \equiv 4 \pmod 5$.

**Mossa 4: moltiplico per l'inverso.** L'inverso di 3 modulo 5 è 2, perché $3 \cdot 2 = 6$ dà resto 1. Moltiplico i due lati per 2: $x \equiv 8$, cioè $x \equiv 3 \pmod 5$.

**La risposta.** Le soluzioni sono gli interi che danno resto 3 nella divisione per 5. Modulo 120 sono le 24 classi di 3, 8, 13, e così via fino a 118.

```grafico
titolo: Le soluzioni sulla retta dei numeri, da 0 a 20. Sono i punti verdi, uno ogni cinque, a partire da 3. Modulo 120 ce ne sono 24
x: -1 21
y: -1.6 1.8
assi: no
griglia: no
proporzioni: libere
segmento: 0 0 20 0 | grigio
punto: 0 0 | grigio
punto: 5 0 | grigio
punto: 10 0 | grigio
punto: 15 0 | grigio
punto: 20 0 | grigio
punto: 3 0 | verde
punto: 8 0 | verde
punto: 13 0 | verde
punto: 18 0 | verde
testo: 0 -0.8 | grigio | "0"
testo: 5 -0.8 | grigio | "5"
testo: 10 -0.8 | grigio | "10"
testo: 15 -0.8 | grigio | "15"
testo: 20 -0.8 | grigio | "20"
testo: 3 0.9 | verde | "3"
testo: 8 0.9 | verde | "8"
testo: 13 0.9 | verde | "13"
testo: 18 0.9 | verde | "18"
```

**Il controllo.** Provo $x = 3$ nella congruenza di partenza. A sinistra: $1392 \cdot 3 = 4176$, che diviso per 120 dà resto 96. A destra: $24^2 = 576$ dà resto 96, $24^3$ dà di nuovo 24, e così via alternando: gli esponenti pari danno 96. I due lati coincidono.

> [!TRAPPOLA] La svista della soluzione ufficiale
> La soluzione pubblicata arriva correttamente a $3x \equiv -1 \pmod 5$, poi scrive che l'inverso di 3 modulo 5 è 3 e conclude $x \equiv 2$. L'inverso di 3 è 2, e la conclusione giusta è $x \equiv 3$. Si vede dal controllo: con $x = 2$ il lato sinistro è $2784$, che dà resto 24 e non 96. Le quattro mosse sono le stesse: cambia solo l'ultimo conto.

::: prova Nella versione D la congruenza è $1287x \equiv 33^{44} \pmod{165}$, e il massimo comun divisore è 33. Risolvila.
Divido per 33: $39x \equiv 33^{43} \pmod 5$. 39 dà resto 4, cioè $-1$. 33 dà resto 3, e le potenze di 3 modulo 5 si ripetono ogni 4: $3^{43}$ è come $3^3 = 27$, che dà resto 2. Quindi $-x \equiv 2$, cioè $x \equiv 3 \pmod 5$. Modulo 165 le soluzioni sono 33.
:::

> [!RICORDA]
> - Prima domanda: il massimo comun divisore tra coefficiente e modulo divide il numero a destra?
> - Si divide tutto per quel numero, modulo compreso. Una potenza perde uno all'esponente.
> - Le potenze si riducono prima modulo il nuovo modulo: spesso la base diventa 1 o $-1$.
> - Il controllo con un numero trova gli errori dell'ultimo passaggio.

## Problema 2, punto a): ben definita e omomorfismo

Il secondo problema parla di una funzione tra due gruppi: «Si consideri la funzione $\varphi \colon \mathbb{Z}_{30} \to \mathbb{Z}_7^\times$ che manda $[a]_{30}$ in $[2^a]_7$. Dimostrare che $\varphi$ è ben definita e che è un omomorfismo». Vale 3 punti.

Il gruppo di partenza sono le 30 classi resto modulo 30, con la somma. Quello di arrivo sono le classi invertibili modulo 7, cioè le classi da 1 a 6, con il prodotto. La funzione prende una classe, sceglie un suo rappresentante $a$ e calcola 2 elevato ad $a$, modulo 7.

**Il conto che serve a tutto il problema** sono le potenze della classe di 2 modulo 7:

| Esponente | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Potenza di 2, modulo 7 | 2 | 4 | 1 | 2 | 4 | 1 |

Dopo tre passi si torna a 1 e la fila ricomincia. La classe di 2 ha **periodo 3**: il valore di $2^a$ modulo 7 dipende solo dal resto di $a$ nella divisione per 3.

**Ben definita.** Il dubbio è questo: la stessa classe ha tanti rappresentanti, per esempio 4 e 34 sono la stessa classe modulo 30. La formula dà lo stesso risultato con tutti e due? Sì, e si scrive così:

1. se $[a]_{30} = [b]_{30}$, allora $a - b$ è un multiplo di 30;
2. 30 è un multiplo di 3, quindi $a - b$ è anche un multiplo di 3;
3. il periodo della classe di 2 è 3, quindi $2^a$ e $2^b$ sono la stessa classe modulo 7.

Tutto si regge sul fatto che **il periodo, 3, divide il modulo di partenza, 30**. È la condizione della [D24](D24_omomorfismi_classi_resto_rsa.html).

**Omomorfismo.** Va mostrato che la funzione trasforma l'operazione di partenza, la somma, in quella di arrivo, il prodotto. È la regola delle potenze:

$$\varphi([a] + [b]) = [2^{a+b}]_7 = [2^a]_7 \cdot [2^b]_7 = \varphi([a]) \cdot \varphi([b])$$

> [!TRAPPOLA] Somma da una parte, prodotto dall'altra
> I due gruppi hanno operazioni diverse. Scrivere $\varphi(a + b) = \varphi(a) + \varphi(b)$ è sbagliato: a destra le classi di $\mathbb{Z}_7^\times$ si moltiplicano.

::: prova La formula $[a]_{20} \mapsto [2^a]_7$ definisce una funzione da $\mathbb{Z}_{20}$ a $\mathbb{Z}_7^\times$?
No. Il periodo della classe di 2 è 3, e 3 non divide 20. Un esempio che la rompe: 0 e 20 sono la stessa classe modulo 20, ma $2^0 = 1$ mentre $2^{20}$ è come $2^2 = 4$, perché 20 dà resto 2 nella divisione per 3.
:::

> [!RICORDA]
> - Prima cosa: le potenze della base, fino a trovare 1. Il numero di passi è il periodo.
> - Ben definita: il periodo divide il modulo di partenza.
> - Omomorfismo: la regola delle potenze, somma degli esponenti uguale prodotto delle potenze.

## Problema 2, punto b): nucleo e immagine

Il secondo punto vale 4 punti: «Determinare $\ker(\varphi)$, $\operatorname{im}(\varphi)$ e i loro rispettivi ordini».

Il **nucleo** sono le classi di partenza che finiscono nell'elemento neutro di arrivo. Qui il gruppo di arrivo ha il prodotto, quindi il neutro è la classe di 1. L'**immagine** sono le classi di arrivo raggiunte da almeno una classe di partenza. L'**ordine** di un insieme è il numero dei suoi elementi.

**Il nucleo.** Cerco gli $a$ con $2^a$ congruo a 1 modulo 7. Dalla tabella delle potenze succede quando $a$ è un multiplo di 3. Tra 0 e 29 i multipli di 3 sono dieci:

$$\ker(\varphi) = \{[0], [3], [6], [9], [12], [15], [18], [21], [24], [27]\}$$

L'ordine del nucleo è 10.

**L'immagine.** I valori che $2^a$ può prendere modulo 7 sono solo quelli della tabella: 1, 2 e 4.

$$\operatorname{im}(\varphi) = \{[1]_7, [2]_7, [4]_7\}$$

L'ordine dell'immagine è 3. È il sottogruppo generato dalla classe di 2.

Nel disegno le trenta classi di partenza sono divise in tre gruppi secondo il resto nella divisione per 3. Ogni gruppo finisce in una sola classe di arrivo.

```grafico
titolo: Le 30 classi di partenza divise in tre file da dieci, secondo il resto nella divisione per 3. Ogni fila finisce in una sola classe modulo 7. La fila in verde è il nucleo: finisce nella classe di 1
x: 0 12
y: 0 6.6
assi: no
griglia: no
proporzioni: libere
poligono: 0.2 4.6 7.2 4.6 7.2 6.2 0.2 6.2 | verde | tenue
poligono: 0.2 2.5 7.2 2.5 7.2 4.1 0.2 4.1 | blu
poligono: 0.2 0.4 7.2 0.4 7.2 2 0.2 2 | blu
testo: 3.7 5.4 | verde | "0, 3, 6, …, 27"
testo: 3.7 3.3 | blu | "1, 4, 7, …, 28"
testo: 3.7 1.2 | blu | "2, 5, 8, …, 29"
freccia: 7.4 5.4 9.6 5.4 | verde
freccia: 7.4 3.3 9.6 3.3 | blu
freccia: 7.4 1.2 9.6 1.2 | blu
poligono: 9.8 4.8 11.6 4.8 11.6 6 9.8 6 | verde | tenue
poligono: 9.8 2.7 11.6 2.7 11.6 3.9 9.8 3.9 | ambra
poligono: 9.8 0.6 11.6 0.6 11.6 1.8 9.8 1.8 | ambra
testo: 10.7 5.4 | verde | "1"
testo: 10.7 3.3 | ambra | "2"
testo: 10.7 1.2 | ambra | "4"
```

**Un controllo che vale sempre.** L'ordine del nucleo per l'ordine dell'immagine dà l'ordine del gruppo di partenza: $10 \cdot 3 = 30$. Se il prodotto non torna, uno dei due insiemi è sbagliato.

::: prova Nella versione B la funzione va da $\mathbb{Z}_{24}$ a $\mathbb{Z}_5^\times$ e manda $[a]_{24}$ in $[2^a]_5$. Trova l'ordine del nucleo e quello dell'immagine.
Le potenze di 2 modulo 5 sono 2, 4, 3, 1: il periodo è 4. Il nucleo sono i multipli di 4 tra 0 e 23, che sono 6. L'immagine sono le quattro classi 1, 2, 3 e 4, cioè tutto il gruppo di arrivo. Controllo: $6 \cdot 4 = 24$.
:::

> [!RICORDA]
> - Nucleo: gli esponenti multipli del periodo. Sono il modulo di partenza diviso per il periodo.
> - Immagine: le potenze della base. Sono tante quante il periodo.
> - Ordine del nucleo per ordine dell'immagine: ordine del gruppo di partenza.

## Problema 2, punto c): immagine e controimmagine di un insieme

L'ultimo punto vale 4 punti e dà due insiemi: «$X = \{[2]_{30}, [3]_{30}, [5]_{30}\}$ e $Y = \{[2]_7, [3]_7\}$. Determinare $\varphi(X)$ e $\varphi^{-1}(Y)$».

Sono le due operazioni della [D04](D04_funzioni_immagini_controimmagini.html). L'**immagine** di $X$ si ottiene applicando la funzione a ogni elemento di $X$. La **controimmagine** di $Y$ sono tutti gli elementi di partenza che finiscono dentro $Y$. Il simbolo $\varphi^{-1}$ qui non vuol dire che la funzione ha un'inversa: questa non ce l'ha, perché non è iniettiva.

**L'immagine di X.** Tre conti, ognuno ridotto con il resto dell'esponente nella divisione per 3:

| Classe di partenza | Resto dell'esponente | Valore |
|---|---|---|
| $[2]_{30}$ | 2 | $[4]_7$ |
| $[3]_{30}$ | 0 | $[1]_7$ |
| $[5]_{30}$ | 2 | $[4]_7$ |

Due classi danno lo stesso valore, e in un insieme si scrive una volta sola: $\varphi(X) = \{[1]_7, [4]_7\}$.

**La controimmagine di Y.** Guardo gli elementi di $Y$ uno alla volta.

1. La classe di 3 non è nell'immagine, che è fatta solo da 1, 2 e 4. Nessuna classe di partenza ci arriva: non porta niente.
2. La classe di 2 si ottiene quando l'esponente dà resto 1 nella divisione per 3. Nel disegno è la fila di mezzo.

$$\varphi^{-1}(Y) = \{[1], [4], [7], [10], [13], [16], [19], [22], [25], [28]\}$$

Sono dieci classi, tante quante il nucleo. Non è un caso: tutte le file del disegno hanno la stessa lunghezza.

> [!TRAPPOLA] Un elemento fuori dall'immagine non è un errore del testo
> Chi scrive il problema mette apposta in $Y$ una classe che la funzione non raggiunge. La controimmagine di quell'elemento è vuota, e va detto con una frase.

::: prova Nella versione C la funzione va da $\mathbb{Z}_{18}$ a $\mathbb{Z}_7^\times$ con la stessa formula, e $Y = \{[1]_7, [3]_7\}$. Qual è la controimmagine di Y?
La classe di 3 non è nell'immagine. Resta la classe di 1, la cui controimmagine è il nucleo: i multipli di 3 tra 0 e 17, cioè le classi di 0, 3, 6, 9, 12 e 15.
:::

> [!RICORDA]
> - Immagine di un insieme: applica la funzione a ogni elemento e togli i doppioni.
> - Controimmagine: per ogni elemento di $Y$, prima chiediti se è nell'immagine.
> - La controimmagine di un elemento raggiunto ha sempre tanti elementi quanti il nucleo.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $[a]_N$ | «la classe di a modulo N» | tutti gli interi con lo stesso resto di $a$ nella divisione per $N$ | $[4]_{30}$ |
| $\mathbb{Z}_N$ | «zeta enne» | le classi resto modulo $N$, con la somma | $\mathbb{Z}_{30}$ ha 30 elementi |
| $\mathbb{Z}_N^\times$ | «zeta enne per» | le classi invertibili modulo $N$, con il prodotto | $\mathbb{Z}_7^\times$ ha 6 elementi |
| $a \equiv b \pmod N$ | «a è congruo a b modulo N» | $a$ e $b$ hanno lo stesso resto nella divisione per $N$ | $8 \equiv 3 \pmod 5$ |
| $\ker(\varphi)$ | «nucleo di fi» | gli elementi che finiscono nel neutro | i multipli di 3 |
| $\operatorname{im}(\varphi)$ | «immagine di fi» | gli elementi di arrivo raggiunti | le classi di 1, 2 e 4 |
| $\varphi^{-1}(Y)$ | «controimmagine di Y» | gli elementi di partenza che finiscono in $Y$ | la fila di mezzo del disegno |

## Verso l'esame

I due problemi di questo appello sono tra i tipi più frequenti. Negli appelli dal 2025 al 2026 i problemi sono quasi sempre due tra questi quattro:

1. **aritmetica in catena**: massimo comun divisore, Bézout, equazione con soluzioni intere, congruenza (08/06/2026; con un inverso al posto dell'equazione, 10/09/2026);
2. **un omomorfismo tra classi resto**: ben definito, nucleo, immagine, controimmagine (08/06/2026, 03/02/2026);
3. **una permutazione**: cicli disgiunti, tipo, periodo, potenze, quante hanno lo stesso tipo (10/09/2026, 13/01/2026);
4. **un conteggio**: numeri divisibili per qualcosa, parole, scelte con vincoli (01/07/2026).

### Come si scrive una risposta

> [!METODO] Un punto di un problema, sul foglio
> 1. Una riga che dice che cosa stai per usare: «applico l'algoritmo di Euclide», «il periodo della classe di 2 è 3».
> 2. I passaggi, uno per riga, senza saltare le sostituzioni.
> 3. La risposta in fondo, messa in evidenza.
> 4. Se c'è tempo, il controllo con un numero.

> [!ESAME] Appello del 10/09/2026, problema 2, punto a), versione A
> «Determinare l'inverso di 73 in $\mathbb{Z}_{125}^\times$.» È lo stesso conto del punto 1 di questa pagina, letto in un altro modo. La discesa dà $125 = 73 + 52$, $73 = 52 + 21$, $52 = 2 \cdot 21 + 10$, $21 = 2 \cdot 10 + 1$. La risalita dà $1 = 12 \cdot 73 - 7 \cdot 125$. Modulo 125 il secondo pezzo sparisce: l'inverso di 73 è 12.

### Errori da evitare

- Fermarsi al numero finale senza scrivere perché: «motivando adeguatamente» è nel testo.
- Nella risalita, fare i prodotti e perdere i resti da sostituire.
- Dividere una congruenza per il massimo comun divisore dimenticando di dividere anche il modulo.
- Calcolare la potenza grande invece di ridurre prima la base.
- Usare la somma nel gruppo di arrivo quando l'operazione è il prodotto.
- Scrivere nella controimmagine un elemento che dà una classe fuori da $Y$, o dimenticare di dire che una classe di $Y$ non è raggiunta.

## Quiz

Le domande sono costruite sulle altre tre versioni dei problemi dell'08/06/2026: i numeri sono quelli dei fogli B, C e D. Le risposte le ho calcolate io e ricontrollate con un programma, perché per queste versioni la soluzione ufficiale non è pubblicata.

```quiz
D: Problema 1 dell'08/06/2026, versione B. Il massimo comun divisore di 1008 e 132 è
+ 12
- 6
- 24
- 36
- 4
= La discesa è $1008 = 7 \cdot 132 + 84$, $132 = 84 + 48$, $84 = 48 + 36$, $48 = 36 + 12$, $36 = 3 \cdot 12$. L'ultimo resto non nullo è 12. La più insidiosa è 36, il penultimo resto: ci si ferma una riga prima. 24 è il risultato della versione A.

D: Problema 1 dell'08/06/2026, versione D. Il massimo comun divisore di 1287 e 165 è 33. Quale di queste equazioni ha soluzioni intere?
+ $1287x + 165y = 99$
- $1287x + 165y = 22$
- $1287x + 165y = 55$
- $1287x + 165y = 100$
- $1287x + 165y = 3$
= Serve che 33 divida il numero a destra, e solo 99 è un multiplo di 33. La più insidiosa è quella con 3: 3 divide 33, ma la condizione va nell'altro verso. 22 e 55 sono multipli di 11, che è solo uno dei fattori di 33.

D: Problema 1 dell'08/06/2026, versione C. La congruenza $936x \equiv 42^{31} \pmod{168}$ ha soluzioni, e il massimo comun divisore di 936 e 168 è 24. Quante sono le soluzioni modulo 168?
+ 24
- 7
- 1
- 168
- 0
= Quando ci sono, le soluzioni modulo il modulo di partenza sono tante quante il massimo comun divisore: 24. Dopo la divisione resta una sola classe modulo 7, e da qui viene la risposta insidiosa 7, che è il nuovo modulo e non il numero delle soluzioni. La risposta 1 conta le soluzioni modulo 7, non modulo 168.

D: Problema 2 dell'08/06/2026, versione B. La funzione $\varphi \colon \mathbb{Z}_{24} \to \mathbb{Z}_5^\times$ manda $[a]_{24}$ in $[2^a]_5$. Quanti elementi ha il nucleo?
+ 6
- 4
- 12
- 24
- 1
= Le potenze di 2 modulo 5 sono 2, 4, 3, 1: il periodo è 4. Il nucleo sono i multipli di 4 tra 0 e 23, che sono $24 : 4 = 6$. La più insidiosa è 4, che è il periodo e quindi l'ordine dell'immagine. 1 sarebbe giusto solo se la funzione fosse iniettiva.

D: Problema 2 dell'08/06/2026, versione D. La funzione $\theta \colon \mathbb{Z}_{40} \to \mathbb{Z}_{11}^\times$ manda $[a]_{40}$ in $[3^a]_{11}$. Quanti elementi ha l'immagine?
+ 5
- 10
- 8
- 40
- 11
= Le potenze di 3 modulo 11 sono 3, 9, 5, 4, 1: il periodo è 5, e l'immagine ha 5 elementi. La più insidiosa è 10, il numero di elementi del gruppo di arrivo: la funzione non lo raggiunge tutto. 8 è l'ordine del nucleo, $40 : 5$.

D: Problema 2 dell'08/06/2026, versione C. La funzione $\psi \colon \mathbb{Z}_{18} \to \mathbb{Z}_7^\times$ manda $[a]_{18}$ in $[2^a]_7$, e $Y = \{[1]_7, [3]_7\}$. Quanti elementi ha $\psi^{-1}(Y)$?
+ 6
- 12
- 2
- 3
- 0
= L'immagine è fatta dalle classi di 1, 2 e 4: la classe di 3 non è raggiunta. Resta la controimmagine della classe di 1, che è il nucleo: i multipli di 3 tra 0 e 17, sei classi. La più insidiosa è 12, che conta sei classi anche per la classe di 3. La risposta 2 conta gli elementi di $Y$.

D: Una sola di queste formule NON definisce una funzione tra i due gruppi indicati. Quale?
+ $[a]_{20} \mapsto [2^a]_7$, da $\mathbb{Z}_{20}$ a $\mathbb{Z}_7^\times$
- $[a]_{30} \mapsto [2^a]_7$, da $\mathbb{Z}_{30}$ a $\mathbb{Z}_7^\times$
- $[a]_{24} \mapsto [2^a]_5$, da $\mathbb{Z}_{24}$ a $\mathbb{Z}_5^\times$
- $[a]_{18} \mapsto [2^a]_7$, da $\mathbb{Z}_{18}$ a $\mathbb{Z}_7^\times$
- $[a]_{40} \mapsto [3^a]_{11}$, da $\mathbb{Z}_{40}$ a $\mathbb{Z}_{11}^\times$
= La formula ha senso quando il periodo della base divide il modulo di partenza. La classe di 2 modulo 7 ha periodo 3, e 3 non divide 20. Le altre quattro sono le funzioni delle versioni A, B, C e D dell'appello: i periodi sono 3, 4, 3 e 5, e dividono 30, 24, 18 e 40.
```

## Esercizi

::: esercizio base Versione B, problema 1, punto 1
Calcola il massimo comun divisore di 1008 e 132 ed esprimilo con l'identità di Bézout.
::: soluzione
Discesa: $1008 = 7 \cdot 132 + 84$, $132 = 84 + 48$, $84 = 48 + 36$, $48 = 36 + 12$, $36 = 3 \cdot 12$. Il massimo comun divisore è 12.

Risalita: $12 = 48 - 36 = 48 - (84 - 48) = 2 \cdot 48 - 84 = 2 \cdot (132 - 84) - 84 = 2 \cdot 132 - 3 \cdot 84 = 2 \cdot 132 - 3 \cdot (1008 - 7 \cdot 132) = 23 \cdot 132 - 3 \cdot 1008$.

Controllo: $23 \cdot 132 = 3036$ e $3 \cdot 1008 = 3024$. La differenza è 12.
:::

::: esercizio base Versione B, problema 1, punto 2
Di' se le equazioni $1008x + 132y = 15$ e $1008x + 132y = 36$ hanno soluzioni intere, e in caso affermativo trovane una.
::: soluzione
Il massimo comun divisore è 12. Non divide 15: la prima equazione non ha soluzioni intere. Divide 36, che è $3 \cdot 12$. Moltiplico per 3 l'identità $12 = 23 \cdot 132 - 3 \cdot 1008$ e ottengo $36 = 69 \cdot 132 - 9 \cdot 1008$. Una soluzione è $x = -9$, $y = 69$.
:::

::: esercizio esame Versione B, problema 1, punto 3
Risolvi la congruenza $1008x \equiv 36^{25} \pmod{132}$.
::: soluzione
Il massimo comun divisore tra 1008 e 132 è 12, e $36^{25}$ è un multiplo di 12: le soluzioni ci sono, e modulo 132 sono 12.

Divido per 12. Il coefficiente diventa 84, il modulo 11. A destra $36^{25} : 12 = 3 \cdot 36^{24}$, perché 36 è $3 \cdot 12$.

Riduco modulo 11: 84 dà resto 7 e 36 dà resto 3, quindi a destra c'è $3 \cdot 3^{24} = 3^{25}$. Le potenze di 3 modulo 11 sono 3, 9, 5, 4, 1: si ripetono ogni 5, e 25 è un multiplo di 5. A destra resta 1.

La congruenza è $7x \equiv 1 \pmod{11}$: la soluzione è l'inverso di 7, che è 8, perché $7 \cdot 8 = 56 = 55 + 1$.

Risposta: $x \equiv 8 \pmod{11}$. Modulo 132 sono le classi di 8, 19, 30, fino a 129.
:::

::: esercizio medio Versione D, problema 2, punti a) e b)
La funzione $\theta \colon \mathbb{Z}_{40} \to \mathbb{Z}_{11}^\times$ manda $[a]_{40}$ in $[3^a]_{11}$. Mostra che è ben definita e trova nucleo, immagine e i loro ordini.
::: soluzione
Le potenze di 3 modulo 11: $3^1 = 3$, $3^2 = 9$, $3^3 = 27$ che dà 5, $3^4$ dà $5 \cdot 3 = 15$ cioè 4, $3^5$ dà $4 \cdot 3 = 12$ cioè 1. Il periodo è 5.

Ben definita: se due interi sono nella stessa classe modulo 40, la loro differenza è un multiplo di 40, quindi di 5, e le due potenze di 3 coincidono modulo 11.

Nucleo: i multipli di 5 tra 0 e 39, cioè le classi di 0, 5, 10, 15, 20, 25, 30 e 35. Ordine 8.

Immagine: le classi di 1, 3, 4, 5 e 9. Ordine 5. Controllo: $8 \cdot 5 = 40$.
:::

::: esercizio esame Versione D, problema 2, punto c)
Con la funzione dell'esercizio precedente, $X = \{[1]_{40}, [3]_{40}, [5]_{40}\}$ e $Y = \{[1]_{11}, [4]_{11}\}$. Trova $\theta(X)$ e $\theta^{-1}(Y)$.
::: soluzione
Immagine di $X$: $3^1$ dà 3, $3^3$ dà 5, $3^5$ dà 1. Quindi $\theta(X) = \{[1], [3], [5]\}$.

Controimmagine di $Y$: tutte e due le classi sono nell'immagine. La classe di 1 si ottiene con gli esponenti multipli di 5. La classe di 4 si ottiene con gli esponenti che danno resto 4 nella divisione per 5.

$\theta^{-1}(Y)$ è fatta dalle classi di 0, 5, 10, 15, 20, 25, 30, 35 e di 4, 9, 14, 19, 24, 29, 34, 39: sedici classi, otto per ognuno dei due elementi di $Y$.
:::

::: esercizio difficile Quando la formula ha senso
Per quali moduli $N$ tra 10 e 20 la formula $[a]_N \mapsto [3^a]_{11}$ definisce un omomorfismo da $\mathbb{Z}_N$ a $\mathbb{Z}_{11}^\times$?
::: soluzione
Il periodo della classe di 3 modulo 11 è 5. La formula ha senso quando 5 divide $N$: tra 10 e 20 succede per 10, 15 e 20. Quando è ben definita è sempre un omomorfismo, per la regola delle potenze.
:::

## Domande di ripasso

::: domanda Come sono divisi i 32 punti dello scritto?
10 al quiz e 11 a ognuno dei due problemi. Si passa con 18, e con meno di 6 nel quiz i problemi non vengono corretti.
:::

::: domanda Come si trova l'identità di Bézout?
Con la discesa dell'algoritmo di Euclide e poi la risalita: dalla riga che ha come resto il massimo comun divisore si sostituiscono i resti all'indietro, senza fare i prodotti.
:::

::: domanda Quando un'equazione con due incognite intere ha soluzioni?
Quando il massimo comun divisore dei due coefficienti divide il numero a destra. Una soluzione si ottiene moltiplicando l'identità di Bézout.
:::

::: domanda Quali sono le quattro mosse per una congruenza lineare?
Controllare che il massimo comun divisore tra coefficiente e modulo divida il numero a destra; dividere tutto, modulo compreso; ridurre i numeri modulo il nuovo modulo; moltiplicare per l'inverso del coefficiente.
:::

::: domanda Quando la formula che manda una classe in una potenza è ben definita?
Quando il periodo della base divide il modulo di partenza.
:::

::: domanda Come si trovano nucleo e immagine di una funzione di quel tipo?
Il nucleo sono le classi il cui esponente è un multiplo del periodo. L'immagine sono le potenze della base. Il prodotto dei due ordini è l'ordine del gruppo di partenza.
:::

## Glossario

```glossario
Algoritmo di Euclide | Divisioni una dopo l'altra, ogni volta divisore diviso resto, fino al resto zero; l'ultimo resto non nullo è il massimo comun divisore.
Identità di Bézout | Il massimo comun divisore di due interi scritto come somma di un multiplo del primo e di un multiplo del secondo.
Congruenza lineare | Una congruenza con l'incognita moltiplicata per un coefficiente.
Periodo | Il primo esponente positivo che dà l'elemento neutro.
Ben definita | Una formula sulle classi che dà lo stesso risultato con ogni rappresentante della stessa classe.
Omomorfismo | Funzione tra due gruppi che rispetta le operazioni.
Nucleo | Gli elementi che un omomorfismo manda nell'elemento neutro.
Immagine | Gli elementi di arrivo raggiunti da almeno un elemento di partenza.
Controimmagine | Gli elementi di partenza che finiscono in un insieme dato.
```

## Checklist

```checklist
- So come sono divisi i punti dello scritto e quanti ne servono nel quiz.
- So fare la discesa e la risalita dell'algoritmo di Euclide senza perdere i resti.
- So dire se un'equazione con due incognite intere ha soluzioni, e trovarne una.
- So risolvere una congruenza lineare con una potenza a destra, in quattro mosse.
- So controllare una soluzione sostituendo un numero.
- So mostrare che una funzione tra classi resto è ben definita e che è un omomorfismo.
- So trovare nucleo, immagine e i loro ordini, e controllarli con il prodotto.
- So trovare immagine e controimmagine di un insieme.
```

## Fonti

- Appello di Matematica Discreta dell'08/06/2026: problemi 1 e 2, versione A con la soluzione ufficiale; versioni B, C e D (solo i testi). Dal Moodle 2025/26 del corso, aperto agli ospiti.
- Appello del 10/09/2026, problema 2, punto a), versione A, con la soluzione ufficiale.
- A. Mori, *Lezioni di Matematica Discreta* (testo del canale B): cap. 4 (algoritmo di Euclide, identità di Bézout), cap. 6 (omomorfismi, nucleo, immagine), cap. 7 (congruenze, classi invertibili).
- Regole d'esame di MDAG, parte di Matematica Discreta: struttura dello scritto e punteggi.
- Nella soluzione ufficiale del punto 3 del problema 1, versione A, c'è una svista nell'ultimo passaggio (inverso di 3 modulo 5): la risposta di questa pagina, $x \equiv 3 \pmod 5$, l'ho controllata con un programma su tutte le classi modulo 120. Le risposte delle versioni B, C e D sono calcolate da me e ricontrollate allo stesso modo.
- L'argomento della lezione l'ho scelto io: gli argomenti svolti in aula non li ho.
