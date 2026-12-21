---
corso: PROG1
lezione: Lab10
titolo: "Laboratorio 10: ricorsione (parte 2)"
data: 2026-12-14
docenti: Elisa Marengo (turno B2) e Valerio Basile (turno B1); teoria Elvio Amparore
sopratitolo: Canale B · Laboratorio 10 · Programmazione I
descrizione: >-
  Appunti del decimo laboratorio di Programmazione I (canale B, Lab10): ricorsione su array con intervalli semiaperti,
  ricorsione su coppie di array fino alla lunghezza minima e massima, ricerca binaria ricorsiva, il problema della
  somma di due, la radice quadrata per dimezzamenti, ricorsione su matrici e ricorsione non lineare, con tutti i
  programmi provati.
lede: >-
  Il decimo laboratorio chiude la ricorsione. La prima metà è ancora la catena del Lab09, con un intervallo che si
  restringe al posto dell'indice. La seconda cambia passo: l'intervallo si dimezza, e la ricerca binaria, la somma
  di due e la radice quadrata diventano poche righe.
materiale: slide
scheda:
  Slide: Lab10 «Ricorsione (parte 2)», laboratorio canale B · 18 pagine · due esercizi su CodeRunner
  Laboratorio: Elisa Marengo (turno B2, lun 14/12) e Valerio Basile (turno B1) · 14–17 · laboratorio Turing
  Tempo di studio: 3 ore, davanti a un computer
fonte: >-
  Slide «Ricorsione (parte 2)» (Lezione nº 10 di laboratorio) e «codice iniziale10», Programmazione I – Laboratorio,
  canale B, A.A. 2026/27, dal Moodle del corso; per i testi dei due esercizi CodeRunner, il materiale del
  laboratorio 2025/26
appunti_html: appunti/PROG1/Lab10_ricorsione_2.html
genera_html: true
---

## In breve

- Su un array si ricorre in tre modi: con un **indice** su un intervallo fisso (Lab09), con un **intervallo** `[left, right)` che perde un elemento a ogni chiamata, oppure **dimezzando** l'intervallo.
- Con l'intervallo il caso base è sempre lo stesso: `left >= right`, cioè intervallo vuoto. Il valore da restituire è quello che non cambia il risultato: 0 per una somma, `true` per «tutti», `false` per «esiste».
- Con **due array** di lunghezza diversa si decide prima fin dove arrivare: alla lunghezza minima, dove le coppie esistono tutte, o alla massima, con tre casi nel passo.
- La **ricerca dicotomica** butta via metà intervallo a ogni chiamata: su un milione di elementi bastano una ventina di chiamate. Funziona solo se l'array è ordinato.
- Su una **matrice** servono due funzioni ricorsive: una scorre le righe e chiama l'altra, che scorre gli elementi di una riga.
- Una ricorsione è **non lineare** quando una chiamata ne fa più di una: le chiamate formano un albero e crescono molto in fretta.

> [!CANALI]
> **Canale B.** È il decimo laboratorio, al laboratorio Turing, dalle 14 alle 17: turno **B2** lunedì 14/12 con **Elisa Marengo** (sul Moodle del corso c'è la registrazione di quel giorno). Il turno **B1** con **Valerio Basile** è di martedì ed è indietro di una settimana per la festa dell'8/12: dal calendario il suo Lab10 dovrebbe essere martedì 22/12. Servono il [Lab09](Lab09_ricorsione_1.html), la [10B](10B_ricorsione_array.html) e la [11A](11A_ricerca_binaria.html).
>
> **Canali A e C.** Le slide 2026/27 dei canali A e C non le ho viste. Negli anni scorsi i laboratori erano gli stessi nei tre canali.
>
> **Il materiale che ho e quello che non ho.** Ho le slide e il «codice iniziale10» di quest'anno, presi dal Moodle del corso: sei file, `01_ricorsioni.c`, `02_coppieR.c`, `05_sqrtR.c`, `06_matriciR.c`, `07_fibonacci_vis.c` e `08_permutazioni.c`. I testi dei due esercizi CodeRunner (i numeri 3 e 4) su Moodle chiedono il login: ho usato quelli del laboratorio **2025/26**, che hanno gli stessi nomi.
>
> Tutte le soluzioni sono mie. Tutti i programmi li ho compilati con `gcc -Wall -Werror` (gcc 16.1, Windows 11 a 64 bit) ed eseguiti: i test dei file di partenza passano tutti.

## Tre modi di ricorrere su un array (slide 2–3)

Le slide cominciano mettendo in fila tre modi di scrivere una funzione ricorsiva su un array.

| Modo | Che cosa cambia a ogni chiamata | Caso base | Dove |
|---|---|---|---|
| con indice | l'indice `i`, da 0 a `len` | `i == len` | Lab09 |
| con intervallo | `left` sale di uno, oppure `right` scende di uno | `left >= right` | qui, Es1 |
| dicotomica | l'intervallo `[left, right)` si dimezza | intervallo vuoto o di un elemento | qui, Es3–Es5 |

Un **intervallo semiaperto** `[left, right)` comprende `left` e non comprende `right`. Gli elementi sono `right - left`, e l'intervallo è vuoto quando `left` e `right` coincidono.

Il primo e il secondo modo fanno lo stesso lavoro: una chiamata per elemento. Il secondo ha un vantaggio: la stessa funzione lavora su **un pezzo qualsiasi** dell'array, non solo su tutto. È quello che serve alla ricerca dicotomica, che a ogni passo lavora su un pezzo diverso.

Con l'intervallo si può scegliere da che parte accorciare. Sull'array `{4, 8, 15, 16, 23, 42}` e l'intervallo `[1, 5)`:

```grafico
titolo: L'intervallo [1, 5) sull'array di sei elementi: comprende le caselle 1, 2, 3 e 4, in verde. Una chiamata può togliere la prima, passando a [2, 5), oppure l'ultima, passando a [1, 4)
x: -0.5 6.5
y: -1.6 2.2
assi: no
griglia: no
proporzioni: libere
poligono: 0 0 1 0 1 1 0 1 | grigio
poligono: 1 0 2 0 2 1 1 1 | verde | tenue
poligono: 2 0 3 0 3 1 2 1 | verde | tenue
poligono: 3 0 4 0 4 1 3 1 | verde | tenue
poligono: 4 0 5 0 5 1 4 1 | verde | tenue
poligono: 5 0 6 0 6 1 5 1 | grigio
testo: 0.5 0.5 | grigio | "4"
testo: 1.5 0.5 | verde | "8"
testo: 2.5 0.5 | verde | "15"
testo: 3.5 0.5 | verde | "16"
testo: 4.5 0.5 | verde | "23"
testo: 5.5 0.5 | grigio | "42"
freccia: 1 -1 1 -0.1 | ambra
freccia: 5 -1 5 -0.1 | ambra
testo: 1 -1.3 | ambra | "left = 1"
testo: 5 -1.3 | ambra | "right = 5"
testo: 3 1.6 | verde | "4 elementi"
```

- **Da sinistra**: si lavora su `a[left]` e si ricorre su `[left + 1, right)`.
- **Da destra**: si lavora su `a[right - 1]` e si ricorre su `[left, right - 1)`. L'ultimo elemento è `a[right - 1]`, non `a[right]`.

::: prova Quanti elementi ha l'intervallo `[3, 3)`? E `[0, 1)`?
Il primo è vuoto: `right - left` vale 0. Il secondo ha un solo elemento, `a[0]`.
:::

> [!RICORDA]
> - `[left, right)`: `left` compreso, `right` escluso, `right - left` elementi.
> - Caso base: `left >= right`.
> - Da sinistra si usa `a[left]`, da destra `a[right - 1]`.

## Es1: cinque funzioni con l'intervallo (slide 4)

Il file `01_ricorsioni.c` dichiara cinque funzioni e, per ognuna, un involucro e una ricorsiva con i parametri `left` e `right`. L'involucro fa sempre la stessa cosa: chiama la ricorsiva su tutto l'array, cioè su `[0, aLen)`.

Lo schema è quello del Lab09 con l'intervallo al posto dell'indice. Per ogni funzione le scelte sono due: che cosa restituire sull'intervallo vuoto, e come combinare l'elemento con il risultato della chiamata.

| Funzione | Intervallo vuoto | Passo |
|---|---|---|
| `ricerca_minimo` | `INT_MAX` | il minore tra l'elemento e il minimo del resto |
| `raddoppia_dispari` | niente da fare | modifica l'elemento, poi chiama sul resto |
| `esiste_maggiore` | `false` | test sull'elemento, oppure la chiamata |
| `tutti_quadrati_perfetti` | `true` | test sull'elemento, e la chiamata |
| `conta_multipli` | 0 | 1 o 0, più la chiamata |

Il minimo dell'array vuoto è `INT_MAX`, il più grande `int`: lo chiede il file, ed è l'unico valore che non rovina il confronto, perché qualunque elemento è minore o uguale.

```c
#include <stdio.h>
#include <stdbool.h>
#include <limits.h>
#include <math.h>

int min(int a, int b) {
    return (a < b) ? a : b;
}

int ricerca_minimoR(const int a[], const size_t left, const size_t right) {
    if (left >= right)
        return INT_MAX;                 // intervallo vuoto
    else
        return min(a[left], ricerca_minimoR(a, left + 1, right));
}

int ricerca_minimo(const size_t aLen, const int a[]) {   // involucro
    return ricerca_minimoR(a, 0, aLen);
}
```

Le due funzioni con i quantificatori. La seconda è scritta **da destra**, per far vedere che cambia solo l'elemento guardato:

```c
bool esiste_maggioreR(const int a[], const int val,
                      const size_t left, const size_t right) {
    if (left >= right)
        return false;
    else
        return a[left] >= val || esiste_maggioreR(a, val, left + 1, right);
}

bool quadrato_perfetto(const int x) {
    int r = (int) round(sqrt(x));
    return x >= 0 && r * r == x;
}

bool tutti_quadrati_perfettiR(const int a[],
                              const size_t left, const size_t right) {
    if (left >= right)
        return true;
    else
        return quadrato_perfetto(a[right - 1])
               && tutti_quadrati_perfettiR(a, left, right - 1);
}
```

`quadrato_perfetto` è una funzione di supporto mia: calcola la radice, la arrotonda e controlla che il quadrato torni. Su Linux, per usare `sqrt` e `round`, va aggiunto `-lm` in fondo al comando di compilazione.

La funzione che modifica l'array non restituisce niente, e il caso base non ha istruzioni: basta un `if` senza `else`.

```c
void raddoppia_dispariR(int a[], const size_t left, const size_t right) {
    if (left < right) {
        if (a[left] % 2 != 0)
            a[left] = 2 * a[left];
        raddoppia_dispariR(a, left + 1, right);
    }
}

size_t conta_multipliR(const int a[], const int val,
                       const size_t left, const size_t right) {
    if (left >= right)
        return 0;
    else
        return (a[left] % val == 0 ? 1 : 0)
               + conta_multipliR(a, val, left + 1, right);
}
```

Con queste cinque funzioni e i loro involucri il programma stampa 40 righe `[ok]`, otto per funzione.

> [!TRAPPOLA] Il testo dice «maggiori o uguali»
> Il commento di `esiste_maggiore` chiede i valori «maggiori o uguali a val». Con `>` al posto di `>=` i test del file passano lo stesso, perché nessuna riga contiene esattamente 80. Un test che passa non dimostra che la funzione rispetta la specifica.

::: prova `ricerca_minimoR(a, 2, 5)` sull'array `{4, 8, 15, 16, 23, 42}`: quante chiamate fa in tutto, e che cosa restituisce?
Quattro chiamate: sugli intervalli `[2, 5)`, `[3, 5)`, `[4, 5)` e `[5, 5)`, che è vuoto. Restituisce 15, il minimo tra 15, 16 e 23.
:::

> [!RICORDA]
> - L'involucro chiama la ricorsiva su `[0, aLen)`.
> - Intervallo vuoto: il valore che non cambia il risultato.
> - Una funzione `void` ricorsiva può avere solo l'`if` del passo.

## Coppie di array: Es2 (slide 5–8)

Due array `a[]` e `b[]` di lunghezza diversa si scorrono insieme, guardando gli elementi nella stessa posizione. La domanda da farsi prima di scrivere è: quando uno dei due finisce, ci si ferma o si va avanti con l'altro?

```grafico
titolo: Due array di lunghezza 5 e 3. Fino alla lunghezza minima, in verde, le coppie esistono tutte. Oltre, in ambra, esiste solo l'elemento dell'array più lungo
x: -1.2 5.5
y: -0.8 3.6
assi: no
griglia: no
proporzioni: libere
poligono: 0 2 1 2 1 3 0 3 | verde | tenue
poligono: 1 2 2 2 2 3 1 3 | verde | tenue
poligono: 2 2 3 2 3 3 2 3 | verde | tenue
poligono: 3 2 4 2 4 3 3 3 | ambra
poligono: 4 2 5 2 5 3 4 3 | ambra
poligono: 0 0.5 1 0.5 1 1.5 0 1.5 | verde | tenue
poligono: 1 0.5 2 0.5 2 1.5 1 1.5 | verde | tenue
poligono: 2 0.5 3 0.5 3 1.5 2 1.5 | verde | tenue
testo: -0.6 2.5 | grigio | "a"
testo: -0.6 1 | grigio | "b"
testo: 1.5 -0.3 | verde | "coppie"
testo: 4 1 | ambra | "solo a"
```

**Fino alla lunghezza minima.** L'involucro calcola il minimo tra le due lunghezze e lo passa alla ricorsiva, che non deve più sapere quanto sono lunghi i due array. `somma_diff` somma le differenze `a[i] - b[i]`:

```c
int somma_diffR(const int a[], const int b[],
                const size_t left, const size_t right) {
    if (left >= right)
        return 0;
    else
        return (a[left] - b[left]) + somma_diffR(a, b, left + 1, right);
}

int somma_diff(const size_t aLen, const int a[],
               const size_t bLen, const int b[]) {
    size_t minLen = aLen < bLen ? aLen : bLen;
    return somma_diffR(a, b, 0, minLen);
}
```

**Fino alla lunghezza massima.** Qui la ricorsiva riceve tutte e due le lunghezze, e il passo ha tre casi: è finito `b`, è finito `a`, oppure la coppia c'è. Il caso base è quando sono finiti tutti e due. `max_sum` somma, posizione per posizione, il più grande dei due elementi, o l'unico che c'è:

```c
int max(int a, int b) {
    return (a > b) ? a : b;
}

int max_sumR(const size_t aLen, const int a[],
             const size_t bLen, const int b[],
             const size_t i) {
    if (i >= aLen && i >= bLen)
        return 0;
    else if (i >= bLen)                 // resta solo a[]
        return a[i] + max_sumR(aLen, a, bLen, b, i + 1);
    else if (i >= aLen)                 // resta solo b[]
        return b[i] + max_sumR(aLen, a, bLen, b, i + 1);
    else
        return max(a[i], b[i]) + max_sumR(aLen, a, bLen, b, i + 1);
}
```

`almeno_uno_pari` ha la stessa forma con un «per ogni»: ogni posizione deve avere almeno un elemento pari. Caso base `true`, e nel passo la chiamata è legata con `&&`:

```c
bool almeno_uno_pariR(const size_t aLen, const int a[],
                      const size_t bLen, const int b[],
                      const size_t i) {
    if (i >= aLen && i >= bLen)
        return true;
    else if (i >= bLen)
        return a[i] % 2 == 0 && almeno_uno_pariR(aLen, a, bLen, b, i + 1);
    else if (i >= aLen)
        return b[i] % 2 == 0 && almeno_uno_pariR(aLen, a, bLen, b, i + 1);
    else
        return (a[i] % 2 == 0 || b[i] % 2 == 0)
               && almeno_uno_pariR(aLen, a, bLen, b, i + 1);
}
```

Con gli involucri che partono da `i` uguale a 0, il programma stampa 24 righe `[ok]`.

> [!TRAPPOLA] L'ordine dei controlli
> Prima si controlla se l'indice è ancora valido, poi si legge l'elemento. Scrivere `max(a[i], b[i])` prima di aver escluso che uno dei due array sia finito legge fuori dall'array: il programma compila, e il risultato è un numero a caso.

::: prova Con `a = {5, 2, 9}` e `b = {7}`, quanto valgono `somma_diff` e `max_sum`?
`somma_diff` guarda solo la posizione 0: $5 - 7 = -2$. `max_sum` guarda tutte e tre: il più grande tra 5 e 7, poi 2 e 9 da soli. $7 + 2 + 9 = 18$.
:::

> [!RICORDA]
> - Lunghezza minima: la calcola l'involucro, la ricorsiva vede solo coppie complete.
> - Lunghezza massima: caso base «finiti tutti e due», poi tre casi.
> - Prima il controllo sull'indice, poi la lettura.

## Ricerca binaria ricorsiva: Lab10-Es1 (slide 9–11)

La ricerca dicotomica non accorcia l'intervallo di un elemento: lo **dimezza**. Guarda l'elemento di mezzo e, dato che l'array è ordinato, sa da che parte continuare.

Il testo dell'esercizio su CodeRunner, dal laboratorio dell'anno scorso: la funzione riceve un intervallo `[left, right)` di un array ordinato in modo crescente, un valore `val` e un puntatore `pIndice`. Se `val` c'è restituisce `true` e scrive in `*pIndice` la sua posizione; altrimenti restituisce `false`.

```c
bool ricerca_binaria(const int a[], const int val, size_t *pIndice,
                     const size_t left, const size_t right) {
    if (left >= right)
        return false;                       // intervallo vuoto: non c'è
    else {
        const size_t mid = left + (right - left) / 2;
        if (a[mid] == val) {
            *pIndice = mid;
            return true;
        }
        else if (a[mid] < val)
            return ricerca_binaria(a, val, pIndice, mid + 1, right);
        else
            return ricerca_binaria(a, val, pIndice, left, mid);
    }
}
```

I casi base sono due: l'intervallo è vuoto, oppure l'elemento di mezzo è quello cercato. Nel passo si tiene la metà giusta, **senza** l'elemento di mezzo, che è già stato guardato: a destra si riparte da `mid + 1`, a sinistra ci si ferma a `mid`, che è escluso.

Sull'array `{4, 8, 15, 16, 23, 42}`, cercando 23:

| Chiamata | Intervallo | `mid` | `a[mid]` | Che cosa succede |
|---|---|---|---|---|
| 1 | `[0, 6)` | 3 | 16 | 16 è minore di 23: metà destra |
| 2 | `[4, 6)` | 5 | 42 | 42 è maggiore di 23: metà sinistra |
| 3 | `[4, 5)` | 4 | 23 | trovato: `*pIndice` vale 4 |

Cercando 5, che non c'è, le chiamate sono quattro: `[0, 6)`, `[0, 3)`, `[0, 1)` e infine `[1, 1)`, che è vuoto.

> [!TRAPPOLA] Ripartire da `mid` a destra
> Se a destra si ricorre su `[mid, right)` invece che su `[mid + 1, right)`, con un intervallo di un solo elemento `mid` coincide con `left` e la chiamata successiva ha lo stesso intervallo: la ricorsione non finisce più e il programma si blocca per esaurimento dello stack.

::: prova Sullo stesso array, quali intervalli visita la ricerca di 4?
`[0, 6)` con `mid` 3: 16 è maggiore. `[0, 3)` con `mid` 1: 8 è maggiore. `[0, 1)` con `mid` 0: trovato. Tre chiamate, e `*pIndice` vale 0.
:::

> [!RICORDA]
> - Serve un array ordinato.
> - Casi base: intervallo vuoto (`false`), elemento di mezzo uguale al valore (`true`).
> - Metà destra `[mid + 1, right)`, metà sinistra `[left, mid)`.

## Somma di due: Lab10-Es2 (slide 12)

Il secondo esercizio su CodeRunner chiede di trovare in un array ordinato due elementi che sommati danno un valore dato. Sull'array `{4, 8, 15, 16, 23, 42}` la somma 31 si ottiene con 8 e 23, nelle posizioni 1 e 4; la somma 40 non si ottiene.

Provare tutte le coppie costa troppo: con mille elementi sono mezzo milione. L'idea che sfrutta l'ordine è guardare **i due estremi** dell'intervallo, il più piccolo e il più grande.

- Se la loro somma è quella cercata, finito.
- Se è **troppo piccola**, il più piccolo non può far parte di nessuna coppia buona: anche con il più grande non ci arriva. Lo tolgo: `left + 1`.
- Se è **troppo grande**, è il più grande a non poter far parte di nessuna coppia: lo tolgo: `right - 1`.

```c
bool trova_coppia(const int a[], const int somma_target,
                  const size_t left, const size_t right,
                  size_t *pIndice1, size_t *pIndice2) {
    if (left >= right || right - left < 2)
        return false;                       // meno di due elementi
    else {
        const int somma = a[left] + a[right - 1];
        if (somma == somma_target) {
            *pIndice1 = left;
            *pIndice2 = right - 1;
            return true;
        }
        else if (somma < somma_target)      // serve un numero più grande
            return trova_coppia(a, somma_target, left + 1, right,
                                pIndice1, pIndice2);
        else                                // serve un numero più piccolo
            return trova_coppia(a, somma_target, left, right - 1,
                                pIndice1, pIndice2);
    }
}
```

La ricerca di 31:

| Chiamata | Intervallo | Estremi | Somma | Mossa |
|---|---|---|---|---|
| 1 | `[0, 6)` | 4 e 42 | 46 | troppo grande: tolgo 42 |
| 2 | `[0, 5)` | 4 e 23 | 27 | troppo piccola: tolgo 4 |
| 3 | `[1, 5)` | 8 e 23 | 31 | trovata: indici 1 e 4 |

Ogni chiamata toglie un elemento: con $n$ elementi le chiamate sono al massimo $n$. Per la somma 40 sono sei, e l'ultima trova un intervallo con un solo elemento.

Questa soluzione l'ho confrontata con la prova di tutte le coppie su 200 000 array ordinati a caso: stessa risposta ogni volta. Sulla slide l'esercizio sta nel capitolo della ricerca dicotomica: un'altra strada è prendere un elemento alla volta e cercare con `ricerca_binaria` quello che manca per arrivare alla somma. Funziona, ma fa più chiamate.

::: prova Segui `trova_coppia` sull'array `{1, 3, 6, 10}` con somma 9. Quante chiamate, e quali indici?
`[0, 4)`: $1 + 10 = 11$, troppo grande. `[0, 3)`: $1 + 6 = 7$, troppo piccola. `[1, 3)`: $3 + 6 = 9$, trovata. Tre chiamate, indici 1 e 2.
:::

> [!RICORDA]
> - Array ordinato: si guardano i due estremi.
> - Somma piccola: via il primo. Somma grande: via l'ultimo.
> - Con meno di due elementi non c'è nessuna coppia.

## Radice quadrata per dimezzamenti: Es5 (slide 13–14)

La stessa idea funziona anche sui numeri reali, dove non c'è nessun array: si dimezza un intervallo di numeri che contiene di sicuro la radice.

Per la radice di 2 parto dall'intervallo da 0 a 2. Prendo il punto di mezzo e ne calcolo il quadrato: se supera 2 la radice sta nella metà sinistra, altrimenti nella destra.

| Passo | Intervallo | Punto di mezzo | Il suo quadrato | Metà scelta |
|---|---|---|---|---|
| 1 | da 0 a 2 | 1 | 1 | destra |
| 2 | da 1 a 2 | 1,5 | 2,25 | sinistra |
| 3 | da 1 a 1,5 | 1,25 | 1,5625 | destra |
| 4 | da 1,25 a 1,5 | 1,375 | 1,890625 | destra |

Ci si ferma quando l'intervallo è più stretto di una soglia, che il file chiama `epsilon`, e si restituisce il suo punto di mezzo. Con soglia 0,00001 i dimezzamenti sono 18, e il risultato è 1,41421.

```c
double radice_quadrata_dicR(const double n, const double epsilon,
                            const double left, const double right)
{
    if (right - left < epsilon)
        return (left + right) / 2;       // intervallo abbastanza piccolo
    else {
        const double mid = (left + right) / 2;
        if (mid * mid > n)
            return radice_quadrata_dicR(n, epsilon, left, mid);
        else
            return radice_quadrata_dicR(n, epsilon, mid, right);
    }
}
```

Tre differenze rispetto alla ricerca binaria su un array:

1. il caso base non è «intervallo vuoto», che con i reali non arriva mai, ma «intervallo più stretto della soglia»;
2. il punto di mezzo **resta** nell'intervallo scelto: non c'è un `mid + 1`;
3. non c'è il caso «trovato»: il risultato è un'approssimazione.

L'involucro del file sceglie l'intervallo di partenza: da 0 a `n` se `n` è almeno 1, da `n` a 1 se è più piccolo. Serve perché la radice di un numero minore di 1 è **più grande** del numero: la radice di 0,25 è 0,5, e nell'intervallo da 0 a 0,25 non c'è. I 14 test del file passano tutti.

::: prova Per la radice di 10 si parte dall'intervallo da 0 a 10. Quali sono i primi due punti di mezzo e le metà scelte?
Primo punto di mezzo 5: il quadrato è 25, più di 10, metà sinistra. Secondo punto di mezzo 2,5: il quadrato è 6,25, meno di 10, metà destra. L'intervallo è ora da 2,5 a 5.
:::

> [!RICORDA]
> - Dimezzare funziona anche sui reali: basta sapere da che parte sta la risposta.
> - Caso base: intervallo più stretto di `epsilon`.
> - Per i numeri minori di 1 l'intervallo di partenza va da `n` a 1.

## Ricorsione su matrici: Es6 (slide 15–16)

Una matrice è un array di righe, e ogni riga è un array: le funzioni ricorsive diventano due, una dentro l'altra.

- La prima scorre le **righe** con un indice `i`.
- Per ogni riga chiama la seconda, che scorre gli **elementi** di quella riga. Per la seconda la riga `mat[i]` è un normale array lungo `cols`.

È lo schema delle due domande annidate della [09A](09A_matrici.html), con due ricorsioni al posto dei due cicli. Il file `06_matriciR.c` chiede di contare le righe che contengono almeno un numero pari:

```c
bool esiste_pariR(const size_t aLen, const int a[], const size_t i) {
    if (i >= aLen)
        return false;
    else
        return a[i] % 2 == 0 || esiste_pariR(aLen, a, i + 1);
}

bool esiste_pari(const size_t aLen, const int a[]) {     // involucro
    return esiste_pariR(aLen, a, 0);
}

size_t conta_righe_con_pariR(const size_t rows, const size_t cols,
                             const int mat[rows][cols], const size_t i) {
    if (i >= rows)
        return 0;
    else
        return (esiste_pari(cols, mat[i]) ? 1 : 0)
               + conta_righe_con_pariR(rows, cols, mat, i + 1);
}
```

La seconda funzione del file, `somma_lungh_righe_minmax`, ha la stessa struttura: un «per ogni» sulla riga (`tutti_in_intervallo`, caso base `true`) e una somma sulle righe, che aggiunge `cols` per ogni riga i cui elementi stanno tutti tra `min` e `max`. È negli esercizi.

Con le tre matrici del file i risultati sono quelli attesi: 1, 3 e 4 righe con un pari; 0, 14 e 20 come somma delle lunghezze.

> [!NOTA] Il compilatore e le matrici costanti
> Il `main` del file passa una matrice `int` a un parametro `const int mat[rows][cols]`. Con gcc 16 e `-Wall -Werror` compila senza avvisi. Con compilatori più vecchi può comparire un avviso sui tipi dei puntatori: non è un errore del tuo codice.

::: prova In `conta_righe_con_pariR`, quante volte viene chiamata `esiste_pari` su una matrice con 4 righe e 7 colonne?
Quattro volte, una per riga. Le chiamate di `esiste_pariR` dipendono dai dati: si fermano al primo pari di ogni riga.
:::

> [!RICORDA]
> - Due funzioni ricorsive: una sulle righe, una sugli elementi di una riga.
> - `mat[i]` è un array lungo `cols`.
> - Ogni funzione ha il suo caso base e il suo involucro.

## Ricorsione non lineare: Es7 ed Es8 (slide 17–18)

Tutte le funzioni viste finora fanno **una sola** chiamata per volta, e le chiamate formano una catena. Nei due ultimi file una chiamata ne fa più di una, e le chiamate formano un **albero**.

**Fibonacci.** `fibonacci(n)` chiama se stessa due volte, su `n - 1` e su `n - 2`. Il file `07_fibonacci_vis.c` stampa ogni chiamata con un rientro che dice a che profondità si trova. L'inizio dell'output per `n` uguale a 6:

```text
fib(6) = fib(5) + fib(4)
  fib(5) = fib(4) + fib(3)
    fib(4) = fib(3) + fib(2)
      fib(3) = fib(2) + fib(1)
        fib(2) = fib(1) + fib(0)
          fib(1): caso base
          fib(0): caso base
        fib(1): caso base
```

In tutto le righe sono 25: venticinque chiamate per calcolare 8. `fib(4)` viene ricalcolata due volte, `fib(3)` tre volte, `fib(2)` cinque volte. È il motivo per cui questa versione diventa lentissima già con `n` intorno a 40, come nella [10A](10A_ricorsione.html).

**Permutazioni.** Il file `08_permutazioni.c` stampa tutti i modi di ordinare i caratteri di una stringa: per `ABCD` sono 24 righe. Il cuore è questo:

```c
void swap_char(char* p1, char* p2) {
    char c = *p1;
    *p1 = *p2;
    *p2 = c;
}

void permutazioniR(char a[], const size_t left, const size_t right)
{
    if (left == right) {
        for (size_t i = 0; i < right; i++)
            printf("%c", a[i]);
        puts("");
        return;
    }

    for (size_t i = left; i < right; i++) {
        swap_char(&a[i], &a[left]);
        permutazioniR(a, left + 1, right);
        swap_char(&a[i], &a[left]);
    }
}
```

Le slide fanno tre domande.

**Perché funziona?** L'intervallo `[left, right)` è la parte ancora da ordinare; le posizioni prima di `left` sono già decise. Il ciclo prova, uno alla volta, ogni carattere rimasto nella posizione `left`: lo porta lì con uno scambio, lascia alla chiamata il compito di ordinare in tutti i modi il resto, e poi **rimette a posto** lo scambio, così il giro successivo parte dall'array com'era. Quando `left` raggiunge `right` tutte le posizioni sono decise e la stringa si stampa.

**Quante chiamate?** Una chiamata con $L$ caratteri da ordinare ne fa $L$, ognuna con un carattere in meno. Contando anche lei:

| Caratteri da ordinare | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Chiamate in tutto | 1 | 2 | 5 | 16 | 65 |

Ogni numero è il precedente moltiplicato per la lunghezza, più 1: per 4 caratteri $4 \cdot 16 + 1 = 65$. Le stringhe stampate sono $4! = 24$.

**Si può scrivere senza ricorsione?** Sì, ma serve tenere a mano, in un array, il punto a cui è arrivato il ciclo di ogni livello: è il lavoro che qui fa lo stack delle chiamate. Le slide dicono che è molto difficile, e non è materia d'esame.

> [!TRAPPOLA] All'esame questa forma non è ammessa
> `permutazioniR` ha un ciclo dentro una funzione ricorsiva e una `return` a metà. Le regole d'esame vietano i cicli nelle funzioni ricorsive: questo file serve a capire la ricorsione ad albero, non come modello per l'esercizio `e2R`.

::: prova Quante righe stampa il programma per una stringa di 5 caratteri diversi? E quante chiamate fa `permutazioniR`?
Le righe sono $5! = 120$. Le chiamate sono $5 \cdot 65 + 1 = 326$.
:::

> [!RICORDA]
> - Ricorsione lineare: una chiamata per volta, una catena. Non lineare: più chiamate, un albero.
> - Fibonacci ricalcola gli stessi valori molte volte.
> - Nelle permutazioni ogni scambio viene disfatto dopo la chiamata.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| `[left, right)` | «da left a right escluso» | le posizioni da `left` a `right - 1` | `[1, 5)`: 1, 2, 3, 4 |
| `mid` | «mid» | la posizione, o il numero, a metà dell'intervallo | `left + (right - left) / 2` |
| `epsilon` | «epsilon» | la larghezza sotto cui ci si ferma | 0,00001 |
| `fnR`, `fn` | «effe enne erre», «effe enne» | la funzione ricorsiva e il suo involucro | `max_sumR`, `max_sum` |
| `*pIndice` | «il valore puntato da pIndice» | la variabile del chiamante dove scrivere la posizione trovata | `*pIndice = mid;` |
| $n!$ | «enne fattoriale» | il prodotto degli interi da 1 a $n$ | $4! = 24$ |

## Verso l'esame

Il secondo esercizio al PC dell'esame è una funzione ricorsiva `e2R` con il suo involucro `e2`, senza cicli. Il testo dice quale tipo di ricorsione usare. Di questo laboratorio servono soprattutto:

1. **la ricorsione con l'intervallo** `[left, right)` e i suoi casi base;
2. **la ricorsione dicotomica**, che negli esercizi d'esame compare anche su array non ordinati: si spezza l'intervallo a metà, si ricorre su **tutte e due** le metà e si combinano i risultati, come nel pre-esame 2023/24 della [11A](11A_ricerca_binaria.html);
3. **un risultato scritto attraverso un puntatore**, come `*pIndice`.

La ricorsione non lineare con il ciclo, quella delle permutazioni, non è un modello per l'esame.

> [!METODO] Una funzione ricorsiva con l'intervallo
> 1. Scrivi l'involucro: chiama la ricorsiva su `[0, aLen)`.
> 2. Caso base: `left >= right`. Restituisci il valore che non cambia il risultato.
> 3. Passo: lavora su `a[left]` e ricorri su `[left + 1, right)`. Combina con `+`, `&&` oppure `||`.
> 4. Se la ricorsione è dicotomica: calcola `mid`, e decidi se ti serve una metà sola o tutte e due.
> 5. Compila con `-Wall -Werror` e prova l'array vuoto e quello con un elemento.

### Errori da evitare

- Leggere `a[right]`: l'ultimo elemento dell'intervallo è `a[right - 1]`.
- Nella ricerca binaria, ricorrere su `[mid, right)` senza il `+ 1`: la ricorsione non finisce.
- Con due array, leggere un elemento prima di controllare l'indice.
- Dimenticare l'involucro, o mettere nel prototipo dell'involucro i parametri `left` e `right`.
- Usare un ciclo dentro la funzione ricorsiva.
- Restituire `true` sull'intervallo vuoto in una funzione «esiste», o `false` in una «tutti».

## Quiz

Le domande sono sul modello degli esercizi del laboratorio; le risposte vengono dai programmi di questa pagina, compilati ed eseguiti.

```quiz
D: Quali posizioni dell'array comprende l'intervallo semiaperto `[2, 6)`?
+ 2, 3, 4 e 5
- 2, 3, 4, 5 e 6
- 3, 4 e 5
- 3, 4, 5 e 6
- 2 e 6
= `left` è compreso e `right` è escluso: quattro posizioni, perché $6 - 2 = 4$. La più insidiosa è «2, 3, 4, 5 e 6», che tratta l'intervallo come chiuso: leggere `a[6]` in un array di sei elementi è fuori dall'array.

D: Una funzione ricorsiva risponde a «tutti gli elementi dell'intervallo sono pari?». Che cosa restituisce sull'intervallo vuoto, e come lega la chiamata nel passo?
+ `true`, e la chiamata è legata con `&&`
- `false`, e la chiamata è legata con `&&`
- `true`, e la chiamata è legata con `||`
- `false`, e la chiamata è legata con `||`
- 0, e la chiamata è sommata
= In un intervallo vuoto nessun elemento smentisce la frase, quindi è vera; e servono il test sull'elemento **e** quello sul resto. La più insidiosa è «`false`, e la chiamata è legata con `&&`»: ogni catena finisce sull'intervallo vuoto, e con `false` lì la funzione risponderebbe sempre `false`.

D: Con `a = {5, 2, 9}` e `b = {7}`, quanto vale `max_sum(3, a, 1, b)`?
N: 18
= In posizione 0 c'è la coppia 5 e 7: si prende 7. Nelle posizioni 1 e 2 resta solo `a`: 2 e 9. $7 + 2 + 9 = 18$.

D: Sull'array ordinato `{4, 8, 15, 16, 23, 42}`, quante chiamate fa `ricerca_binaria` di questa pagina cercando 23 nell'intervallo `[0, 6)`?
+ 3
- 1
- 2
- 5
- 6
= Guarda 16 in posizione 3, poi 42 in posizione 5, poi 23 in posizione 4. La più insidiosa è 5: è il numero di elementi che guarderebbe una ricerca lineare partendo dall'inizio.

D: Nella ricerca binaria ricorsiva, che cosa succede se nella metà destra si ricorre su `[mid, right)` invece che su `[mid + 1, right)`?
+ con certi dati la ricorsione non finisce
- il programma non compila
- la funzione restituisce sempre `false`
- funziona, ma fa una chiamata in più
- trova il valore, ma scrive l'indice sbagliato
= Con un intervallo di un elemento `mid` coincide con `left`: se quell'elemento è minore del valore cercato, la chiamata successiva ha lo stesso intervallo, all'infinito. La più insidiosa è «funziona, ma fa una chiamata in più»: è vero per molti dati, e per questo l'errore sfugge ai primi test.

D: `trova_coppia` di questa pagina lavora sull'array `{4, 8, 15, 16, 23, 42}` con somma 31. Quali estremi confronta nella seconda chiamata?
+ 4 e 23
- 8 e 42
- 8 e 23
- 4 e 42
- 15 e 16
= Nella prima chiamata $4 + 42 = 46$ è troppo grande, quindi si toglie l'ultimo: restano gli estremi 4 e 23. La più insidiosa è «8 e 42», che toglie il primo: sarebbe la mossa giusta se la somma fosse stata troppo piccola.

D: `permutazioniR` viene chiamata su una stringa di 3 caratteri diversi. Quante chiamate vengono fatte in tutto, contando la prima?
N: 16
= Con 0 caratteri da ordinare c'è una chiamata; con 1 sono 2, con 2 sono 5, con 3 sono $3 \cdot 5 + 1 = 16$. Le righe stampate sono 6.
```

## Esercizi

::: esercizio base Riscaldamento: la somma con l'intervallo
Scrivi `sommaR(a, left, right)`, che restituisce la somma degli elementi dell'intervallo, accorciandolo da destra.
::: soluzione
```c
int sommaR(const int a[], const size_t left, const size_t right) {
    if (left >= right)
        return 0;
    else
        return a[right - 1] + sommaR(a, left, right - 1);
}
```
Sull'array `{4, 8, 15, 16, 23, 42}`, `sommaR(a, 1, 5)` vale $8 + 15 + 16 + 23 = 62$.
:::

::: esercizio base Riscaldamento: seguire la ricerca
Sull'array `{4, 8, 15, 16, 23, 42}`, quali intervalli visita `ricerca_binaria` cercando 5?
::: soluzione
`[0, 6)` con `mid` 3: 16 è maggiore di 5. `[0, 3)` con `mid` 1: 8 è maggiore. `[0, 1)` con `mid` 0: 4 è minore, si va a destra. `[1, 1)` è vuoto: `false`. Quattro chiamate.
:::

::: esercizio medio Es6, seconda funzione
Scrivi `tutti_in_intervallo` e `somma_lungh_righe_minmax` del file `06_matriciR.c`: la somma delle lunghezze delle righe i cui elementi stanno tutti tra `min` e `max`.
::: soluzione
```c
bool tutti_in_intervalloR(const size_t aLen, const int a[],
                          const int min, const int max, const size_t i) {
    if (i >= aLen)
        return true;
    else
        return min <= a[i] && a[i] <= max
               && tutti_in_intervalloR(aLen, a, min, max, i + 1);
}

bool tutti_in_intervallo(const size_t aLen, const int a[],
                         const int min, const int max) {
    return tutti_in_intervalloR(aLen, a, min, max, 0);
}

size_t somma_lungh_righe_minmaxR(const size_t rows, const size_t cols,
                                 const int mat[rows][cols],
                                 const int min, const int max,
                                 const size_t i) {
    if (i >= rows)
        return 0;
    else
        return (tutti_in_intervallo(cols, mat[i], min, max) ? cols : 0)
               + somma_lungh_righe_minmaxR(rows, cols, mat, min, max, i + 1);
}
```
L'involucro chiama la ricorsiva con `i` uguale a 0. Con le matrici del file i risultati sono 0, 14 e 20.
:::

::: esercizio medio La radice con meno precisione
Con `epsilon` uguale a 0,1, quanti dimezzamenti fa `radice_quadrata_dicR` partendo dall'intervallo da 0 a 2?
::: soluzione
La larghezza parte da 2 e si dimezza: 1, poi 0,5, 0,25, 0,125, 0,0625. Dopo il quinto dimezzamento è sotto 0,1: cinque dimezzamenti, sei chiamate.
:::

::: esercizio esame Quanti elementi in comune, posizione per posizione
Scrivi `conta_uguali(aLen, a, bLen, b)`: il numero delle posizioni in cui i due array hanno lo stesso valore, fino alla lunghezza minima. Involucro e funzione ricorsiva con l'intervallo, senza cicli.
::: soluzione
```c
size_t conta_ugualiR(const int a[], const int b[],
                     const size_t left, const size_t right) {
    if (left >= right)
        return 0;
    else
        return (a[left] == b[left] ? 1 : 0)
               + conta_ugualiR(a, b, left + 1, right);
}

size_t conta_uguali(const size_t aLen, const int a[],
                    const size_t bLen, const int b[]) {
    size_t minLen = aLen < bLen ? aLen : bLen;
    return conta_ugualiR(a, b, 0, minLen);
}
```
Con `a = {1, 2, 3, 4}` e `b = {1, 5, 3}` il risultato è 2.
:::

::: esercizio difficile Il massimo con la ricorsione dicotomica
Scrivi `massimoDicR(a, left, right)`, che trova il massimo di un intervallo non vuoto di un array **non ordinato** spezzandolo a metà e ricorrendo su tutte e due le metà.
::: soluzione
```c
int massimoDicR(const int a[], const size_t left, const size_t right) {
    if (right - left == 1)
        return a[left];                     // un solo elemento
    else {
        const size_t mid = left + (right - left) / 2;
        const int mSx = massimoDicR(a, left, mid);
        const int mDx = massimoDicR(a, mid, right);
        return mSx > mDx ? mSx : mDx;
    }
}
```
Qui le metà si tengono tutte e due, quindi il punto di mezzo non si salta: sinistra `[left, mid)`, destra `[mid, right)`. Le chiamate formano un albero, ma senza ripetizioni: ogni elemento viene guardato una volta sola. Sull'array `{7, 3, 9, 1, 8}` il risultato è 9, con nove chiamate.
:::

## Domande di ripasso

::: domanda Quali sono i tre modi di ricorrere su un array?
Con un indice su un intervallo fisso, con un intervallo che si accorcia di un elemento, e dimezzando l'intervallo.
:::

::: domanda Qual è il caso base di una ricorsione con l'intervallo?
`left >= right`: l'intervallo è vuoto. Si restituisce il valore che non cambia il risultato.
:::

::: domanda Come si scorrono due array fino alla lunghezza massima?
Con un caso base in cui sono finiti tutti e due, e tre casi nel passo: finito il secondo, finito il primo, coppia presente. L'indice si controlla prima di leggere.
:::

::: domanda Perché la ricerca binaria vuole un array ordinato?
Perché dal confronto con l'elemento di mezzo deve poter decidere quale metà scartare.
:::

::: domanda Come lavora `trova_coppia`?
Guarda i due estremi dell'intervallo: se la somma è troppo piccola toglie il primo, se è troppo grande toglie l'ultimo.
:::

::: domanda Che differenza c'è tra ricorsione lineare e non lineare?
Nella lineare ogni chiamata ne fa al massimo una, e le chiamate formano una catena. Nella non lineare ne fa più di una, e formano un albero.
:::

## Glossario

```glossario
Intervallo semiaperto | Un tratto di posizioni con il primo estremo compreso e il secondo escluso.
Involucro | La funzione senza parametri in più, che chiama la ricorsiva con i valori di partenza.
Ricorsione dicotomica | Ricorsione in cui l'intervallo viene diviso a metà a ogni chiamata.
Ricerca binaria | Ricerca in un array ordinato che scarta metà intervallo a ogni passo.
Epsilon | La soglia di precisione: ci si ferma quando l'intervallo è più stretto.
Ricorsione lineare | Ricorsione in cui ogni chiamata ne fa al massimo un'altra.
Ricorsione non lineare | Ricorsione in cui una chiamata ne fa più di una: le chiamate formano un albero.
Permutazione | Uno dei modi di mettere in ordine gli stessi elementi.
```

## Checklist

```checklist
- So scrivere una funzione ricorsiva con l'intervallo, accorciandolo da sinistra o da destra.
- So scegliere il valore del caso base per somma, conteggio, minimo, «tutti» ed «esiste».
- So scorrere due array fino alla lunghezza minima e fino alla massima.
- So scrivere la ricerca binaria ricorsiva e seguirne le chiamate su un esempio.
- So risolvere la somma di due guardando i due estremi.
- So dimezzare un intervallo di numeri reali fino a una soglia.
- So scrivere due funzioni ricorsive, una sulle righe e una sugli elementi, per una matrice.
- So spiegare perché Fibonacci e le permutazioni fanno così tante chiamate.
```

## Fonti

- Slide «Ricorsione (parte 2)», Lezione nº 10 di laboratorio, Programmazione I, canale B, A.A. 2026/27 (18 pagine), e «codice iniziale10» (`01_ricorsioni.c`, `02_coppieR.c`, `05_sqrtR.c`, `06_matriciR.c`, `07_fibonacci_vis.c`, `08_permutazioni.c`), dal Moodle del corso.
- Testi degli esercizi CodeRunner «Ricerca binaria» e «Somma di due»: laboratorio 2025/26, che ha gli stessi nomi. Quelli del 2026/27 possono essere diversi.
- Le soluzioni sono mie. Compilate con `gcc -std=c17 -Wall -Werror` (gcc 16.1) ed eseguite: 40 test su 40 per `01_ricorsioni.c`, 24 su 24 per `02_coppieR.c`, 14 su 14 per `05_sqrtR.c`, i sei risultati attesi di `06_matriciR.c`. `ricerca_binaria` e `trova_coppia` confrontate con la ricerca diretta su 200 000 array a caso.
