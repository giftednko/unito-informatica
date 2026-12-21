---
corso: FDA
lezione: "32"
titolo: "Automi deterministici, non deterministici e linguaggi regolari"
data: 2026-12-17
docenti: Stefano Berardi
sopratitolo: Canale B · Lezione 32 · Libro, parte 2, §12.5
derivazioni: si
descrizione: >-
  Appunti della lezione 32 di Fondamenti dell'Informatica (canale B): la costruzione dei sottoinsiemi, che da un
  automa non deterministico ricava un automa deterministico equivalente, lo stato pozzo per le frecce mancanti, il
  teorema per cui un linguaggio è regolare esattamente quando è accettato da un automa a stati finiti, e le domande
  delle simulazioni d'esame sul tipo di linguaggio di un automa.
lede: >-
  Un automa non deterministico sembra più potente di uno deterministico, perché può scegliere. Non lo è: basta far
  seguire a un automa deterministico tutti i tentativi insieme. Con questo si chiude il giro, e grammatiche regolari,
  automi deterministici e automi non deterministici descrivono gli stessi linguaggi.
materiale: libro
scheda:
  Libro: Johnsonbaugh, parte 2, §12.5
  Docente: Stefano Berardi · canale B · A.A. 2026/27
  Lezione: prevista per giovedì 17/12, 9–11
  Tempo di studio: 2 ore
fonte: >-
  Diario delle lezioni del canale B (lezione 33 del docente); risposte ufficiali alle domande di ripasso e agli
  esercizi del §12.5 e all'autoverifica del capitolo 12 (appendice pubblicata sul Moodle del canale A); simulazione
  d'esame 2 del 2023/24, quiz sull'automa
appunti_html: appunti/FDA/32_automi_deterministici_non_deterministici.html
genera_html: true
---

## In breve

- Da ogni automa **non deterministico** si costruisce un automa **deterministico equivalente**: i suoi stati sono **insiemi di stati** del primo.
- Lo stato iniziale è l'insieme con il solo stato iniziale; da un insieme, leggendo un simbolo, si va nell'insieme di tutti gli stati raggiungibili; un insieme è accettante se contiene almeno uno stato accettante.
- Gli insiemi possibili sono $2^n$ per $n$ stati, ma bastano quelli **raggiungibili** dallo stato iniziale.
- L'**insieme vuoto** è uno stato come gli altri: è il «pozzo» in cui finisce una lettura che si è bloccata, e da cui non si esce.
- **Teorema**: un linguaggio è regolare esattamente quando esiste un automa a stati finiti che lo accetta.
- Grammatiche regolari, automi deterministici e automi non deterministici descrivono la stessa famiglia di linguaggi: i **linguaggi regolari**.

> [!CANALI]
> **Canale B.** È la lezione 33 del docente, la 32 di questi appunti, di giovedì 17/12, dalle 9 alle 11. L'ho scritta **prima** della lezione, sul diario pubblicato in anticipo: «Sezione 12.5 Equivalenza tra Grammatiche Regolari, Automi deterministici e Automi non-deterministici sempre a stati finiti». Serve la [lezione 31](31_grammatiche_regolari_automi_non_deterministici.html).
>
> **Canali A e C.** Il libro e l'esame sono gli stessi.
>
> **Che cosa ho usato.** Il libro Pearson non ce l'ho. La costruzione e il teorema sono quelli delle risposte ufficiali alle domande di ripasso del §12.5; i numeri dei teoremi del libro non li conosco. Gli esempi sono gli automi della lezione 31. L'ultima sezione, su un linguaggio che non è regolare, non è nel diario: è in un riquadro chiuso, e all'esame non dovrebbe servire. Ogni automa deterministico di questa lezione l'ho confrontato con un programma con quello non deterministico da cui viene, su tutte le stringhe fino a 10 simboli.

## Seguire tutti i tentativi insieme

Nella [lezione 31](31_grammatiche_regolari_automi_non_deterministici.html), per decidere se un automa non deterministico accetta una stringa, non si provavano i percorsi uno per uno: si teneva l'**insieme degli stati possibili** dopo ogni simbolo. Quell'insieme, a ogni passo, è determinato: dipende solo dall'insieme di prima e dal simbolo letto. Non c'è nessuna scelta da fare.

Ecco l'idea: un insieme di stati possibili è lo **stato** di un altro automa, deterministico.

L'automa non deterministico che accetta le stringhe che finiscono con `ab`:

```grafico
titolo: Un automa non deterministico. Dallo stato `0` partono due frecce con l'etichetta `a`: una torna in `0`, l'altra va in `1`. Dallo stato `1` non parte nessuna freccia `a`, e dallo stato `2` non parte niente
x: 0 10
y: 1.5 4.7
assi: no
griglia: no
cerchio: 1.9 2.6 0.55 | blu
testo: 1.9 2.6 | blu | "0"
cerchio: 5 2.6 0.55 | blu
testo: 5 2.6 | blu | "1"
cerchio: 8.1 2.6 0.55 | blu
cerchio: 8.1 2.6 0.42 | blu
testo: 8.1 2.6 | blu | "2"
freccia: 0.6 2.6 1.31 2.6 | accento
freccia: 2.45 2.6 4.41 2.6 | grigio
testo: 3.43 2.94 | grigio | "a"
freccia: 5.55 2.6 7.51 2.6 | grigio
testo: 6.53 2.94 | grigio | "b"
arco: 1.9 3.39 0.36 -1.1 4.24 | grigio
freccia: 1.6 3.19 1.74 3.07 | grigio
testo: 1.9 4.05 | grigio | "a, b"
```

Si parte dall'insieme $\{0\}$ e, per ogni insieme che si incontra, si calcola dove si va con `a` e dove con `b`.

| Insieme | con `a` | con `b` | Contiene `2`? |
|---|---|---|---|
| $\{0\}$ | $\{0, 1\}$ | $\{0\}$ | no |
| $\{0, 1\}$ | $\{0, 1\}$ | $\{0, 2\}$ | no |
| $\{0, 2\}$ | $\{0, 1\}$ | $\{0\}$ | sì |

Una casella si calcola così. Dall'insieme $\{0, 1\}$ con `b`: da `0` con `b` si va in $\{0\}$; da `1` con `b` si va in $\{2\}$; mettendoli insieme, $\{0, 2\}$.

Dopo tre righe non compaiono insiemi nuovi: la tabella è chiusa. È la tabella di un automa **deterministico** con tre stati, in cui ogni casella contiene un solo stato, che per caso ha il nome di un insieme.

```grafico
titolo: L'automa deterministico ricavato da quello qui sopra. Ogni stato è un insieme di stati del primo. Da ogni cerchio parte una sola freccia `a` e una sola freccia `b`. È accettante $\{0, 2\}$, l'unico insieme che contiene lo stato accettante `2`
x: 0 10
y: 0.1 5
assi: no
griglia: no
cerchio: 1.9 2.6 0.8 | blu
testo: 1.9 2.6 | blu | "{0}"
cerchio: 5 2.6 0.8 | blu
testo: 5 2.6 | blu | "{0,1}"
cerchio: 8.1 2.6 0.8 | blu
cerchio: 8.1 2.6 0.67 | blu
testo: 8.1 2.6 | blu | "{0,2}"
freccia: 0.35 2.6 1.06 2.6 | accento
freccia: 2.7 2.6 4.16 2.6 | grigio
testo: 3.43 2.94 | grigio | "a"
freccia: 5.77 2.82 7.29 2.82 | grigio
testo: 6.53 3.16 | grigio | "b"
freccia: 7.33 2.38 5.81 2.38 | grigio
testo: 6.57 2.04 | grigio | "a"
arco: 1.9 3.64 0.36 -1.1 4.24 | grigio
freccia: 1.6 3.44 1.74 3.32 | grigio
testo: 1.9 4.3 | grigio | "b"
arco: 5 3.64 0.36 -1.1 4.24 | grigio
freccia: 4.7 3.44 4.84 3.32 | grigio
testo: 5 4.3 | grigio | "a"
segmento: 8.1 1.8 8.1 0.85 | grigio
segmento: 8.1 0.85 1.9 0.85 | grigio
freccia: 1.9 0.85 1.9 1.76 | grigio
testo: 5 0.5 | grigio | "b"
```

Ogni stato ha un significato. $\{0\}$: «la stringa letta finora non finisce né con `a` né con `ab`». $\{0, 1\}$: «finisce con `a`». $\{0, 2\}$: «finisce con `ab`». L'automa deterministico accetta le stesse stringhe di quello non deterministico: l'ho controllato fino a 10 simboli.

::: prova Leggi `abab` con l'automa deterministico. Per quali stati passa?
$\{0\}$, $\{0, 1\}$, $\{0, 2\}$, $\{0, 1\}$, $\{0, 2\}$. Finisce in $\{0, 2\}$, accettante. Sono gli stessi insiemi della tabella degli stati possibili della lezione 31.
:::

> [!RICORDA]
> - L'insieme degli stati possibili è determinato dall'insieme precedente e dal simbolo letto.
> - Quindi può fare da stato di un automa deterministico.

## La costruzione dei sottoinsiemi

Messa in regola, l'idea diventa una costruzione che vale per ogni automa non deterministico.

> [!TEOREMA] Da non deterministico a deterministico (libro, §12.5, domanda di ripasso 1)
> Sia $A = (I, S, f, \mathcal{A}, \sigma)$ un automa non deterministico a stati finiti. Un automa deterministico equivalente si costruisce così:
>
> - l'insieme degli stati è $\mathcal{P}(S)$, l'insieme delle parti di $S$;
> - i simboli di ingresso sono gli stessi;
> - lo stato iniziale è $\{\sigma\}$;
> - gli stati accettanti sono i sottoinsiemi di $S$ che contengono almeno uno stato accettante di $A$;
> - la funzione di stato successivo $f'$ è: $f'(\emptyset, x) = \emptyset$, e per $X$ non vuoto $f'(X, x)$ è l'unione degli insiemi $f(s, x)$ al variare di $s$ in $X$.

**Come si legge.** Ogni stato del nuovo automa è un insieme di stati di quello vecchio: «i posti in cui potrei essere». Leggendo $x$ da un insieme $X$ si raccolgono tutti gli arrivi possibili partendo da ogni stato di $X$. Un insieme è accettante se **almeno uno** dei suoi stati lo è, perché a un automa non deterministico basta un percorso buono. Il risultato è deterministico: per ogni insieme e ogni simbolo c'è un insieme solo.

Con $n$ stati i sottoinsiemi sono $2^n$: 8 per tre stati, 32 per cinque. Di solito ne servono molti meno, perché tanti non sono **raggiungibili** dallo stato iniziale. Nell'esempio di prima, su 8 sottoinsiemi ne sono serviti 3.

> [!METODO] Costruire la tabella
> 1. Scrivi una riga per l'insieme iniziale $\{\sigma\}$.
> 2. Per ogni simbolo calcola l'insieme di arrivo: l'unione degli arrivi da ogni stato dell'insieme.
> 3. Se un insieme di arrivo non ha ancora la sua riga, aggiungila.
> 4. Ripeti finché non compaiono insiemi nuovi.
> 5. Segna come accettanti gli insiemi che contengono uno stato accettante.

::: prova Un automa non deterministico ha 4 stati. Quanti stati ha, al massimo, l'automa deterministico della costruzione? E quanti sono accettanti se l'unico stato accettante del primo è `3`?
Al massimo $2^4 = 16$. Sono accettanti quelli che contengono `3`: gli altri tre stati possono esserci o no, quindi $2^3 = 8$.
:::

> [!RICORDA]
> - Stati: sottoinsiemi. Iniziale: $\{\sigma\}$. Accettanti: quelli che contengono uno stato accettante.
> - $f'(X, x)$: l'unione degli arrivi da tutti gli stati di $X$.
> - Si calcolano solo gli insiemi raggiungibili.

## Un secondo esempio

Nella lezione 31 una grammatica regolare era diventata un automa non deterministico con tre stati: $\sigma$, $A$ e `F`. La sua funzione di stato successivo:

- $f(\sigma, a) = \{A\}$ e $f(\sigma, b) = \{\sigma, F\}$;
- $f(A, a) = \{\sigma, F\}$ e $f(A, b) = \{A\}$;
- da `F` non parte niente.

| Insieme | con `a` | con `b` | Accettante? |
|---|---|---|---|
| $\{\sigma\}$ | $\{A\}$ | $\{\sigma, F\}$ | no |
| $\{A\}$ | $\{\sigma, F\}$ | $\{A\}$ | no |
| $\{\sigma, F\}$ | $\{A\}$ | $\{\sigma, F\}$ | sì |

La casella di $\{\sigma, F\}$ con `a`: da $\sigma$ si va in $\{A\}$, da `F` nell'insieme vuoto; l'unione è $\{A\}$. Lo stato `F`, da solo, non aggiunge niente: sta lì solo per dire «se la stringa finisse adesso, sarebbe accettata».

```grafico
titolo: L'automa deterministico della grammatica con $\sigma$ e $A$. Lo stato $\{\sigma, F\}$ è accettante perché contiene `F`. Ogni `a` fa passare da uno stato «pari» a quello «dispari» $\{A\}$ e viceversa; le `b` non cambiano la parità
x: 0 10
y: 0.1 5
assi: no
griglia: no
cerchio: 1.9 2.6 0.8 | blu
testo: 1.9 2.6 | blu | "{σ}"
cerchio: 5 2.6 0.8 | blu
cerchio: 5 2.6 0.67 | blu
testo: 5 2.6 | blu | "{σ,F}"
cerchio: 8.1 2.6 0.8 | blu
testo: 8.1 2.6 | blu | "{A}"
freccia: 0.35 2.6 1.06 2.6 | accento
freccia: 2.7 2.6 4.16 2.6 | grigio
testo: 3.43 2.94 | grigio | "b"
freccia: 5.77 2.82 7.29 2.82 | grigio
testo: 6.53 3.16 | grigio | "a"
freccia: 7.33 2.38 5.81 2.38 | grigio
testo: 6.57 2.04 | grigio | "a"
arco: 5 3.64 0.36 -1.1 4.24 | grigio
freccia: 4.7 3.44 4.84 3.32 | grigio
testo: 5 4.3 | grigio | "b"
arco: 8.1 3.64 0.36 -1.1 4.24 | grigio
freccia: 7.8 3.44 7.94 3.32 | grigio
testo: 8.1 4.3 | grigio | "b"
segmento: 1.9 1.8 1.9 0.85 | grigio
segmento: 1.9 0.85 8.1 0.85 | grigio
freccia: 8.1 0.85 8.1 1.76 | grigio
testo: 5 0.5 | grigio | "a"
```

Di nuovo tre stati su otto possibili. L'automa accetta le stringhe non vuote con un numero pari di `a`, come la grammatica da cui è partito tutto: controllato fino a 10 simboli.

Il percorso completo, ora, è: grammatica regolare, poi automa non deterministico con la costruzione della lezione 31, poi automa deterministico con i sottoinsiemi.

::: prova Nell'automa deterministico qui sopra, in quale stato si finisce leggendo `bab`? È accettata?
$\{\sigma\}$, con `b` in $\{\sigma, F\}$, con `a` in $\{A\}$, con `b` in $\{A\}$. Non è accettante: rifiutata. La stringa ha una sola `a`.
:::

> [!RICORDA]
> - Uno stato senza frecce uscenti, come `F`, contribuisce con l'insieme vuoto.
> - Grammatica regolare → automa non deterministico → automa deterministico.

## L'insieme vuoto: lo stato pozzo

Quando da tutti gli stati di un insieme non parte nessuna freccia con il simbolo letto, l'insieme di arrivo è **vuoto**. Nella costruzione l'insieme vuoto è uno stato come gli altri: non è accettante, e da lì si resta lì, qualunque cosa arrivi. È un **pozzo**: ci cade la lettura che si è bloccata.

L'esempio è l'automa della simulazione d'esame, quello con gli stati da $q_0$ a $q_4$, dove da $q_0$ e da $q_1$ manca la freccia con l'etichetta 1. Visto come automa non deterministico, $f(q_0, 1)$ e $f(q_1, 1)$ sono vuoti, e tutti gli altri valori sono insiemi di un solo stato. La costruzione dei sottoinsiemi dà sei stati: i cinque di prima, ciascuno dentro le graffe, più l'insieme vuoto.

```grafico
titolo: L'automa della simulazione d'esame con lo stato pozzo, in rosa. Le due frecce che mancavano, da $q_0$ e da $q_1$ con il simbolo 1, ora vanno nel pozzo, da cui non si esce. Adesso da ogni stato parte una freccia per ogni simbolo
x: 0 10
y: 0.3 6.5
assi: no
griglia: no
cerchio: 1.35 2.6 0.5 | blu
testo: 1.35 2.6 | blu | "q0"
cerchio: 3.25 2.6 0.5 | blu
testo: 3.25 2.6 | blu | "q1"
cerchio: 5.15 2.6 0.5 | blu
testo: 5.15 2.6 | blu | "q2"
cerchio: 7.05 2.6 0.5 | blu
testo: 7.05 2.6 | blu | "q3"
cerchio: 8.95 2.6 0.5 | blu
cerchio: 8.95 2.6 0.37 | blu
testo: 8.95 2.6 | blu | "q4"
cerchio: 2.3 4.7 0.5 | rosa
testo: 2.3 4.7 | rosa | "∅"
freccia: 0.1 2.6 0.81 2.6 | accento
freccia: 1.85 2.6 2.71 2.6 | grigio
testo: 2.28 2.3 | grigio | "0"
freccia: 3.75 2.6 4.61 2.6 | grigio
testo: 4.18 2.94 | grigio | "0"
freccia: 5.61 2.8 6.55 2.8 | grigio
testo: 6.08 3.14 | grigio | "1"
freccia: 6.59 2.4 5.65 2.4 | grigio
testo: 6.12 2.06 | grigio | "0"
freccia: 7.55 2.6 8.41 2.6 | grigio
testo: 7.98 2.94 | grigio | "1"
freccia: 1.55 3.06 2.07 4.21 | grigio
testo: 1.53 3.76 | grigio | "1"
freccia: 3.05 3.06 2.53 4.21 | grigio
testo: 3.07 3.76 | grigio | "1"
arco: 5.15 3.34 0.36 -1.1 4.24 | grigio
freccia: 4.85 3.14 4.99 3.02 | grigio
testo: 5.15 4 | grigio | "0"
arco: 8.95 3.34 0.36 -1.1 4.24 | grigio
freccia: 8.65 3.14 8.79 3.02 | grigio
testo: 8.95 4 | grigio | "1"
arco: 2.3 5.44 0.36 -1.1 4.24 | grigio
freccia: 2 5.24 2.14 5.12 | grigio
testo: 2.3 6.1 | grigio | "0, 1"
segmento: 8.95 2.1 8.95 1.1 | grigio
segmento: 8.95 1.1 5.15 1.1 | grigio
freccia: 5.15 1.1 5.15 2.06 | grigio
testo: 7.05 0.75 | grigio | "0"
```

| Stato | con 0 | con 1 |
|---|---|---|
| $\{q_0\}$ | $\{q_1\}$ | $\emptyset$ |
| $\{q_1\}$ | $\{q_2\}$ | $\emptyset$ |
| $\{q_2\}$ | $\{q_2\}$ | $\{q_3\}$ |
| $\{q_3\}$ | $\{q_2\}$ | $\{q_4\}$ |
| $\{q_4\}$ | $\{q_2\}$ | $\{q_4\}$ |
| $\emptyset$ | $\emptyset$ | $\emptyset$ |

Adesso da ogni stato parte una freccia per ogni simbolo: è un automa deterministico nel senso pieno della [lezione 30](30_automi_linguaggi_grammatiche.html), e accetta le stesse stringhe. La stringa `011` finisce nel pozzo al secondo simbolo e ci resta.

È il modo in cui vanno letti i diagrammi con le frecce mancanti: come se ci fosse uno stato pozzo non disegnato.

::: prova Con l'automa completato, per quali stati passa la lettura di `0100`? È accettata?
$\{q_0\}$, $\{q_1\}$, poi con 1 nel pozzo $\emptyset$, e lì resta per i due 0 seguenti. Rifiutata.
:::

> [!RICORDA]
> - Insieme vuoto = stato pozzo: non accettante, senza uscita.
> - Aggiungendo il pozzo, un diagramma con frecce mancanti diventa un automa deterministico completo.

## Il teorema che chiude il giro

Con la costruzione dei sottoinsiemi, le tre descrizioni si raggiungono l'una dall'altra.

```grafico
titolo: Il giro completo. Da un automa deterministico si ricava una grammatica regolare (lezione 31); da una grammatica regolare un automa non deterministico (lezione 31); da un automa non deterministico uno deterministico, con i sottoinsiemi (questa lezione). Partendo da uno qualunque dei tre si arriva agli altri due senza cambiare linguaggio
x: 0 10
y: 0.3 6.4
assi: no
griglia: no
poligono: 2.1 4.9 7.9 4.9 7.9 6.0 2.1 6.0 | blu | pieno
testo: 5 5.45 | blu | "automa deterministico"
poligono: 0.1 1.0 4.75 1.0 4.75 2.1 0.1 2.1 | verde | pieno
testo: 2.42 1.55 | verde | "grammatica regolare"
poligono: 5.35 1.0 9.9 1.0 9.9 2.1 5.35 2.1 | ambra | pieno
testo: 7.62 1.55 | ambra | "non deterministico"
freccia: 3.9 4.85 2.6 2.15 | verde
testo: 1.7 3.5 | verde | "produzioni"
freccia: 4.8 1.55 5.3 1.55 | ambra
testo: 5 0.6 | ambra | "si aggiunge F"
freccia: 7.3 2.15 6.1 4.85 | blu
testo: 8.3 3.5 | blu | "sottoinsiemi"
```

> [!TEOREMA] Linguaggi regolari e automi (libro, §12.5, domanda di ripasso 2)
> Un linguaggio $L$ è regolare se e solo se esiste un automa a stati finiti che accetta esattamente le stringhe di $L$.

**Come si legge.** «Regolare» era definito con le grammatiche: esiste una grammatica regolare che genera $L$. Il teorema dice che è lo stesso che avere un automa. Le due direzioni:

- se $L$ è regolare, ha una grammatica regolare; la lezione 31 ne ricava un automa non deterministico, e i sottoinsiemi ne ricavano uno deterministico;
- se un automa accetta $L$, la lezione 31 ne ricava una grammatica regolare che genera $L$.

E l'automa del teorema può essere, a scelta, deterministico o non deterministico: i due tipi accettano gli stessi linguaggi. È la frase del diario: equivalenza tra grammatiche regolari, automi deterministici e automi non deterministici.

Una conseguenza pratica: per mostrare che un linguaggio è regolare si sceglie la descrizione più comoda. Per «le stringhe che finiscono con `ab`» l'automa non deterministico a tre stati si scrive in un attimo; per «un numero pari di `a`» è più comodo quello deterministico.

Un'altra, che compare negli esercizi del libro: se $L$ è regolare, lo è anche il suo **complemento**, le stringhe che non stanno in $L$. Si prende un automa deterministico completo per $L$ e si scambiano stati accettanti e non accettanti. Con un automa non deterministico lo scambio non funzionerebbe: per questo serve prima renderlo deterministico.

> [!APPROFONDIMENTO] Un linguaggio che non è regolare: tante a seguite da altrettante b
> Non è nel diario della lezione: serve a capire che cosa un automa a stati finiti **non** può fare.
>
> Il linguaggio delle stringhe $a^n b^n$, cioè `ab`, `aabb`, `aaabbb`…, ha una grammatica libera dal contesto: $S \to aSb$, $S \to ab$. Non ne ha una regolare. L'idea: per controllare che le `b` siano tante quante le `a`, bisogna **ricordare quante `a` sono passate**, e quel numero può essere grande quanto si vuole. Un automa ha un numero fisso di stati, quindi una memoria limitata.
>
> Più precisamente, supponiamo che un automa deterministico con $k$ stati accetti quel linguaggio. Leggendo $k$ volte `a`, l'automa attraversa $k + 1$ stati: per il principio dei piccioni, due coincidono. In mezzo c'è un ciclo, fatto di un certo numero $j$ di `a`, con $j$ almeno 1. Allora la stringa con $k$ volte `a` e $k$ volte `b` e quella con $k + j$ volte `a` e $k$ volte `b` portano l'automa nello stesso stato finale: basta fare un giro in più nel ciclo. La prima deve essere accettata, la seconda no: contraddizione.
>
> La risposta ufficiale all'esercizio 25 del §12.5 usa lo stesso argomento, «come nell'esempio 12.5.6», per un altro linguaggio.

::: prova Il linguaggio delle stringhe su $\{a, b\}$ che **non** finiscono con `ab` è regolare? Come si ottiene un automa che lo accetta?
Sì. Si prende l'automa deterministico con gli stati $\{0\}$, $\{0, 1\}$, $\{0, 2\}$ e si scambiano accettanti e non accettanti: diventano accettanti $\{0\}$ e $\{0, 1\}$.
:::

> [!RICORDA]
> - $L$ è regolare esattamente quando esiste un automa a stati finiti che lo accetta.
> - Deterministici e non deterministici accettano gli stessi linguaggi.
> - Il complemento di un linguaggio regolare è regolare.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $\mathcal{P}(S)$ | «parti di esse» | l'insieme dei sottoinsiemi di $S$: gli stati del nuovo automa | 8 elementi se $S$ ne ha 3 |
| $\{\sigma\}$ | «l'insieme con sigma» | lo stato iniziale del nuovo automa | $\{0\}$ |
| $f'(X, x)$ | «effe primo di x grande, x» | l'unione degli arrivi da tutti gli stati di $X$ | $f'(\{0, 1\}, b) = \{0, 2\}$ |
| $\emptyset$ | «insieme vuoto» | lo stato pozzo | $f'(\{q_0\}, 1) = \emptyset$ |
| $2^n$ | «due alla enne» | quanti sottoinsiemi ha un insieme di $n$ elementi | 32 per 5 stati |
| $a^n b^n$ | «a alla enne, b alla enne» | $n$ volte `a`, poi $n$ volte `b` | `aaabbb` |

## Verso l'esame

Nella simulazione d'esame 2 del 2023/24 la domanda sull'automa ha tre voci che riguardano questa lezione. Non chiedono di fare la costruzione: chiedono di sapere che cosa lega automi, macchine a stati finiti e tipi di linguaggio.

### Una domanda d'esame, letta insieme

*Simulazione d'esame 2 del 2023/24.* «Considera l'automa in Figura. […] Il linguaggio accettato dall'automa in Figura è un linguaggio context-sensitive? L'automa a stati finiti sopra disegnato è equivalente ad una macchina a stati finiti? Il linguaggio accettato dall'automa in Figura descrive un linguaggio regolare?» L'automa è quello con gli stati da $q_0$ a $q_4$.

**È un linguaggio regolare?** **Sì.** È accettato da un automa a stati finiti, e il teorema di questa lezione dice che allora è regolare. Vale per qualunque automa a stati finiti, senza guardare com'è fatto. Chi vuole la grammatica la trova nella [lezione 31](31_grammatiche_regolari_automi_non_deterministici.html).

**È un linguaggio context-sensitive?** **Sì.** I tipi stanno uno dentro l'altro: una grammatica regolare è anche libera dal contesto, e quindi il linguaggio è anche libero dal contesto e dipendente dal contesto. La domanda controlla che «regolare» non venga letto come «solo regolare».

Un dettaglio per chi vuole essere preciso: nella definizione di grammatica dipendente dal contesto il lato destro non può essere vuoto, mentre la grammatica ricavata dall'automa contiene $q_4 \to \lambda$. Si sistema togliendo quella produzione e aggiungendo $q_3 \to 1$ e $q_4 \to 1$: il linguaggio generato è lo stesso, perché questo linguaggio non contiene la stringa vuota.

**È equivalente a una macchina a stati finiti?** Nella copia svolta che ho la risposta segnata, dopo una correzione, è **sì**. Un automa a stati finiti è un tipo particolare di macchina a stati finiti: quella che emette 1 sulle frecce che entrano in uno stato accettante e 0 sulle altre, come nella lezione 30. Per l'automa del disegno, dopo aver aggiunto lo stato pozzo, la macchina c'è. Il verso opposto è falso: la macchina con quattro stati della [lezione 29](29_circuiti_sequenziali_macchine_stati_finiti.html) non è un automa.

> [!METODO] Le domande sul tipo
> 1. C'è un automa a stati finiti che accetta il linguaggio, deterministico o no? Allora il linguaggio è **regolare**.
> 2. Regolare vuol dire anche **libero dal contesto** e **dipendente dal contesto**.
> 3. Non vale il contrario: un linguaggio libero dal contesto può non essere regolare.
> 4. Ogni automa è una macchina a stati finiti; non ogni macchina a stati finiti è un automa.
> 5. Un diagramma con frecce mancanti si legge con uno stato pozzo.

### Errori da evitare

- Nella costruzione, dimenticare di aggiungere la riga di un insieme appena comparso.
- Dichiarare accettante solo l'insieme che contiene **soltanto** stati accettanti: ne basta uno.
- Dimenticare lo stato pozzo, o renderlo accettante.
- Scrivere tutte le $2^n$ righe quando ne bastano poche.
- Rispondere «no» a «è context-sensitive?» perché il linguaggio è regolare.
- Scambiare accettanti e non accettanti in un automa non deterministico per avere il complemento.

## Quiz

```quiz
D: Nella costruzione dei sottoinsiemi, qual è lo stato iniziale dell'automa deterministico?
+ $\{\sigma\}$, l'insieme che contiene solo lo stato iniziale
- $\sigma$
- l'insieme di tutti gli stati
- l'insieme vuoto
- l'insieme degli stati accettanti
= All'inizio l'automa non deterministico può trovarsi solo nel suo stato iniziale. La più insidiosa è $\sigma$: è lo stesso stato, ma nel nuovo automa gli stati sono insiemi, e quello giusto è l'insieme $\{\sigma\}$.

D: Un automa non deterministico ha 5 stati. Quanti stati ha, al massimo, l'automa deterministico della costruzione dei sottoinsiemi?
N: 32
= Tanti quanti i sottoinsiemi di un insieme di 5 elementi: $2^5$.

D: Nell'automa non deterministico con gli stati `0`, `1`, `2`, dove $f(0, a) = \{0, 1\}$, $f(0, b) = \{0\}$ e $f(1, b) = \{2\}$, quanto vale $f'(\{0, 1\}, b)$?
+ $\{0, 2\}$
- $\{2\}$
- $\{0\}$
- $\{0, 1, 2\}$
- $\emptyset$
= Da `0` con `b` si va in `0`, da `1` con `b` si va in `2`: l'unione è $\{0, 2\}$. La più insidiosa è $\{2\}$: tiene conto solo dello stato `1`, e dimentica che anche da `0` si continua.

D: Quando un insieme di stati è accettante nell'automa deterministico costruito?
+ quando contiene almeno uno stato accettante dell'automa di partenza
- quando contiene solo stati accettanti
- quando contiene lo stato iniziale
- quando non è vuoto
- quando contiene tutti gli stati
= A un automa non deterministico basta un percorso buono, quindi basta uno stato accettante tra quelli possibili. La più insidiosa è «quando contiene solo stati accettanti»: con quella regola $\{0, 2\}$ non sarebbe accettante, e la stringa `ab` verrebbe rifiutata.

D: Che cosa rappresenta l'insieme vuoto, come stato dell'automa deterministico?
+ uno stato pozzo: tutti i tentativi si sono bloccati, e la stringa sarà rifiutata comunque continui
- lo stato iniziale
- uno stato accettante per la stringa vuota
- un errore nella costruzione
- lo stato in cui la stringa è finita
= Dall'insieme vuoto si va nell'insieme vuoto con ogni simbolo, e non è accettante. La più insidiosa è «un errore nella costruzione»: non è un errore, è uno stato a tutti gli effetti, quello che rende completo l'automa.

D: (Simulazione d'esame 2 del 2023/24.) Il linguaggio accettato dall'automa con gli stati da $q_0$ a $q_4$ è un linguaggio regolare?
+ sì: ogni linguaggio accettato da un automa a stati finiti è regolare
- no: l'automa ha delle frecce mancanti
- no: l'automa ha più di due stati
- sì, ma solo perché ha un unico stato accettante
- dipende dalla stringa in ingresso
= È il teorema della lezione: regolare equivale ad «accettato da un automa a stati finiti». La più insidiosa è «no: l'automa ha delle frecce mancanti»: le frecce mancanti si leggono con uno stato pozzo, e l'automa resta un automa a stati finiti.

D: (Simulazione d'esame 2 del 2023/24.) Lo stesso linguaggio è un linguaggio context-sensitive?
+ sì: un linguaggio regolare è anche libero dal contesto e dipendente dal contesto
- no: è regolare, e i tre tipi si escludono a vicenda
- no: per essere context-sensitive servono produzioni con più simboli a sinistra
- sì, ma non è regolare
- non si può dire senza conoscere una grammatica
= I tre tipi sono uno dentro l'altro. La più insidiosa è «no: è regolare, e i tre tipi si escludono a vicenda»: è l'idea che la domanda vuole smontare.

D: Perché, per ottenere il complemento di un linguaggio regolare, si parte da un automa deterministico completo?
+ perché scambiando accettanti e non accettanti in un automa non deterministico non si ottiene, in generale, il complemento
- perché gli automi non deterministici non hanno stati accettanti
- perché un automa non deterministico non accetta un linguaggio regolare
- perché il complemento di un linguaggio regolare non è regolare
- non serve: va bene qualunque automa
= In un automa non deterministico una stringa può avere un percorso buono e uno cattivo: dopo lo scambio avrebbe ancora un percorso buono, e resterebbe accettata. La più insidiosa è «non serve: va bene qualunque automa», per lo stesso motivo.
```

## Esercizi

::: esercizio base Riscaldamento: una casella
Nell'automa non deterministico della grammatica con $\sigma$ e $A$, calcola $f'(\{\sigma, F\}, b)$ e $f'(\{A\}, a)$.
::: soluzione
Da $\sigma$ con `b` si va in $\{\sigma, F\}$, da `F` in niente: $f'(\{\sigma, F\}, b) = \{\sigma, F\}$. Da $A$ con `a` si va in $\{\sigma, F\}$: $f'(\{A\}, a) = \{\sigma, F\}$.
:::

::: esercizio base Riscaldamento: quanti sottoinsiemi
Un automa non deterministico ha gli stati `0`, `1`, `2`. Elenca tutti gli stati dell'automa deterministico della costruzione, prima di togliere quelli non raggiungibili.
::: soluzione
Sono 8: $\emptyset$, $\{0\}$, $\{1\}$, $\{2\}$, $\{0, 1\}$, $\{0, 2\}$, $\{1, 2\}$, $\{0, 1, 2\}$.
:::

::: esercizio medio La costruzione da capo
L'automa non deterministico ha stati `0`, `1`, `2`, iniziale `0`, accettante `2`. Da `0`: con `a` in $\{0\}$, con `b` in $\{0, 1\}$. Da `1`: con `b` in $\{2\}$. Tutto il resto è vuoto. Costruisci l'automa deterministico. Che linguaggio accetta?
::: soluzione
| Insieme | con `a` | con `b` | Accettante? |
|---|---|---|---|
| $\{0\}$ | $\{0\}$ | $\{0, 1\}$ | no |
| $\{0, 1\}$ | $\{0\}$ | $\{0, 1, 2\}$ | no |
| $\{0, 1, 2\}$ | $\{0\}$ | $\{0, 1, 2\}$ | sì |

Tre stati raggiungibili. Accetta le stringhe che finiscono con `bb`.
:::

::: esercizio medio Completare un diagramma
Un automa su $\{a, b\}$ ha due stati: `X`, iniziale, e `Y`, accettante. Le frecce sono: `a` da `X` a `Y`, `b` da `Y` a `Y`. Aggiungi lo stato pozzo e scrivi la tabella completa. Che linguaggio accetta?
::: soluzione
| Stato | con `a` | con `b` |
|---|---|---|
| `X` | `Y` | pozzo |
| `Y` | pozzo | `Y` |
| pozzo | pozzo | pozzo |

Accetta le stringhe fatte da una `a` seguita da un numero qualsiasi di `b`: `a`, `ab`, `abb`…
:::

::: esercizio esame Come nella simulazione
«Un automa a stati finiti accetta le stringhe su $\{0, 1\}$ che contengono almeno un 1. Il linguaggio accettato è regolare? È libero dal contesto? Il complemento, cioè le stringhe senza nessun 1, è regolare?»
::: soluzione
Regolare: sì, perché è accettato da un automa a stati finiti. Libero dal contesto: sì, ogni linguaggio regolare lo è. Il complemento: sì, basta scambiare accettanti e non accettanti nell'automa deterministico con due stati, «nessun 1 finora» e «almeno un 1».
:::

::: esercizio difficile Dalla grammatica all'automa deterministico
Parti dalla grammatica regolare $S \to aS$, $S \to bS$, $S \to aB$, $B \to b$. Costruisci l'automa non deterministico, poi quello deterministico, e infine scrivi la grammatica regolare dell'automa deterministico.
::: soluzione
Automa non deterministico: stati $S$, $B$, `F`; $f(S, a) = \{S, B\}$, $f(S, b) = \{S\}$, $f(B, b) = \{F\}$; accettante `F`. Deterministico: da $\{S\}$ con `a` in $\{S, B\}$, con `b` in $\{S\}$; da $\{S, B\}$ con `a` in $\{S, B\}$, con `b` in $\{S, F\}$; da $\{S, F\}$ con `a` in $\{S, B\}$, con `b` in $\{S\}$; accettante $\{S, F\}$. Chiamando $X$, $Y$, $Z$ i tre stati, la grammatica è: $X \to aY$, $X \to bX$, $Y \to aY$, $Y \to bZ$, $Z \to aY$, $Z \to bX$, $Z \to \lambda$. Genera le stringhe che finiscono con `ab`, come quella di partenza: controllato fino a 9 simboli. Le due grammatiche sono diverse e generano lo stesso linguaggio.
:::

## Domande di ripasso

::: domanda Come si costruisce un automa deterministico equivalente a un automa non deterministico?
Gli stati sono i sottoinsiemi dell'insieme degli stati, lo stato iniziale è l'insieme con il solo stato iniziale, sono accettanti i sottoinsiemi che contengono almeno uno stato accettante, e da un insieme con un simbolo si va nell'unione degli arrivi da tutti i suoi stati; dall'insieme vuoto si resta nell'insieme vuoto.
:::

::: domanda Quando un linguaggio è regolare, secondo il teorema di questa lezione?
Quando esiste un automa a stati finiti che accetta esattamente le sue stringhe; e viceversa.
:::

::: domanda Perché automi deterministici e non deterministici accettano gli stessi linguaggi?
Un automa deterministico è un caso particolare di automa non deterministico; e da ogni automa non deterministico la costruzione dei sottoinsiemi ricava un automa deterministico equivalente.
:::

::: domanda Che cos'è lo stato pozzo?
L'insieme vuoto visto come stato: non è accettante e ogni simbolo lo lascia dov'è. Ci finiscono le letture per cui manca una freccia.
:::

## Glossario

```glossario
Costruzione dei sottoinsiemi | Metodo che da un automa non deterministico ricava un automa deterministico equivalente, i cui stati sono insiemi di stati.
Stato raggiungibile | Stato in cui si può arrivare dallo stato iniziale leggendo qualche stringa.
Stato pozzo | Stato non accettante da cui non si esce: nella costruzione è l'insieme vuoto.
Automa completo | Automa deterministico in cui da ogni stato parte una freccia per ogni simbolo.
Linguaggio regolare | Linguaggio generato da una grammatica regolare, o, che è lo stesso, accettato da un automa a stati finiti.
Complemento di un linguaggio | L'insieme delle stringhe sullo stesso alfabeto che non stanno nel linguaggio.
```

## Checklist

```checklist
- So calcolare l'insieme di arrivo da un insieme di stati con un simbolo.
- So costruire la tabella dei sottoinsiemi raggiungibili e fermarmi al momento giusto.
- So dire quali insiemi sono accettanti.
- So aggiungere lo stato pozzo a un diagramma con frecce mancanti.
- So enunciare il teorema che lega linguaggi regolari e automi.
- So spiegare perché grammatiche regolari, automi deterministici e non deterministici si equivalgono.
- So rispondere alle domande d'esame sul tipo di linguaggio di un automa.
```

## Fonti

- Diario delle lezioni del canale B, lezione 33 del docente: «Sezione 12.5 Equivalenza tra Grammatiche Regolari, Automi deterministici e Automi non-deterministici sempre a stati finiti».
- R. Johnsonbaugh, *Discrete Mathematics*, nella seconda parte del libro del corso (Pearson, 2026), §12.5. Il libro non l'ho: la costruzione e il teorema sono quelli delle risposte ufficiali alle domande di ripasso 1 e 2 del §12.5, nell'appendice pubblicata sul Moodle del canale A; da lì viene anche il rimando all'esempio 12.5.6 nel riquadro di approfondimento.
- Simulazione d'esame 2 del 2023/24, dalla copia svolta a mano di uno studente: le tre voci sul tipo di linguaggio e le risposte segnate.
