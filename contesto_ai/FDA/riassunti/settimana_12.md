---
corso: FDA
lezione: S12
tipo: riassunto
titolo: "Settimana 12: automi non deterministici, linguaggi regolari, principio del minimo"
data: 2026-12-18
docenti: Stefano Berardi
derivazioni: si
sopratitolo: Riassunto settimanale · Fondamenti dell'Informatica · Canale B · 14/12 – 18/12/2026
descrizione: >-
  Riassunto della settimana 12 di Fondamenti dell'Informatica: da automa a grammatica regolare e ritorno, automi
  non deterministici, costruzione dei sottoinsiemi, linguaggi regolari, principio del minimo, quoziente e resto,
  ripasso di induzione e invarianti, con le voci delle simulazioni d'esame.
lede: >-
  Tre lezioni: le prime due chiudono il capitolo sugli automi mostrando che grammatiche regolari, automi
  deterministici e automi non deterministici descrivono gli stessi linguaggi; la terza aggiunge il principio del
  minimo e ripassa induzione e invarianti, che all'esame hanno una domanda fissa.
materiale: libro
scheda:
  Lezioni: "[31](31_grammatiche_regolari_automi_non_deterministici.html) lun 14/12 · [32](32_automi_deterministici_non_deterministici.html) gio 17/12 · [33](33_principio_minimo_ripasso_induzione_invarianti.html) ven 18/12"
  Libro: Johnsonbaugh, Brookshear, Brylow, parte 2, §12.4–12.5 e §2.5
  Tempo di ripasso: 45 minuti
fonte: >-
  Gli appunti delle lezioni 31, 32 e 33 di Fondamenti dell'Informatica, scritti sul diario del docente e sulle
  risposte ufficiali alle domande di ripasso del libro; simulazione d'esame 2 del 2023/24
appunti_html: appunti/FDA/riassunto_settimana_12.html
genera_html: true
---

## In breve

- Da un automa si ricava una **grammatica regolare** che genera le stesse stringhe: una produzione per ogni freccia, più una per ogni stato accettante.
- Nel verso opposto esce un automa **non deterministico**: da uno stato possono partire più frecce con lo stesso simbolo, o nessuna. Accetta una stringa se **almeno un percorso** la legge tutta e finisce in uno stato accettante.
- Ogni automa non deterministico ha un automa deterministico equivalente, i cui stati sono **insiemi di stati** del primo: è la costruzione dei sottoinsiemi.
- Quindi grammatiche regolari, automi deterministici e automi non deterministici descrivono la stessa famiglia: i **linguaggi regolari**.
- **Principio del minimo**: ogni insieme non vuoto di interi non negativi ha un elemento più piccolo. Con questo si dimostra che quoziente e resto esistono.
- Un **invariante di ciclo** è vero prima del ciclo e dopo ogni giro: la condizione del ciclo e il risultato finale non lo sono.

> [!NOTA] Le lezioni della settimana
> Nel canale B: lunedì 14/12 la lezione 31, giovedì 17/12 la 32, venerdì 18/12 la 33, l'ultima prima delle vacanze (lezioni 32, 33 e 34 del docente). Le ho scritte prima che si svolgessero, sul diario pubblicato in anticipo. Il libro Pearson non ce l'ho: costruzioni e definizioni vengono dalle risposte ufficiali alle domande di ripasso.

## 31 · Grammatiche regolari e automi non deterministici (lun 14/12)

Un automa e una grammatica regolare sono due modi di scrivere la stessa cosa, e si passa dall'uno all'altra con una regola meccanica.

**Da automa a grammatica.** Gli stati diventano i non terminali, e lo stato iniziale è il simbolo di partenza.

| Nell'automa | Nella grammatica |
|---|---|
| una freccia con il simbolo `x` dallo stato $S$ allo stato $S'$ | la produzione $S \to xS'$ |
| uno stato accettante $S$ | la produzione $S \to \lambda$ |

Una derivazione ricalca un percorso: a ogni passo si scrive un simbolo e si cambia stato, e ci si può fermare solo in uno stato accettante.

**Da grammatica ad automa.** Qui c'è un intoppo. Se la grammatica ha $S \to aS$ e $S \to aB$, dallo stato $S$ partono **due** frecce con `a`. E se per un simbolo non c'è nessuna produzione, la freccia manca. Un automa così si chiama **non deterministico**: per ogni stato e simbolo la funzione di stato successivo dà un **insieme** di stati, che può essere vuoto.

**Quando accetta.** Un automa non deterministico accetta una stringa se **esiste** un percorso che la legge tutta e finisce in uno stato accettante. Per deciderlo non si provano i percorsi uno per uno: si tiene, simbolo dopo simbolo, l'insieme degli stati in cui ci si potrebbe trovare.

L'automa con tre stati che accetta le stringhe che finiscono con `ab`: da `0` con `a` si va in `0` oppure in `1`, da `0` con `b` si resta in `0`, da `1` con `b` si va in `2`, che è accettante. Sulla stringa `aab`:

| Letto finora | niente | `a` | `aa` | `aab` |
|---|---|---|---|---|
| Stati possibili | 0 | 0, 1 | 0, 1 | 0, 2 |

Alla fine tra gli stati possibili c'è `2`: la stringa è accettata.

**La produzione che finisce senza non terminale.** Una produzione come $B \to b$ non dice in che stato andare. Si aggiunge uno stato nuovo `F`, accettante, e la freccia `b` da $B$ va lì.

::: prova Lo stesso automa legge `aba`. Quali sono gli stati possibili alla fine? La stringa è accettata?
Dopo `a`: 0 e 1. Dopo `ab`: 0 e 2. Dopo `aba`: da 0 si va in 0 e 1, da 2 non parte niente. Restano 0 e 1: nessuno è accettante, la stringa non è accettata.
:::

> [!RICORDA]
> - Freccia `x` da $S$ a $S'$: produzione $S \to xS'$. Stato accettante: $S \to \lambda$.
> - Non deterministico: più frecce uguali da uno stato, o nessuna.
> - Accetta se almeno un percorso arriva in uno stato accettante: si seguono gli insiemi di stati possibili.

## 32 · Da non deterministico a deterministico (gio 17/12)

Gli insiemi di stati possibili della tabella di prima sono gli stati di un altro automa, che è deterministico.

**La costruzione dei sottoinsiemi.**

1. Lo stato iniziale è l'insieme con il solo stato iniziale.
2. Da un insieme, leggendo un simbolo, si va nell'insieme di tutti gli stati raggiungibili da qualcuno dei suoi.
3. Un insieme è accettante se contiene **almeno uno** stato accettante.
4. Si aggiunge una riga per ogni insieme nuovo che compare, finché non ne compaiono più.

Per l'automa delle stringhe che finiscono con `ab`:

| Insieme | con `a` | con `b` | Accettante? |
|---|---|---|---|
| $\{0\}$ | $\{0, 1\}$ | $\{0\}$ | no |
| $\{0, 1\}$ | $\{0, 1\}$ | $\{0, 2\}$ | no |
| $\{0, 2\}$ | $\{0, 1\}$ | $\{0\}$ | sì |

Con tre stati gli insiemi possibili sarebbero otto, ma ne servono tre: solo quelli **raggiungibili** dallo stato iniziale.

**L'insieme vuoto** compare quando da nessuno stato dell'insieme parte la freccia giusta. È uno stato come gli altri: non è accettante, e ogni simbolo lo riporta su se stesso. Si chiama stato pozzo.

**Il teorema.** Un linguaggio è **regolare** esattamente quando c'è un automa a stati finiti che lo accetta. Non importa se l'automa è deterministico o no: dall'uno si passa all'altro.

I tipi di linguaggio stanno uno dentro l'altro.

```grafico
titolo: I tre tipi di linguaggio, uno dentro l'altro. Un linguaggio regolare è anche libero dal contesto e dipendente dal contesto; il contrario non vale
x: 0 12
y: 0 7
assi: no
griglia: no
proporzioni: libere
poligono: 0.3 0.3 11.7 0.3 11.7 6.7 0.3 6.7 | grigio
poligono: 1.3 0.8 10.7 0.8 10.7 5.2 1.3 5.2 | blu
poligono: 2.3 1.3 9.7 1.3 9.7 3.7 2.3 3.7 | verde | tenue
testo: 6 5.95 | grigio | "dipendenti dal contesto"
testo: 6 4.45 | blu | "liberi dal contesto"
testo: 6 2.5 | verde | "regolari"
```

::: prova Nella tabella, in quale insieme porta la stringa `abab` partendo da $\{0\}$? È accettata?
$\{0\}$, poi con `a` in $\{0, 1\}$, con `b` in $\{0, 2\}$, con `a` in $\{0, 1\}$, con `b` in $\{0, 2\}$. È accettante: la stringa finisce con `ab`.
:::

> [!RICORDA]
> - Stati del deterministico: insiemi di stati. Accettante se ne contiene almeno uno accettante.
> - Si scrivono solo gli insiemi raggiungibili.
> - Regolare vuol dire accettato da un automa a stati finiti, e anche generato da una grammatica regolare.
> - Regolare è anche libero dal contesto e dipendente dal contesto.

## 33 · Principio del minimo, induzione e invarianti (ven 18/12)

L'ultima lezione prima delle vacanze aggiunge un principio e ripassa due argomenti di novembre.

**Il principio del minimo.** Ogni insieme non vuoto di interi non negativi ha un elemento più piccolo di tutti gli altri. Non vale dappertutto: gli interi con il segno scendono senza fermarsi, e nemmeno le frazioni positive hanno un minimo, perché ogni frazione ha la sua metà.

**Quoziente e resto.** Prendi un intero $n$ e un intero positivo $d$. Esistono, e sono unici, un quoziente $q$ e un resto $r$ con $n = dq + r$. Il resto sta tra 0 e $d - 1$. Il resto è il minimo dei numeri non negativi che si ottengono togliendo $d$ più volte: per 23 e 5 la lista è 23, 18, 13, 8, 3, e il minimo è 3.

**Il minimo controesempio.** Per dimostrare che una proprietà vale per tutti i naturali si suppone che fallisca per qualcuno, e si prende **il più piccolo** per cui fallisce. Poi si arriva a una contraddizione, usando il fatto che per i numeri più piccoli vale. È l'induzione forte letta al contrario.

**Ripasso: induzione.** Tre mosse: caso base, ipotesi per $n$, passo a $n + 1$. Si usa l'induzione **forte** quando il passo ha bisogno di un caso più indietro di quello subito prima; allora servono tanti casi base quanti i passi indietro.

**Ripasso: invarianti.** Un invariante di ciclo è un'affermazione vera prima del ciclo e dopo ogni giro. Per il programma della simulazione d'esame 2, con `i=1`, `s=0`, il ciclo `while(i < n){ s=s+i; i++ }` e poi `s=s+i`, con $n = 4$:

| Giri fatti | `i` | `s` |
|---|---|---|
| 0 | 1 | 0 |
| 1 | 2 | 1 |
| 2 | 3 | 3 |
| 3 | 4 | 6 |

Sono invarianti `i>=1` e `s==1+...+(i-1)`. Non lo sono `i<n`, falsa dopo l'ultimo giro, e `s==1+...+i`, falsa già prima del primo.

::: prova Nella tabella, l'affermazione `s < i * i` è vera in tutte le righe? Basta per dire che è un invariante?
È vera nelle quattro righe: 0 è minore di 1, 1 di 4, 3 di 9, 6 di 16. Ma la tabella è per un solo valore di `n`: per dirlo invariante bisogna ragionare sul corpo del ciclo, per ogni `n`.
:::

> [!RICORDA]
> - Principio del minimo: solo per insiemi non vuoti di interi non negativi.
> - Quoziente e resto: $n = dq + r$ con il resto da 0 a $d - 1$.
> - Invariante: vero dopo 0 giri, dopo ogni giro e all'uscita. La condizione del ciclo non lo è.

## Verso l'esame

- Sugli automi le simulazioni del 2023/24 non chiedono di fare le costruzioni: chiedono di che **tipo** è il linguaggio di un automa. Regolare, e quindi anche libero dal contesto e dipendente dal contesto.
- **«Seleziona gli invarianti»** è una domanda fissa: tabella con un valore piccolo, controllo sulla riga «0 giri» e sull'ultima.
- Una voce di teoria sull'**induzione forte** c'è nella simulazione 1. Il principio del minimo, nelle simulazioni che ho, non compare.
- Le lezioni riprendono l'8 gennaio con il ripasso sulle relazioni e l'11 gennaio con la simulazione d'esame.

## Domande di ripasso

::: domanda Come si ricava una grammatica regolare da un automa?
Una produzione $S \to xS'$ per ogni freccia `x` da $S$ a $S'$, e $S \to \lambda$ per ogni stato accettante $S$.
:::

::: domanda Quando un automa non deterministico accetta una stringa?
Quando esiste almeno un percorso che la legge tutta e finisce in uno stato accettante.
:::

::: domanda Quali sono gli stati dell'automa deterministico nella costruzione dei sottoinsiemi?
Gli insiemi di stati dell'automa non deterministico raggiungibili dall'insieme iniziale. Sono accettanti quelli che contengono almeno uno stato accettante.
:::

::: domanda Quando un linguaggio è regolare?
Quando esiste un automa a stati finiti che lo accetta, o una grammatica regolare che lo genera.
:::

::: domanda Per quali insiemi vale il principio del minimo?
Per gli insiemi non vuoti di interi non negativi.
:::

::: domanda Perché la condizione del ciclo non è un invariante?
Perché dopo l'ultimo giro è falsa: è per questo che il ciclo si ferma.
:::

## Quiz d'esame

Le prime due domande usano voci vere della simulazione d'esame 2 del 2023/24, diverse da quelle dei quiz delle lezioni. Le altre sei sono sul modello: nelle simulazioni che ho, su questi argomenti non ci sono altre domande. Le risposte sono ricontrollate con un programma.

```quiz
D: Simulazione d'esame 2 del 2023/24, «seleziona gli invarianti». Nel programma con `i=1`, `s=0`, il ciclo `while(i < n){ s=s+i; i++ }` e poi `s=s+i`, l'affermazione `s==1+...+n` è un invariante del ciclo?
+ no: diventa vera solo dopo l'istruzione che segue il ciclo
- sì: è il risultato del programma
- sì, ma solo dopo il primo giro
- no: è falsa anche quando il programma è finito
- sì: `s` cresce a ogni giro fino a quel valore
= Con `n` uguale a 4, prima del primo giro `s` vale 0 e la somma vale 10. La più insidiosa è «sì: è il risultato del programma»: il risultato è vero alla fine, un invariante deve essere vero dopo ogni numero di giri.

D: Simulazione d'esame 2 del 2023/24, stessa domanda. L'affermazione `i==n` è un invariante del ciclo?
+ no: con `n` uguale a 4, prima del primo giro `i` vale 1
- sì: all'uscita dal ciclo `i` vale `n`
- sì: `i` cresce di uno a ogni giro
- no: `i` supera `n` durante il ciclo
- sì, ma solo se `n` è positivo
= Un invariante deve valere anche dopo zero giri, per ogni `n`. La più insidiosa è «sì: all'uscita dal ciclo `i` vale `n`»: per `n` da 1 in su è vero, ma è quello che succede alla fine, non a ogni giro. `i` non supera mai `n`.

D: (Sul modello.) L'automa non deterministico ha gli stati `0`, `1`, `2`, con $f(0, a) = \{0, 1\}$, $f(0, b) = \{0\}$, $f(1, b) = \{2\}$ e nessun'altra freccia. Lo stato iniziale è `0`, quello accettante è `2`. Quanti stati raggiungibili ha l'automa deterministico della costruzione dei sottoinsiemi?
+ 3
- 8
- 2
- 4
- 7
= Sono $\{0\}$, $\{0, 1\}$ e $\{0, 2\}$: da questi tre non si esce. La più insidiosa è 8, il numero di tutti i sottoinsiemi di tre stati: sono il massimo possibile, ma si scrivono solo quelli raggiungibili.

D: (Sul modello.) Nello stesso automa, quanto vale $f'(\{0, 2\}, a)$ nell'automa deterministico?
+ $\{0, 1\}$
- $\{0\}$
- $\{1\}$
- l'insieme vuoto
- $\{0, 1, 2\}$
= Da `0` con `a` si va in `0` e in `1`; da `2` non parte niente. L'unione è $\{0, 1\}$. La più insidiosa è l'insieme vuoto: uno stato senza frecce non svuota l'insieme, semplicemente non aggiunge niente.

D: (Sul modello.) Nello stesso automa deterministico, quali insiemi sono accettanti?
+ solo $\{0, 2\}$
- $\{0, 1\}$ e $\{0, 2\}$
- nessuno, perché l'insieme $\{2\}$ non è raggiungibile
- solo $\{0\}$
- tutti e tre
= È accettante un insieme che contiene almeno uno stato accettante, e `2` sta solo in $\{0, 2\}$. La più insidiosa è «nessuno»: non serve che l'insieme sia fatto solo di stati accettanti.

D: (Sul modello.) L'automa deterministico appena costruito ha tre stati, uno accettante, e per ogni stato una freccia `a` e una freccia `b`. Quante produzioni ha la grammatica regolare che se ne ricava?
N: 7
= Una produzione per ogni freccia, e le frecce sono 6; più una produzione verso λ per lo stato accettante.

D: (Sul modello.) Quale di questi insiemi NON ha un elemento minimo?
+ gli interi minori di 10
- i numeri naturali pari
- i numeri naturali maggiori di 1000
- i resti possibili nella divisione per 7
- i numeri naturali che sono quadrati
= Gli interi minori di 10 comprendono i negativi e scendono senza fermarsi: 9, 8, e poi $-1$, $-2$, sempre più giù. Gli altri quattro sono insiemi non vuoti di interi non negativi. La più insidiosa è «i numeri naturali maggiori di 1000»: non hanno un massimo, ma il minimo c'è, ed è 1001.

D: (Sul modello.) Secondo il teorema di quoziente e resto, quali sono quoziente e resto della divisione di $-7$ per 3?
+ quoziente $-3$, resto 2
- quoziente $-2$, resto $-1$
- quoziente $-2$, resto 1
- quoziente $-3$, resto $-2$
- quoziente 2, resto 1
= Il resto deve stare tra 0 e 2: $-7 = 3 \cdot (-3) + 2$. La più insidiosa è «quoziente $-2$, resto $-1$»: il conto torna, ed è quello che fanno `/` e `%` in C, ma il resto è negativo, e per il teorema deve stare tra 0 e 2.
```

## Fonti

- Gli appunti delle lezioni [31](31_grammatiche_regolari_automi_non_deterministici.html), [32](32_automi_deterministici_non_deterministici.html) e [33](33_principio_minimo_ripasso_induzione_invarianti.html), scritti sul diario del docente e sulle risposte ufficiali alle domande di ripasso dei §12.4, §12.5 e §2.5 del libro (Johnsonbaugh, Brookshear, Brylow).
- Simulazione d'esame 2 del 2023/24, da una copia svolta a mano: il programma della domanda «seleziona gli invarianti» e le sue voci. Le simulazioni 2026/27 non le ho.
- La costruzione dei sottoinsiemi, gli invarianti e la divisione sono stati ricontrollati con un programma.
