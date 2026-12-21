---
corso: PROG1
lezione: S12
tipo: riassunto
titolo: "Settimana 12: ricorsione con intervalli e ricorsione dicotomica"
data: 2026-12-15
docenti: Elvio Amparore
sopratitolo: Riassunto settimanale · Programmazione I · Canale B · 14/12 – 18/12/2026
descrizione: >-
  Riassunto della settimana 12 di Programmazione I (canale B): il laboratorio 10 sulla ricorsione con intervalli
  semiaperti, le coppie di array, la ricerca binaria ricorsiva, la somma di due, la radice quadrata per
  dimezzamenti, le matrici e la ricorsione non lineare.
lede: >-
  La settimana del secondo laboratorio sulla ricorsione. Fin qui ogni chiamata toglieva un elemento; da qui in
  poi può toglierne metà. È il passo che separa una funzione che fa un milione di chiamate da una che ne fa venti.
materiale: slide
scheda:
  Lezioni: "[Lab10](Lab10_ricorsione_2.html) lun 14/12 (turno B2)"
  Tempo di ripasso: 35 minuti
fonte: >-
  Gli appunti del laboratorio 10 di Programmazione I (canale B), scritti sulle slide e sul codice di partenza del
  laboratorio
appunti_html: appunti/PROG1/riassunto_settimana_12.html
genera_html: true
---

## In breve

- Una funzione ricorsiva su un array può lavorare su un **intervallo semiaperto** `[left, right)`: `left` compreso, `right` escluso. Il caso base è l'intervallo vuoto, `left >= right`.
- Sull'intervallo vuoto si restituisce il valore che non cambia il risultato: 0 per una somma o un conteggio, `true` per «tutti», `false` per «esiste», `INT_MAX` per un minimo.
- Con **due array** si decide prima se fermarsi alla lunghezza minima o arrivare alla massima. Nel secondo caso il passo ha tre casi, e l'indice si controlla prima di leggere.
- La **ricorsione dicotomica** dimezza l'intervallo. La ricerca binaria tiene una metà sola e vuole un array ordinato.
- Su una **matrice** servono due funzioni ricorsive: una sulle righe, che chiama l'altra sugli elementi di ogni riga.
- Una ricorsione **non lineare** fa più chiamate per volta: le chiamate formano un albero e crescono in fretta.

> [!NOTA] Le lezioni della settimana
> Il laboratorio 10 è di lunedì 14/12 per il turno B2; il turno B1 è indietro di una settimana per la festa dell'8/12 e dal calendario lo recupera martedì 22/12. Nel calendario ci sono anche due ore di teoria, martedì 15 e mercoledì 16/12: sul Moodle del corso c'è la registrazione di martedì 15, ma nella sezione della settimana non ci sono slide nuove, e che cosa è stato fatto non lo so. Sul Moodle è comparsa una sezione «Preparazione all'Esame» con cinque gruppi di esercizi: iterativi, ricorsivi, heap, modello della memoria, invarianti.

## Lab10 · Intervalli e coppie di array (lun 14/12)

La ricorsione del Lab09 usava un indice che sale; qui lo stesso lavoro si fa con un intervallo che si accorcia.

**L'intervallo semiaperto.** `[left, right)` ha `right - left` elementi. Si può accorciare da sinistra, lavorando su `a[left]`, o da destra, lavorando su `a[right - 1]`.

```c
#include <stdio.h>
#include <stdbool.h>

// somma degli elementi di a[] nell'intervallo [left, right)
int sommaR(const int a[], const size_t left, const size_t right) {
    if (left >= right)
        return 0;                               // intervallo vuoto
    else
        return a[left] + sommaR(a, left + 1, right);
}

int somma(const size_t aLen, const int a[]) {   // involucro
    return sommaR(a, 0, aLen);
}
```

Sull'array `{3, 1, 4, 1, 5}`, `sommaR(a, 1, 4)` somma le posizioni 1, 2 e 3: il risultato è 6.

Cambiando due cose si ottengono le altre funzioni del laboratorio:

| Domanda | Intervallo vuoto | Nel passo |
|---|---|---|
| somma, conteggio | 0 | elemento più chiamata |
| minimo | `INT_MAX` | il minore tra elemento e chiamata |
| «esiste» | `false` | test sull'elemento, oppure la chiamata |
| «tutti» | `true` | test sull'elemento, e la chiamata |

**Due array insieme.** Fino alla **lunghezza minima** l'involucro calcola il minimo delle due lunghezze e la ricorsiva vede solo coppie complete. Fino alla **lunghezza massima** il caso base è «finiti tutti e due», e il passo distingue tre casi:

```c
int max(int a, int b) {
    return (a > b) ? a : b;
}

// somma, posizione per posizione, del più grande dei due elementi
int max_sumR(const size_t aLen, const int a[],
             const size_t bLen, const int b[], const size_t i) {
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

Con `a = {1, 8}` e `b = {6, 2, 3, 4}` il risultato è $6 + 8 + 3 + 4 = 21$.

::: prova Che cosa restituisce sull'intervallo vuoto una funzione che conta i multipli di 5? E una che risponde a «tutti gli elementi sono positivi»?
La prima 0: non c'è niente da contare. La seconda `true`: nessun elemento smentisce la frase.
:::

> [!RICORDA]
> - `[left, right)`: caso base `left >= right`, involucro su `[0, aLen)`.
> - L'ultimo elemento dell'intervallo è `a[right - 1]`.
> - Due array fino alla lunghezza massima: tre casi, e prima il controllo sull'indice.

## Lab10 · Ricorsione dicotomica e non lineare

Dimezzare l'intervallo invece di accorciarlo di uno cambia il numero delle chiamate: da tante quanti gli elementi a tante quante le volte che si può dimezzare.

**Ricerca binaria ricorsiva.** In un array ordinato si guarda l'elemento di mezzo e si tiene la metà dove il valore può stare.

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

Sull'array `{2, 3, 5, 7, 11, 13, 17, 19}` la ricerca di 13 fa tre chiamate:

| Chiamata | Intervallo | `mid` | `a[mid]` | Mossa |
|---|---|---|---|---|
| 1 | `[0, 8)` | 4 | 11 | minore di 13: metà destra |
| 2 | `[5, 8)` | 6 | 17 | maggiore di 13: metà sinistra |
| 3 | `[5, 6)` | 5 | 13 | trovato |

A destra si riparte da `mid + 1`: con `mid` la ricorsione può non finire.

**Somma di due.** In un array ordinato, per trovare due elementi con una somma data si guardano i due estremi: se la somma è troppo piccola si toglie il primo, se è troppo grande l'ultimo. Sull'array `{1, 2, 4, 7, 11}` con somma 9: $1 + 11 = 12$ è troppo, $1 + 7 = 8$ è poco, $2 + 7 = 9$ va bene, con gli indici 1 e 3.

**Radice quadrata.** Lo stesso dimezzamento su un intervallo di numeri reali: se il quadrato del punto di mezzo supera `n` si tiene la metà sinistra, altrimenti la destra. Ci si ferma quando l'intervallo è più stretto di una soglia.

**Matrici.** Una funzione ricorsiva scorre le righe; per ogni riga ne chiama un'altra, che scorre gli elementi. Per la seconda la riga `mat[i]` è un array lungo `cols`.

**Ricorsione non lineare.** `fibonacci(n)` chiama se stessa due volte: le chiamate formano un albero.

```grafico
titolo: Le chiamate di fib(4): ogni chiamata ne fa due, tranne i casi base in basso. Sono 9 in tutto, e fib(2) viene calcolata due volte
x: 0 12
y: 0 8.4
assi: no
griglia: no
proporzioni: libere
testo: 6 7.6 | accento | "fib(4)"
testo: 3.4 5.6 | blu | "fib(3)"
testo: 9 5.6 | blu | "fib(2)"
testo: 1.8 3.6 | blu | "fib(2)"
testo: 4.9 3.6 | grigio | "fib(1)"
testo: 8 3.6 | grigio | "fib(1)"
testo: 10.4 3.6 | grigio | "fib(0)"
testo: 0.9 1.6 | grigio | "fib(1)"
testo: 2.9 1.6 | grigio | "fib(0)"
segmento: 5.6 7.2 3.8 6 | grigio
segmento: 6.4 7.2 8.6 6 | grigio
segmento: 3 5.2 2.1 4 | grigio
segmento: 3.8 5.2 4.6 4 | grigio
segmento: 8.7 5.2 8.2 4 | grigio
segmento: 9.4 5.2 10.2 4 | grigio
segmento: 1.6 3.2 1.1 2 | grigio
segmento: 2.1 3.2 2.7 2 | grigio
```

Per `fib(5)` le chiamate sono 15, per `fib(6)` sono 25. Il programma che stampa le permutazioni di una stringa fa ancora di più: 65 chiamate per quattro caratteri. Usa un ciclo dentro la funzione ricorsiva, che all'esame non è ammesso.

::: prova Sull'array `{2, 3, 5, 7, 11, 13, 17, 19}`, quante chiamate fa `ricerca_binaria` cercando 4, che non c'è?
Quattro: `[0, 8)` con 11, `[0, 4)` con 5, `[0, 2)` con 3, che è minore di 4, e infine `[2, 2)`, vuoto.
:::

> [!RICORDA]
> - Ricerca binaria: array ordinato, casi base «vuoto» e «trovato», metà `[mid + 1, right)` oppure `[left, mid)`.
> - Somma di due: i due estremi, e si toglie quello che non può servire.
> - Ricorsione non lineare: più chiamate per volta, un albero.

## Verso l'esame

- **Esercizio ricorsivo al PC**: involucro `e2` e funzione `e2R`, senza cicli. Il testo dice il tipo di ricorsione: con indice, con intervallo o dicotomica.
- **Dicotomica su un array non ordinato**: si ricorre su **tutte e due** le metà e si combinano i risultati, come nel pre-esame 2023/24 della [11A](11A_ricerca_binaria.html). In quel caso le metà sono `[left, mid)` e `[mid, right)`, senza saltare `mid`.
- **Un risultato in più** si restituisce attraverso un puntatore, come `*pIndice`.
- Prova sempre l'array vuoto e quello con un elemento: sono i casi in cui i casi base sbagliati si vedono.

## Domande di ripasso

::: domanda Quanti elementi ha l'intervallo `[left, right)`, e quando è vuoto?
Ne ha `right - left`. È vuoto quando `left` e `right` coincidono.
:::

::: domanda Che cosa restituisce sull'intervallo vuoto una funzione «esiste»? E una «tutti»?
`false` la prima, `true` la seconda.
:::

::: domanda Come si scorrono due array fino alla lunghezza massima?
Caso base quando sono finiti tutti e due; nel passo tre casi: finito il secondo, finito il primo, coppia presente.
:::

::: domanda Perché nella ricerca binaria la metà destra parte da `mid + 1`?
Perché l'elemento di mezzo è già stato guardato, e con `mid` un intervallo di un elemento non si accorcerebbe mai.
:::

::: domanda Come si trova una coppia con una somma data in un array ordinato?
Si guardano i due estremi: somma troppo piccola, via il primo; troppo grande, via l'ultimo.
:::

::: domanda Che cos'è una ricorsione non lineare?
Una ricorsione in cui una chiamata ne fa più di una: le chiamate formano un albero.
:::

## Quiz d'esame

L'esame di Programmazione I ha esercizi al PC. Queste domande sono **sul modello** degli esercizi del laboratorio 10, con il codice di questo riassunto: l'ho compilato con gcc 16.1 e `-Wall -Werror` ed eseguito, e i numeri sono quelli stampati dal programma. I testi degli esercizi «Preparazione all'Esame» del Moodle chiedono il login e non li ho.

```quiz
D: Con la funzione `sommaR` di questo riassunto e l'array `{3, 1, 4, 1, 5}`, quanto vale `sommaR(a, 1, 4)`?
N: 6
= L'intervallo `[1, 4)` comprende le posizioni 1, 2 e 3: $1 + 4 + 1 = 6$. La posizione 4 è esclusa.

D: Una funzione ricorsiva con l'intervallo risponde a «esiste un elemento negativo?». Qual è la riga giusta per il caso base?
+ `if (left >= right) return false;`
- `if (left >= right) return true;`
- `if (left == 0) return false;`
- `if (a[left] < 0) return false;`
- `if (left > right) return a[left] < 0;`
= In un intervallo vuoto non c'è nessun elemento, quindi nemmeno uno negativo. La più insidiosa è quella con `true`: ogni catena di chiamate finisce sull'intervallo vuoto, e la funzione risponderebbe sempre `true`.

D: Con `max_sumR` di questo riassunto, `a = {1, 8}` e `b = {6, 2, 3, 4}`, quanto vale `max_sumR(2, a, 4, b, 0)`?
N: 21
= Posizione 0: il più grande tra 1 e 6 è 6. Posizione 1: tra 8 e 2 è 8. Posizioni 2 e 3: resta solo `b`, con 3 e 4. $6 + 8 + 3 + 4 = 21$.

D: Sull'array ordinato `{2, 3, 5, 7, 11, 13, 17, 19}`, quante chiamate fa `ricerca_binaria` di questo riassunto cercando 4 nell'intervallo `[0, 8)`?
+ 4
- 3
- 8
- 2
- 1
= Guarda 11, poi 5, poi 3, e la quarta chiamata trova l'intervallo vuoto. La più insidiosa è 3: sono gli elementi guardati, ma serve una chiamata in più per accorgersi che l'intervallo è finito.

D: Sull'array ordinato `{1, 2, 4, 7, 11}` si cercano due elementi con somma 9 guardando i due estremi dell'intervallo. Quali indici vengono trovati?
+ 1 e 3
- 0 e 4
- 2 e 3
- 0 e 3
- nessuno: la coppia non esiste
= $1 + 11 = 12$ è troppo grande: via 11. $1 + 7 = 8$ è troppo piccola: via 1. $2 + 7 = 9$: gli elementi sono nelle posizioni 1 e 3. La più insidiosa è «0 e 3»: sono gli estremi della seconda chiamata, che sommano 8.

D: Quante chiamate fa in tutto `fibonacci(5)`, contando la prima, con la definizione ricorsiva che chiama `fibonacci(n - 1)` e `fibonacci(n - 2)` e ha come casi base `n <= 1`?
N: 15
= Le chiamate di `fibonacci(n)` sono una, più quelle di `n - 1`, più quelle di `n - 2`: 1 e 1 per i casi base, poi 3, 5, 9 e 15.

D: Quale di queste cose NON è ammessa in una funzione ricorsiva all'esame?
+ un ciclo `for` dentro la funzione
- due `return`, una nel caso base e una nel passo
- un parametro puntatore per restituire un secondo risultato
- una funzione involucro che la chiama
- una chiamata a un'altra funzione ricorsiva
= Le regole d'esame vietano i cicli nelle funzioni ricorsive. La più insidiosa è «due `return`»: la regola della `return` unica vale per le funzioni iterative, e nelle slide le funzioni ricorsive ne hanno una per ramo.
```

## Fonti

- Gli appunti del laboratorio [Lab10](Lab10_ricorsione_2.html), scritti sulle slide «Ricorsione (parte 2)» e sul codice di partenza del laboratorio del canale B di Programmazione I (A.A. 2026/27).
- Date e avvisi dal Moodle del corso e dal calendario ufficiale del canale B.
- Il codice è mio, compilato con gcc 16.1 (`-Wall -Werror`) ed eseguito: risultati e numero di chiamate sono quelli stampati dal programma.
