---
corso: FDA
lezione: "33"
titolo: "Principio del minimo; ripasso di induzione e invarianti"
data: 2026-12-18
docenti: Stefano Berardi
sopratitolo: Canale B · Lezione 33 · Libro, parte 2, §2.5 e ripasso dei §2.4–2.5
descrizione: >-
  Appunti della lezione 33 di Fondamenti dell'Informatica (canale B): il principio del minimo, o del buon
  ordinamento, il teorema di quoziente e resto dimostrato con il minimo, il metodo del minimo controesempio, il legame
  con l'induzione, e un ripasso di induzione, induzione forte e invarianti di ciclo con il quiz delle simulazioni
  d'esame letto voce per voce.
lede: >-
  Ogni insieme non vuoto di numeri naturali ha un elemento più piccolo di tutti. Sembra una cosa da niente, ed è un
  modo di dimostrare potente quanto l'induzione. Il resto della lezione rimette in fila induzione, induzione forte e
  invarianti, che all'esame valgono almeno un quiz su nove.
materiale: libro
scheda:
  Libro: Johnsonbaugh, parte 2, §2.5 (principio del buon ordinamento) e ripasso dei §2.4 e §2.5
  Docente: Stefano Berardi · canale B · A.A. 2026/27
  Lezione: prevista per venerdì 18/12, 11–13
  Tempo di studio: 2 ore
fonte: >-
  Diario delle lezioni del canale B (lezione 34 del docente); risposte ufficiali alle domande di ripasso e
  all'esercizio 36 del §2.5 (appendice pubblicata sul Moodle del canale A); simulazioni d'esame 1 e 2 del 2023/24,
  quiz sull'induzione forte e sugli invarianti di ciclo
appunti_html: appunti/FDA/33_principio_minimo_ripasso_induzione_invarianti.html
genera_html: true
---

## In breve

- **Principio del minimo**: ogni insieme non vuoto di interi non negativi ha un elemento minimo. Il libro lo chiama principio del buon ordinamento.
- Non vale per gli interi con il segno, né per le frazioni positive: lì un insieme può scendere senza fermarsi.
- Con il minimo si dimostra il **teorema di quoziente e resto**: dividendo un intero per un intero positivo, quoziente e resto esistono, sono unici, e il resto è più piccolo del divisore.
- Il **minimo controesempio**: per dimostrare che una proprietà vale per tutti i naturali, si suppone che fallisca, si prende il più piccolo numero per cui fallisce e si arriva a una contraddizione.
- Principio del minimo, induzione e induzione forte sono tre forme della stessa idea.
- **Ripasso**: induzione in tre mosse (base, ipotesi, passo); induzione forte quando serve più del caso precedente; invariante di ciclo in tre controlli (prima del ciclo, dopo un giro, all'uscita).

> [!CANALI]
> **Canale B.** È la lezione 34 del docente, la 33 di questi appunti, di venerdì 18/12, dalle 11 alle 13: l'ultima prima delle vacanze. L'ho scritta **prima** della lezione, sul diario pubblicato in anticipo: «Principio del Minimo. Ripasso sulle Lezioni 19-22, ovvero: prove per induzione e invarianti. Esempio di un quiz su tali argomenti». Le lezioni 19–22 del docente sono, in questi appunti, la [18](18_induzione.html), la [19](19_induzione_forte.html), la [20](20_invarianti_potenza_veloce.html) e la [21](21_invarianti_vettori_somma_zeri.html): il ripasso rimanda lì per i dettagli.
>
> **Canali A e C.** Il libro e l'esame sono gli stessi.
>
> **Che cosa ho usato.** Il libro Pearson non ce l'ho. L'enunciato del principio e quello del teorema di quoziente e resto sono le risposte ufficiali alle domande di ripasso 2 e 3 del §2.5; la dimostrazione che il principio segue dall'induzione è la risposta all'esercizio 36. Quale quiz il docente userà come esempio non lo so: ho messo quello delle simulazioni del 2023/24. I cicli di questa lezione li ho provati in C, con le asserzioni.

## Il principio del minimo (libro, §2.5)

Prendi un sacchetto di tessere con sopra dei numeri naturali: 0, 1, 2, 3… Se nel sacchetto c'è almeno una tessera, tra tutte ce n'è una con il numero più piccolo. Vale anche se le tessere sono infinite: cerchi lo 0, se non c'è cerchi l'1, poi il 2, e prima o poi ne trovi una, perché almeno una c'è.

> [!PROP] Principio del minimo, o del buon ordinamento (libro, §2.5, domanda di ripasso 2)
> Ogni insieme non vuoto di interi non negativi ha un elemento minimo.

**Come si legge.** «Elemento minimo» vuol dire: un elemento dell'insieme che è minore o uguale a tutti gli altri elementi dell'insieme. Le due condizioni dell'enunciato servono tutte e due.

- *Non vuoto*: l'insieme vuoto non ha nessun elemento, quindi nemmeno un minimo.
- *Interi non negativi*: con altri numeri il principio è falso. L'insieme di tutti gli interi non ha un minimo, perché sotto ogni intero ce n'è un altro. L'insieme delle frazioni positive non ha un minimo, perché la metà di una frazione positiva è una frazione positiva più piccola.

Per i naturali, invece, sotto un numero dato c'è solo un numero **finito** di candidati: è questo che impedisce di scendere per sempre.

```grafico
titolo: L'insieme dei numeri della forma $23 - 5k$ che non sono negativi: 23, 18, 13, 8 e 3. È un insieme non vuoto di naturali, quindi ha un minimo: è 3, in ambra. Togliendo ancora 5 si andrebbe sotto zero
x: 0 10
y: 0.4 4.3
assi: no
griglia: no
poligono: 0.6 2.1 2.2 2.1 2.2 3.1 0.6 3.1 | ambra | pieno
testo: 1.4 2.6 | ambra | "3"
poligono: 2.4 2.1 4.0 2.1 4.0 3.1 2.4 3.1 | blu
testo: 3.2 2.6 | blu | "8"
poligono: 4.2 2.1 5.8 2.1 5.8 3.1 4.2 3.1 | blu
testo: 5.0 2.6 | blu | "13"
poligono: 6.0 2.1 7.6 2.1 7.6 3.1 6.0 3.1 | blu
testo: 6.8 2.6 | blu | "18"
poligono: 7.8 2.1 9.4 2.1 9.4 3.1 7.8 3.1 | blu
testo: 8.6 2.6 | blu | "23"
freccia: 1.4 1.2 1.4 2.0 | accento
testo: 1.6 0.8 | accento | "minimo"
testo: 5.9 3.7 | grigio | "si scende di 5 alla volta ←"
```

::: prova Quali di questi insiemi hanno un minimo, per il principio? Gli interi pari maggiori di 100; gli interi negativi; i numeri naturali $n$ per cui $n^2 > 50$.
Il primo sì, ed è 102. Il secondo non è un insieme di interi non negativi, e infatti non ha minimo. Il terzo sì: non è vuoto, perché contiene 8, e il minimo è proprio 8, dato che $7^2 = 49$.
:::

> [!RICORDA]
> - Ogni insieme non vuoto di naturali ha un minimo.
> - Falso per gli interi con segno e per le frazioni positive.
> - Per usarlo: controlla che l'insieme sia non vuoto e fatto di naturali.

## Il minimo al lavoro: quoziente e resto

Dividendo 23 per 5 si ottiene 4 con il resto di 3. Che un quoziente e un resto esistano sempre, e che siano unici, è un teorema, e si dimostra con il minimo.

> [!TEOREMA] Quoziente e resto (libro, §2.5, domanda di ripasso 3)
> Se $d$ e $n$ sono interi, con $d > 0$, esistono e sono unici due interi $q$ (quoziente) e $r$ (resto) con $n = dq + r$ e $0 \le r < d$.

**Come si legge.** Qualunque intero $n$ si scrive come un multiplo di $d$ più un avanzo, e l'avanzo è un numero da 0 a $d - 1$. Per $n = 23$ e $d = 5$: $23 = 5 \cdot 4 + 3$.

**L'idea della dimostrazione**, per $n$ non negativo. Da $n$ si toglie $d$ più volte, finché si può senza andare sotto zero: $n$, $n - d$, $n - 2d$… I numeri non negativi di questa lista formano un insieme di naturali, che non è vuoto perché contiene $n$. Per il principio del minimo ha un elemento minimo: lo si chiama $r$, e $r = n - dq$ per un certo $q$.

Resta da vedere che $r < d$. Se fosse $r \ge d$, allora $r - d$ sarebbe ancora non negativo e ancora nella lista, perché $r - d = n - d(q + 1)$. Ma è più piccolo di $r$, che era il minimo: impossibile. Quindi $0 \le r < d$.

Nel disegno di prima c'è proprio questo conto: la lista è 23, 18, 13, 8, 3, il minimo è 3, e togliere ancora 5 non si può.

Il principio qui dà l'**esistenza** di un numero senza che lo si calcoli: «il più piccolo che…» esiste, e tanto basta per ragionarci sopra.

::: prova Scrivi la lista dei numeri non negativi della forma $17 - 6k$. Quali sono il minimo, il quoziente e il resto della divisione di 17 per 6?
17, 11, 5. Il minimo è 5, ottenuto con $k = 2$: quoziente 2, resto 5. Infatti $17 = 6 \cdot 2 + 5$.
:::

> [!RICORDA]
> - $n = dq + r$ con $0 \le r < d$: $q$ e $r$ esistono e sono unici.
> - Il resto è il minimo dei numeri non negativi $n - dk$.

## Il minimo controesempio

Il principio diventa un metodo di dimostrazione, parente stretto della prova per assurdo della [lezione 16](16_dimostrazioni_per_assurdo.html).

> [!METODO] Dimostrare con il minimo controesempio
> Per dimostrare che una proprietà vale per tutti i naturali da un certo punto in poi:
>
> 1. supponi, per assurdo, che ci sia almeno un numero per cui **non** vale;
> 2. l'insieme dei numeri per cui non vale è allora non vuoto: per il principio del minimo ha un elemento più piccolo, $m$. È il **minimo controesempio**;
> 3. usa il fatto che per tutti i numeri più piccoli di $m$ la proprietà **vale**;
> 4. ricava che allora vale anche per $m$, oppure che esiste un controesempio ancora più piccolo: in tutti e due i casi è una contraddizione.

**Esempio svolto.** Ogni intero maggiore o uguale a 2 è primo oppure è un prodotto di primi.

1. Supponiamo che non sia così: c'è qualche intero da 2 in su che non è primo e non è un prodotto di primi.
2. Sia $m$ il più piccolo.
3. $m$ non è primo, quindi si scrive $m = a \cdot b$ con $a$ e $b$ tutti e due compresi tra 2 e $m - 1$.
4. $a$ e $b$ sono più piccoli di $m$, che era il minimo controesempio: per loro la proprietà vale. Ognuno dei due è primo o prodotto di primi.
5. Allora $m = a \cdot b$ è un prodotto di primi. Contraddizione con la scelta di $m$.

È la stessa dimostrazione che nella [lezione 19](19_induzione_forte.html) si farebbe con l'induzione forte: al passo 4, al posto di «sono più piccoli del minimo controesempio», si direbbe «per l'ipotesi induttiva».

::: prova In una dimostrazione con il minimo controesempio $m$, che cosa si sa dei numeri minori di $m$? E di quelli maggiori?
Per quelli minori, dal punto di partenza fino a $m - 1$, la proprietà vale: altrimenti $m$ non sarebbe il minimo. Di quelli maggiori non si sa niente.
:::

> [!RICORDA]
> - Minimo controesempio: il più piccolo numero per cui la proprietà fallisce.
> - Sotto di lui la proprietà vale: è l'equivalente dell'ipotesi induttiva forte.
> - Si chiude con una contraddizione.

## Minimo e induzione: la stessa idea

Il principio del minimo, il principio di induzione e l'induzione forte si ricavano l'uno dall'altro: chi ne accetta uno ha anche gli altri due.

| | Che cosa si assume | Che cosa si conclude |
|---|---|---|
| Induzione | vale per il primo; se vale per $n$, vale per $n + 1$ | vale per tutti |
| Induzione forte | vale per il primo; se vale per tutti quelli prima di $n$, vale per $n$ | vale per tutti |
| Principio del minimo | un insieme di naturali non è vuoto | ha un elemento minimo |

Dal minimo all'induzione il ragionamento è quello appena visto: se la proprietà non valesse per tutti, ci sarebbe un minimo controesempio; non può essere il primo numero, per il caso base; e non può essere un altro, perché il passo induttivo lo ricaverebbe dal precedente.

> [!DIM] Dall'induzione al principio del minimo (libro, §2.5, esercizio 36)
> Sia $X$ un insieme non vuoto di interi non negativi. Si dimostra per induzione su $n$ questa frase: «se $X$ contiene un elemento minore o uguale a $n$, allora $X$ ha un minimo».
>
> *Caso base*, $n = 0$. Se $X$ contiene un elemento minore o uguale a 0, quell'elemento è 0, perché $X$ è fatto di interi non negativi. E 0 è il minimo di $X$.
>
> *Passo induttivo.* Supponiamo la frase vera per $n$, e che $X$ contenga un elemento minore o uguale a $n + 1$. Due casi. Se $X$ contiene anche un elemento minore o uguale a $n$, ha un minimo per l'ipotesi induttiva. Se non ne contiene, tutti i suoi elementi sono almeno $n + 1$, e uno è minore o uguale a $n + 1$: quindi $n + 1$ sta in $X$ ed è il minimo.
>
> Siccome $X$ non è vuoto, contiene qualche numero $n$, e la frase per quell'$n$ dice che $X$ ha un minimo.

All'esame non viene chiesto di rifare queste dimostrazioni. Serve sapere che cosa dice il principio, per quali insiemi vale, e riconoscere una dimostrazione che lo usa.

::: prova Vero o falso: «Il principio del minimo permette di dimostrare cose che con l'induzione non si possono dimostrare»?
Falso: i due principi si ricavano l'uno dall'altro. Quello che si dimostra con uno si dimostra anche con l'altro; cambia solo la forma del ragionamento.
:::

> [!RICORDA]
> - Induzione, induzione forte e principio del minimo sono equivalenti.
> - Minimo controesempio = induzione forte scritta per assurdo.

## Ripasso: l'induzione in tre mosse

È lo schema della [lezione 18](18_induzione.html), in una pagina.

> [!METODO] Una dimostrazione per induzione
> 1. **Caso base**: controlla la proprietà per il primo valore, facendo il conto.
> 2. **Ipotesi induttiva**: supponi la proprietà vera per un $n$ generico, e scrivila.
> 3. **Passo induttivo**: scrivi la proprietà per $n + 1$, e ricavala usando l'ipotesi.

**Esempio svolto.** La somma dei primi $n$ numeri dispari è $n^2$: $1 + 3 + 5 + \dots + (2n - 1) = n^2$, per ogni $n \ge 1$.

1. *Caso base*, $n = 1$: a sinistra c'è solo 1, a destra $1^2 = 1$.
2. *Ipotesi induttiva*: $1 + 3 + \dots + (2n - 1) = n^2$.
3. *Passo*: il dispari successivo è $2n + 1$. Allora
   $$1 + 3 + \dots + (2n - 1) + (2n + 1) = n^2 + (2n + 1) = (n + 1)^2$$
   Il primo uguale usa l'ipotesi induttiva; il secondo è il quadrato di un binomio.

I tre punti in cui si sbaglia di più: dimenticare il caso base; nel passo, non usare mai l'ipotesi; scrivere come ipotesi «vale per ogni $n$», che è la tesi.

::: prova Nel passo induttivo qui sopra, in quale punto viene usata l'ipotesi induttiva?
Nel primo uguale: la somma fino a $2n - 1$ viene sostituita con $n^2$.
:::

> [!RICORDA]
> - Base, ipotesi, passo.
> - Nel passo l'ipotesi va usata, e va detto dove.

## Ripasso: l'induzione forte

Nella [lezione 19](19_induzione_forte.html) l'ipotesi è più ricca: la proprietà è supposta vera non solo per il numero precedente, ma per **tutti** quelli prima.

**Quando serve.** Quando il caso $n$ si riconduce a un caso più piccolo che non è $n - 1$: a $n - 4$, a $n / 2$, a due fattori qualsiasi.

**Esempio svolto.** Ogni importo da 12 centesimi in su si paga con monete da 4 e da 5.

- *Casi base*: $12 = 4 + 4 + 4$, $13 = 4 + 4 + 5$, $14 = 4 + 5 + 5$, $15 = 5 + 5 + 5$.
- *Passo*, per $n \ge 16$: supponiamo che tutti gli importi da 12 a $n - 1$ si possano pagare. L'importo $n - 4$ è almeno 12 ed è minore di $n$: si può pagare. Aggiungendo una moneta da 4 si paga $n$.

I casi base sono quattro perché il passo torna indietro di 4: i primi quattro importi non hanno un «quattro prima» da cui partire. Gli importi che non si pagano sono 1, 2, 3, 6, 7 e 11: controllato con un programma fino a 60.

Sull'induzione forte le simulazioni del 2023/24 hanno una domanda di teoria, svolta nella lezione 19: delle quattro affermazioni proposte sono vere «può essere sempre usato in sostituzione dell'induzione semplice» e «può essere usato quando è necessario usare l'ipotesi induttiva non solo per il caso immediatamente precedente quello considerato».

::: prova Per dimostrare che ogni importo da 8 in su si paga con monete da 3 e da 5, tornando indietro di 3, quanti casi base servono, e quali?
Tre: 8, 9 e 10. $8 = 3 + 5$, $9 = 3 + 3 + 3$, $10 = 5 + 5$.
:::

> [!RICORDA]
> - Induzione forte: l'ipotesi vale per tutti i valori prima di $n$.
> - Tanti casi base quanto è lungo il salto all'indietro.
> - Può sempre sostituire l'induzione semplice.

## Ripasso: gli invarianti di ciclo

Un **invariante** di un ciclo è un'affermazione sulle variabili che è vera prima del ciclo e resta vera dopo ogni giro. Le lezioni [20](20_invarianti_potenza_veloce.html) e [21](21_invarianti_vettori_somma_zeri.html) lo usano per dimostrare che un programma calcola quello che deve.

```grafico
titolo: I momenti in cui un invariante deve essere vero: prima del ciclo, cioè dopo zero giri, e dopo ogni giro, compreso l'ultimo. All'uscita si sa una cosa in più: la condizione del ciclo è falsa. Invariante e condizione falsa, insieme, danno il risultato
x: 0 10
y: 0.4 4.2
assi: no
griglia: no
poligono: 0.3 2.0 2.3 2.0 2.3 3.0 0.3 3.0 | blu | pieno
testo: 1.3 2.5 | blu | "0 giri"
freccia: 2.35 2.5 2.85 2.5 | grigio
poligono: 2.9 2.0 4.9 2.0 4.9 3.0 2.9 3.0 | blu | pieno
testo: 3.9 2.5 | blu | "1 giro"
freccia: 4.95 2.5 5.45 2.5 | grigio
poligono: 5.5 2.0 7.5 2.0 7.5 3.0 5.5 3.0 | blu | pieno
testo: 6.5 2.5 | blu | "2 giri"
testo: 8.0 2.5 | grigio | "…"
poligono: 8.5 2.0 9.8 2.0 9.8 3.0 8.5 3.0 | verde | pieno
testo: 9.15 2.5 | verde | "fine"
testo: 3.9 3.6 | blu | "l'invariante vale in ogni riquadro"
testo: 5.6 1.2 | verde | "alla fine: anche condizione falsa"
```

> [!METODO] Verificare un invariante
> 1. **Prima del ciclo**: sostituisci i valori iniziali e controlla che l'invariante sia vero.
> 2. **Dopo un giro**: supponi l'invariante vero e la condizione del ciclo vera; esegui il corpo; controlla che l'invariante sia vero con i valori nuovi.
> 3. **All'uscita**: metti insieme l'invariante e la negazione della condizione, e ricava il risultato.
> 4. **Terminazione**: trova una quantità naturale che diminuisce a ogni giro.

**Esempio svolto.** Il ciclo che calcola $2^n$, per $n \ge 0$:

```text
i = 0; p = 1;
while (i < n) {
    p = p * 2;
    i = i + 1;
}
```

Invariante: $p = 2^i$ e $i \le n$.

1. *Prima*: $i = 0$ e $p = 1 = 2^0$; $0 \le n$. Vero.
2. *Dopo un giro*: se $p = 2^i$ e $i < n$, il corpo raddoppia $p$ e aumenta $i$ di uno. Il nuovo $p$ è $2 \cdot 2^i = 2^{i+1}$, cioè 2 elevato al nuovo $i$. E il nuovo $i$ è al più $n$, perché quello vecchio era minore di $n$.
3. *All'uscita*: $i \le n$ per l'invariante e $i \ge n$ perché la condizione è falsa. Quindi $i = n$, e $p = 2^n$.
4. *Terminazione*: $n - i$ è un naturale e cala di uno a ogni giro.

Un punto a cui stare attenti: i punti 1 e 2 sono il caso base e il passo di un'induzione **sul numero di giri**. E un'affermazione può essere vera alla fine senza essere un invariante: $i = n$ è vera all'uscita, ma non prima del ciclo.

::: prova Nel ciclo qui sopra, «$p$ è pari» è un invariante? E «$p \ge 1$»?
«$p$ è pari» no: prima del ciclo $p$ vale 1. «$p \ge 1$» sì: vale all'inizio, e raddoppiare un numero che è almeno 1 dà un numero che è almeno 1.
:::

> [!RICORDA]
> - Invariante: vero dopo zero giri, e dopo ogni giro.
> - Uscita = invariante più condizione falsa.
> - Vero alla fine non vuol dire invariante.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $\min X$ | «minimo di x» | l'elemento di $X$ minore o uguale a tutti gli altri | il minimo di $\{23, 18, 13, 8, 3\}$ è 3 |
| $n = dq + r$ | «enne uguale di per cu più erre» | divisione con quoziente $q$ e resto $r$ | $23 = 5 \cdot 4 + 3$ |
| $0 \le r < d$ | «erre tra zero e di, di escluso» | il resto è più piccolo del divisore | $0 \le 3 < 5$ |
| $m$ | «emme» | il minimo controesempio | il più piccolo numero per cui la proprietà fallisce |
| $1 + \dots + (i - 1)$ | «uno più… più i meno uno» | la somma dei naturali da 1 a $i - 1$; vale 0 se $i = 1$ | per $i = 4$: 6 |

## Verso l'esame

Nelle simulazioni del 2023/24 l'induzione e gli invarianti occupano due domande su nove: una di teoria sull'induzione forte e una, più lunga, in cui si deve dire quali affermazioni sono invarianti di un ciclo. Il principio del minimo, nelle simulazioni che ho, non compare; se compare, è come domanda di teoria: per quali insiemi vale.

### Un quiz d'esame, letto insieme

*Simulazione d'esame 2 del 2023/24.* «Sia n>=0 un intero. Considera il seguente frammento di programma:

```text
i=1
s=0

while(i < n){
   s=s+i
   i++
}

s=s+i
```

Seleziona gli invarianti (= "loop invariant"), cioè le affermazioni vere dopo ogni numero di esecuzioni del corpo del while.» Le voci sono sei: `s==1+...+i`, `i==n`, `s==1+...+n`, `i>=1`, `i<n`, `s==1+...+(i-1)`.

**In pratica chiede**: per ogni affermazione, è vera dopo 0 giri, dopo 1 giro, dopo 2 giri, e così via, per **ogni** $n$? Basta un momento in cui è falsa per scartarla.

Conviene fare una tabella con un valore di $n$, per esempio 4, e guardare le variabili dopo ogni numero di giri:

| Giri fatti | `i` | `s` |
|---|---|---|
| 0 | 1 | 0 |
| 1 | 2 | 1 |
| 2 | 3 | 3 |
| 3 | 4 | 6 |

Dopo il ciclo, l'ultima riga del programma porta `s` a 10.

| Affermazione | Invariante? | Perché |
|---|---|---|
| `s==1+...+i` | **no** | dopo 0 giri `s` vale 0 e la somma fino a `i` vale 1 |
| `i==n` | **no** | dopo 0 giri `i` vale 1, e `n` è 4 |
| `s==1+...+n` | **no** | diventa vera solo dopo l'ultima riga, fuori dal ciclo |
| `i>=1` | **sì** | `i` parte da 1 e può solo crescere |
| `i<n` | **no** | dopo l'ultimo giro `i` vale `n`: è per questo che il ciclo si ferma |
| `s==1+...+(i-1)` | **sì** | dopo 0 giri la somma è vuota e vale 0; ogni giro aggiunge `i` e poi lo aumenta |

Sono le risposte segnate nella copia svolta che ho. Le ho ricontrollate con un programma, per tutti gli $n$ da 0 a 30.

Le due trappole della domanda:

- `s==1+...+i` e `s==1+...+(i-1)` differiscono di un termine. Nel corpo prima si somma `i` e poi lo si aumenta: `s` resta sempre **un passo indietro** rispetto a `i`. È l'istruzione dopo il ciclo, `s=s+i`, a recuperare l'ultimo termine;
- `i<n` è la condizione del ciclo. È vera **dentro** il corpo, ma un invariante deve valere anche dopo l'ultimo giro, quando la condizione è diventata falsa.

Con $n = 0$ il ciclo non parte e il programma finisce con `s` uguale a 1, non a 0: il risultato $1 + \dots + n$ è giusto solo per $n \ge 1$. Le due affermazioni invarianti restano vere anche in quel caso.

> [!METODO] «Quali sono invarianti?»
> 1. Fai la tabella delle variabili dopo 0, 1, 2 giri, per un valore piccolo dei dati.
> 2. Controlla ogni affermazione sulla riga «0 giri»: molte cadono subito.
> 3. Controlla quelle rimaste sull'ultima riga, quella dopo l'ultimo giro: lì cade la condizione del ciclo.
> 4. Per quelle che sopravvivono, ragiona sul corpo: se è vera prima di un giro, lo è dopo?
> 5. Prova anche un caso limite, come il ciclo che non parte mai.

### Errori da evitare

- Applicare il principio del minimo a un insieme che può essere vuoto, o che contiene numeri negativi.
- Scambiare «vero alla fine» con «invariante».
- Considerare invariante la condizione del ciclo.
- Controllare un invariante solo dopo il primo giro, e non prima del ciclo.
- Nell'induzione forte, mettere un solo caso base quando il passo salta indietro di più di uno.

## Quiz

```quiz
D: Che cosa afferma il principio del minimo?
+ ogni insieme non vuoto di interi non negativi ha un elemento minimo
- ogni insieme di interi ha un elemento minimo
- ogni insieme non vuoto di numeri reali positivi ha un elemento minimo
- ogni insieme finito di interi ha un elemento minimo e uno massimo
- ogni insieme di interi non negativi ha un elemento minimo
= Servono tutte e due le condizioni: non vuoto, e fatto di interi non negativi. La più insidiosa è «ogni insieme di interi non negativi ha un elemento minimo»: manca «non vuoto», e l'insieme vuoto non ha un minimo.

D: Quale di questi insiemi non ha un elemento minimo?
+ le frazioni positive
- i numeri naturali dispari
- i multipli positivi di 7
- i numeri naturali maggiori di un milione
- i quadrati dei numeri naturali
= Sotto ogni frazione positiva ce n'è un'altra, per esempio la sua metà. La più insidiosa è «i numeri naturali maggiori di un milione»: è un insieme infinito, ma di naturali e non vuoto, e il suo minimo è 1 000 001.

D: Dividendo 47 per 6 secondo il teorema di quoziente e resto, quanto vale il resto?
N: 5
= $47 = 6 \cdot 7 + 5$, e 5 è compreso tra 0 e 5.

D: In una dimostrazione con il minimo controesempio $m$, che cosa si usa dei numeri più piccoli di $m$?
+ che per loro la proprietà vale
- che per loro la proprietà non vale
- che sono tutti primi
- niente: si ragiona solo su $m$
- che sono in numero infinito
= $m$ è il più piccolo numero per cui la proprietà fallisce, quindi sotto di lui vale. La più insidiosa è «niente: si ragiona solo su $m$»: senza usare i numeri più piccoli non si arriva alla contraddizione.

D: Per dimostrare con l'induzione forte che ogni importo da 12 in su si paga con monete da 4 e da 5, tornando indietro di 4, quanti casi base servono?
N: 4
= 12, 13, 14 e 15: il passo riconduce $n$ a $n - 4$, che deve essere almeno 12.

D: (Simulazione d'esame 2 del 2023/24.) Nel programma con `i=1`, `s=0`, il ciclo `while(i < n){ s=s+i; i++ }` e poi `s=s+i`, quale di queste affermazioni è un invariante del ciclo?
+ `s==1+...+(i-1)`
- `s==1+...+i`
- `s==1+...+n`
- `i==n`
- `i<n`
= Dopo ogni giro `s` contiene la somma dei numeri da 1 a `i-1`: il corpo somma `i` e poi lo aumenta. La più insidiosa è `s==1+...+i`: differisce di un solo termine, ma è falsa già prima del ciclo, quando `s` vale 0 e `i` vale 1.

D: (Simulazione d'esame 2 del 2023/24.) Nello stesso programma, perché `i<n` non è un invariante?
+ perché dopo l'ultimo giro `i` è uguale a `n`
- perché prima del ciclo `i` vale 1
- perché `i` diminuisce a ogni giro
- perché `n` cambia durante il ciclo
- è un invariante: è la condizione del ciclo
= Un invariante deve valere anche all'uscita, e il ciclo esce proprio quando `i<n` diventa falsa. La più insidiosa è «è un invariante: è la condizione del ciclo»: la condizione è vera all'inizio di ogni giro, non dopo l'ultimo.

D: (Simulazione d'esame 1 del 2023/24.) Quale di queste affermazioni sul principio di induzione forte è vera?
+ può essere sempre usato in sostituzione dell'induzione semplice
- serve nei casi in cui l'enunciato non riguarda i numeri interi
- può essere usato per svolgere dimostrazioni sui numeri reali
- richiede sempre più casi base dell'induzione semplice
- vale solo per le proprietà dei numeri primi
= L'ipotesi dell'induzione forte contiene quella dell'induzione semplice: chi può usare la seconda può usare la prima. La più insidiosa è «può essere usato per svolgere dimostrazioni sui numeri reali»: l'induzione, semplice o forte, lavora sugli interi da un certo punto in poi.
```

## Esercizi

::: esercizio base Riscaldamento: trovare il minimo
Per ognuno di questi insiemi di' se il principio del minimo si applica e, se sì, qual è il minimo: i naturali $n$ con $n^2 \ge 30$; i numeri non negativi della forma $40 - 9k$; gli interi minori di 5.
::: soluzione
Il primo: sì, minimo 6, perché $5^2 = 25$ e $6^2 = 36$. Il secondo: sì, la lista è 40, 31, 22, 13, 4 e il minimo è 4. Il terzo: no, contiene numeri negativi, e non ha un minimo.
:::

::: esercizio base Riscaldamento: quoziente e resto
Trova quoziente e resto di 100 diviso 7 e di 6 diviso 9, controllando la condizione sul resto.
::: soluzione
$100 = 7 \cdot 14 + 2$, con $0 \le 2 < 7$. $6 = 9 \cdot 0 + 6$, con $0 \le 6 < 9$: quando il dividendo è più piccolo del divisore il quoziente è 0.
:::

::: esercizio medio Un'induzione da capo
Dimostra per induzione che $n^3 - n$ è divisibile per 3 per ogni $n \ge 0$.
::: soluzione
*Base*, $n = 0$: $0 - 0 = 0$, che è divisibile per 3. *Ipotesi*: $n^3 - n = 3k$ per un intero $k$. *Passo*: $(n + 1)^3 - (n + 1) = n^3 + 3n^2 + 3n + 1 - n - 1 = (n^3 - n) + 3n^2 + 3n = 3k + 3(n^2 + n)$, che è un multiplo di 3. Controllato con un programma fino a 200.
:::

::: esercizio medio Un invariante da verificare
Il ciclo `i = 0; p = 0; while (i != n) { p = p + a; i = i + 1; }` calcola un prodotto, per $n \ge 0$. Trova l'invariante, verificalo nei tre momenti e di' che cosa vale `p` all'uscita.
::: soluzione
Invariante: $p = a \cdot i$. *Prima*: $0 = a \cdot 0$. *Dopo un giro*: il nuovo `p` è $a \cdot i + a = a \cdot (i + 1)$, cioè $a$ per il nuovo `i`. *All'uscita*: la condizione è falsa, quindi $i = n$, e $p = a \cdot n$. Termina perché $n - i$ cala di uno a ogni giro e parte da un valore non negativo. Provato in C con le asserzioni.
:::

::: esercizio esame Come nella simulazione
«Sia n>=0 un intero. Considera il frammento: `i=0`, `p=1`, `while(i < n){ p=p*2; i++ }`. Seleziona gli invarianti: `p==2^i`, `i<n`, `p==2^n`, `i<=n`, `p>=1`, `i==n`.»
::: soluzione
`p==2^i`: sì. `i<n`: no, è falsa dopo l'ultimo giro. `p==2^n`: no, prima del ciclo `p` vale 1. `i<=n`: sì. `p>=1`: sì. `i==n`: no, prima del ciclo `i` vale 0. Con $n = 0$ alcune di quelle scartate sono vere, ma un invariante deve valere per ogni $n$.
:::

::: esercizio difficile Minimo controesempio
Dimostra con il minimo controesempio che ogni importo da 8 centesimi in su si paga con monete da 3 e da 5.
::: soluzione
Supponiamo che esista un importo da 8 in su che non si può pagare, e sia $m$ il più piccolo. Non è 8, 9 o 10: $8 = 3 + 5$, $9 = 3 + 3 + 3$, $10 = 5 + 5$. Quindi $m \ge 11$, e $m - 3 \ge 8$. Siccome $m - 3$ è più piccolo di $m$ ed è almeno 8, si può pagare. Aggiungendo una moneta da 3 si paga $m$: contraddizione.
:::

## Domande di ripasso

::: domanda Che cosa dice il principio del minimo, e per quali insiemi non vale?
Ogni insieme non vuoto di interi non negativi ha un elemento minimo. Non vale per l'insieme vuoto, per gli insiemi che contengono interi negativi senza un limite inferiore, e per le frazioni o i reali positivi.
:::

::: domanda Che cosa dice il teorema di quoziente e resto?
Per $n$ e $d$ interi, con $d$ positivo, esistono e sono unici due interi $q$ e $r$ con $n = dq + r$ e $0 \le r < d$.
:::

::: domanda Come funziona una dimostrazione con il minimo controesempio?
Si suppone che la proprietà fallisca per qualche numero, si prende il più piccolo, si usa che per i numeri sotto di lui la proprietà vale, e si arriva a una contraddizione.
:::

::: domanda Quali sono le tre mosse di una dimostrazione per induzione?
Il caso base, l'ipotesi induttiva scritta per un $n$ generico, e il passo induttivo, in cui si ricava il caso $n + 1$ usando l'ipotesi.
:::

::: domanda Quando un'affermazione è un invariante di un ciclo?
Quando è vera prima del ciclo e, se è vera prima di un giro insieme alla condizione del ciclo, è vera anche dopo. Quindi è vera dopo ogni numero di giri, compreso l'ultimo.
:::

## Glossario

```glossario
Principio del minimo | Ogni insieme non vuoto di interi non negativi ha un elemento minimo. Detto anche principio del buon ordinamento.
Elemento minimo | Elemento di un insieme minore o uguale a tutti gli altri elementi dell'insieme.
Quoziente e resto | I due interi q e r con n = dq + r e 0 ≤ r < d.
Minimo controesempio | Il più piccolo numero per cui una proprietà fallisce; si usa nelle dimostrazioni per assurdo sui naturali.
Induzione | Metodo di dimostrazione: caso base più passo da n a n + 1.
Induzione forte | Induzione in cui l'ipotesi vale per tutti i valori prima di n.
Invariante di ciclo | Affermazione sulle variabili vera prima del ciclo e dopo ogni giro.
Terminazione | Il fatto che un ciclo finisce; si dimostra con una quantità naturale che diminuisce a ogni giro.
```

## Checklist

```checklist
- So enunciare il principio del minimo con le sue due condizioni.
- So dare un esempio di insieme senza minimo.
- So enunciare il teorema di quoziente e resto e trovare q e r.
- So seguire una dimostrazione con il minimo controesempio.
- So scrivere una dimostrazione per induzione in tre mosse.
- So dire quando serve l'induzione forte e quanti casi base mettere.
- So verificare un invariante prima del ciclo, dopo un giro e all'uscita.
- So scartare le affermazioni che non sono invarianti con una tabella dei giri.
```

## Fonti

- Diario delle lezioni del canale B, lezione 34 del docente: «Principio del Minimo. Ripasso sulle Lezioni 19-22, ovvero: prove per induzione e invarianti. Esempio di un quiz su tali argomenti».
- R. Johnsonbaugh, *Discrete Mathematics*, nella seconda parte del libro del corso (Pearson, 2026), §2.5. Il libro non l'ho: l'enunciato del principio e quello del teorema di quoziente e resto sono le risposte ufficiali alle domande di ripasso 2 e 3, e la dimostrazione nel riquadro chiuso è la risposta all'esercizio 36, nell'appendice pubblicata sul Moodle del canale A.
- Simulazioni d'esame 1 e 2 del 2023/24, dalle copie svolte a mano di uno studente: quiz sugli invarianti di ciclo (testo completo e risposte) e domanda sull'induzione forte. Le risposte del quiz sugli invarianti sono ricontrollate con un programma.
