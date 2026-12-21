---
corso: MDAG
modulo: AG
lezione: S12
tipo: riassunto
titolo: "Settimana 12 (AG): il teorema spettrale"
data: 2026-12-15
docenti: Reto Buzano e Marco Radeschi
sopratitolo: Riassunto settimanale · Algebra lineare e Geometria · Canali A, B e C · 14/12 – 18/12/2026
descrizione: >-
  Riassunto della settimana 12 di Algebra lineare e Geometria: il teorema spettrale, la versione con le matrici
  simmetriche e ortogonali, il metodo per trovare una base ortonormale di autovettori, con sei domande costruite
  sui problemi veri degli appelli.
lede: >-
  L'ultima lezione delle dispense risponde a una domanda sola: quando una matrice ha una base di autovettori
  perpendicolari tra loro e lunghi 1. Per le matrici reali la risposta si vede a occhio: quando è simmetrica.
materiale: dispense
scheda:
  Lezioni: "[L26](L26_teorema_spettrale_2.html) mar 15/12"
  Dispense: Buzano e Radeschi, lezione 26, pp. 134–138
  Tempo di ripasso: 30 minuti
fonte: >-
  Gli appunti della lezione L26 di Algebra lineare e Geometria, scritti sulle dispense 2026 di Buzano e Radeschi;
  appelli del 15/01/2026 (problema 11) e del 05/02/2026 (problema 12)
appunti_html: appunti/MDAG/riassunto_settimana_12_AG.html
genera_html: true
---

## In breve

- Una matrice diagonalizzabile ha una base di autovettori. Il **teorema spettrale** dice quando quella base si può scegliere **ortonormale**: vettori perpendicolari tra loro e lunghi 1.
- Succede esattamente quando l'applicazione è **autoaggiunta** e gli autovalori sono reali. Per una matrice reale, con il prodotto scalare di sempre: quando è **simmetrica**.
- Una matrice reale simmetrica ha **tutti gli autovalori reali** ed è sempre diagonalizzabile.
- Gli autovettori di autovalori **diversi** di una matrice simmetrica sono già perpendicolari.
- Messi in colonna i vettori della base ortonormale si ottiene una matrice **ortogonale**, la cui inversa è la trasposta.
- Nei problemi d'esame con un parametro si calcola la trasposta meno la matrice: i valori che la annullano sono quelli per cui la base ortonormale di autovettori esiste.

> [!NOTA] Le lezioni della settimana
> Nel canale B le ore di Algebra lineare sono state tre: martedì 15, mercoledì 16 e giovedì 17/12 (dal calendario ufficiale). Le dispense hanno una lezione per incontro e la L26 è l'ultima: l'ho messa al 15/12. Le altre due ore sono rimaste per esercizi e ripasso; che cosa è stato fatto in aula non lo so.

## L26 · Il teorema spettrale (mar 15/12)

Gli autovettori di una matrice qualsiasi stanno su rette messe come capita; quelli di una matrice simmetrica stanno su rette perpendicolari.

**Due matrici a confronto.** Hanno tutte e due autovalori 3 e 1.

- La matrice simmetrica con righe $(2, 1)$ e $(1, 2)$ ha autovettori $(1, 1)$ e $(1, -1)$. Il loro prodotto scalare è $1 - 1 = 0$: sono perpendicolari.
- La matrice con righe $(3, 1)$ e $(0, 1)$ ha autovettori $(1, 0)$ e $(-1, 2)$. Il loro prodotto scalare è $-1$: non lo sono.

```grafico
titolo: La matrice simmetrica con righe (2, 1) e (1, 2) allunga di 3 la retta di (1, 1) e lascia ferma quella di (1, −1). Le due rette sono perpendicolari
x: -3.5 3.5
y: -3 3.5
retta: 0 0 1 1 | accento | tratteggio
retta: 0 0 1 -1 | viola | tratteggio
vettore: 3 3 | accento | sottile | $(3, 3)$ | so
vettore: 1 1 | accento | spesso | $(1, 1)$ | no
vettore: 1 -1 | viola | spesso | $(1, -1)$ | e
```

**Il teorema.** Un endomorfismo è autoaggiunto esattamente quando ha una base ortonormale di autovettori e tutti i suoi autovalori sono reali (teorema 26.1). Vale con i vettori reali e con quelli complessi.

**Con i complessi la condizione sugli autovalori serve.** L'applicazione di $\C^2$ che manda $(x, y)$ in $(ix, y)$ ha una base ortonormale di autovettori, la base canonica, ma non è autoaggiunta: l'autovalore $i$ non è reale.

**Con le matrici reali** (corollario 26.2) tre fatti vanno sempre insieme:

1. $A$ è simmetrica;
2. c'è una base ortonormale di autovettori;
3. c'è una matrice ortogonale $M$ con ${}^tM A M$ diagonale.

Una matrice **ortogonale** ha per colonne una base ortonormale, e la sua inversa è la trasposta: per questo nel punto 3 non c'è nessuna inversa da calcolare.

**Due conseguenze da ricordare.** Una matrice reale simmetrica ha solo autovalori reali: lo garantisce il teorema, prima ancora di calcolare il polinomio caratteristico. E una matrice reale **non** simmetrica non ha mai una base ortonormale di autovettori, anche quando è diagonalizzabile.

::: prova La matrice con righe $(1, 4)$ e $(4, -5)$ ha una base ortonormale di autovettori? E quella con righe $(1, 4)$ e $(0, 2)$?
La prima sì: è simmetrica. La seconda no: è diagonalizzabile, perché ha due autovalori diversi, 1 e 2, ma non è simmetrica.
:::

> [!RICORDA]
> - Reale e simmetrica: autovalori reali, diagonalizzabile, base ortonormale di autovettori.
> - Reale e non simmetrica: nessuna base ortonormale di autovettori.
> - Ortogonale: colonne ortonormali, inversa uguale alla trasposta.

## L26 · Il metodo e la PCA

Trovare la base ortonormale di autovettori di una matrice simmetrica è la diagonalizzazione di sempre, con due passi in più alla fine.

1. **Controlla** che la matrice sia simmetrica.
2. **Autovalori**: le radici del polinomio caratteristico.
3. **Autospazi**: una base per ognuno.
4. **Dentro** un autospazio con più di una dimensione, rendi i vettori perpendicolari con Gram–Schmidt. Tra autospazi diversi lo sono già.
5. **Dividi** ogni vettore per la sua lunghezza.
6. In colonna danno $M$, ortogonale, e ${}^tM A M$ ha sulla diagonale gli autovalori, nello stesso ordine.

**Un esempio con un autovalore doppio.** La matrice $3 \times 3$ con 2 sulla diagonale e 1 altrove ha autovalori 4 e 1, il secondo doppio.

| Autovalore | Autospazio | Vettori perpendicolari | Lunghi 1 |
|---|---|---|---|
| 4 | la retta di $(1, 1, 1)$ | $(1, 1, 1)$ | diviso per $\sqrt 3$ |
| 1 | il piano $x_1 + x_2 + x_3 = 0$ | $(1, -1, 0)$ e $(1, 1, -2)$ | divisi per $\sqrt 2$ e $\sqrt 6$ |

Nel piano la base trovata risolvendo il sistema è $(1, -1, 0)$ e $(1, 0, -1)$, che non sono perpendicolari: Gram–Schmidt cambia il secondo in $(1, 1, -2)$.

**Con un parametro.** Se la matrice dipende da $k$, si calcola ${}^tA - A$. I valori di $k$ che la rendono zero sono quelli per cui $A$ è simmetrica, e quindi quelli per cui esiste la base ortonormale di autovettori.

**La PCA.** Da un insieme di dati con media zero si costruisce una matrice simmetrica. Per il teorema spettrale ha una base ortonormale di autovettori: quelli con gli autovalori più grandi indicano le direzioni in cui i dati variano di più. È l'unico collegamento con l'informatica della lezione, e non è materia dei problemi.

::: prova Una matrice simmetrica $3 \times 3$ ha autovalori 5, 5 e 2. In quale autospazio serve Gram–Schmidt?
In quello di 5, che ha dimensione 2. L'autovettore di 2 è già perpendicolare a tutto l'autospazio di 5.
:::

> [!RICORDA]
> - Autovalori diversi: autovettori già perpendicolari.
> - Gram–Schmidt solo dentro un autospazio con più dimensioni.
> - Alla fine ogni vettore va diviso per la sua lunghezza.
> - Con un parametro: ${}^tA - A$ uguale a zero.

## Verso l'esame

- **Problema 11**: quasi sempre una matrice con un parametro. Dove compare il teorema spettrale la richiesta è «per quali valori ammette autovalori reali e una base ortonormale di autovettori». Segue il calcolo della base per un valore (appello del 15/01/2026). Nell'appello del 24/01/2024 bastava notare che per un certo valore la matrice è simmetrica per concludere che è diagonalizzabile.
- **Quiz**: una domanda teorica nell'appello del 16/01/2025 (matrice simmetrica con due soli autovalori).
- Senza calcolatrice le radici quadrate si lasciano scritte: $\frac{1}{\sqrt 6}(1, 2, 1)$ va bene così.
- Sul foglio da 4 facciate conviene avere il corollario 26.2 e i sei passi del metodo.

## Domande di ripasso

::: domanda Che cosa dice il teorema spettrale?
Che un endomorfismo è autoaggiunto esattamente quando ha una base ortonormale di autovettori e i suoi autovalori sono reali.
:::

::: domanda Come si riconosce a occhio una matrice reale con una base ortonormale di autovettori?
È simmetrica.
:::

::: domanda Che cos'è una matrice ortogonale?
Una matrice le cui colonne sono una base ortonormale. La sua inversa è la trasposta.
:::

::: domanda Quando serve Gram–Schmidt nel metodo?
Solo dentro un autospazio di dimensione almeno 2. Gli autovettori di autovalori diversi sono già perpendicolari.
:::

::: domanda Come si trovano i valori di un parametro per cui c'è una base ortonormale di autovettori?
Si calcola la trasposta meno la matrice e si cercano i valori che la rendono zero.
:::

## Quiz d'esame

Negli appelli il teorema spettrale compare quasi solo nei problemi a risposta aperta. Le domande qui sotto sono costruite su due di quei problemi, con le matrici dei fogli d'esame: le prime quattro seguono le soluzioni ufficiali, le ultime due leggono lo stesso problema con il teorema spettrale. Tutte le risposte sono ricontrollate con un programma.

```quiz
D: Appello del 15/01/2026, problema 11, punto 1. Sia $A = \begin{pmatrix} 1 & k^2 & 0 \\ k & k + 1 & k \\ 0 & k & 1 \end{pmatrix}$ con $k$ reale. Per quali valori di $k$ la matrice è invertibile?
+ per $k \ne 1$ e $k \ne -1$
- per $k \ne 1$
- per $k \ne 0$
- per ogni $k$
- per $k \ne 0$ e $k \ne 1$
= Il determinante è $-(k - 1)(k + 1)^2$: si annulla per $k = 1$ e per $k = -1$. La più insidiosa è «per $k \ne 0$ e $k \ne 1$»: 0 e 1 sono i valori per cui la matrice è simmetrica, che è la domanda del punto successivo.

D: Appello del 15/01/2026, problema 11, punto 2. Per la stessa matrice $A$, per quali valori di $k$ ci sono autovalori reali e una base ortonormale di autovettori?
+ per $k = 0$ e per $k = 1$
- solo per $k = 1$
- per ogni $k$
- per $k = 1$ e per $k = -1$
- per nessun $k$
= Per il teorema spettrale serve che $A$ sia simmetrica. In ${}^tA - A$ l'unico numero che può non essere zero è $k - k^2$, che si annulla per $k = 0$ e per $k = 1$. La più insidiosa è «solo per $k = 1$»: con $k = 0$ la matrice è l'identità, che è simmetrica e ha ogni base ortonormale come base di autovettori.

D: Appello del 15/01/2026, problema 11, punto 3. Con $k = 1$ la matrice è $\begin{pmatrix} 1 & 1 & 0 \\ 1 & 2 & 1 \\ 0 & 1 & 1 \end{pmatrix}$. Quali sono i suoi autovalori?
+ 0, 1 e 3
- 1, 2 e 1
- 0, 1 e 2
- 1, 1 e 2
- $-1$, 1 e 3
= Il polinomio caratteristico è $\lambda(1 - \lambda)(\lambda - 3)$. Un controllo senza conti: il determinante è 0, quindi 0 è un autovalore, e la somma degli autovalori deve dare la traccia, che è 4. La più insidiosa è «1, 2 e 1», i numeri della diagonale: sono gli autovalori solo per le matrici triangolari.

D: Appello del 15/01/2026, problema 11, punto 3. Per la stessa matrice, quale di queste è una base ortonormale di autovettori?
+ $\frac{1}{\sqrt 3}(1, -1, 1)$, $\frac{1}{\sqrt 2}(1, 0, -1)$, $\frac{1}{\sqrt 6}(1, 2, 1)$
- $(1, -1, 1)$, $(1, 0, -1)$, $(1, 2, 1)$
- $\frac{1}{\sqrt 3}(1, 1, 1)$, $\frac{1}{\sqrt 2}(1, 0, -1)$, $\frac{1}{\sqrt 6}(1, -2, 1)$
- $(1, 0, 0)$, $(0, 1, 0)$, $(0, 0, 1)$
- $\frac{1}{\sqrt 3}(1, -1, 1)$, $\frac{1}{\sqrt 2}(1, 0, -1)$, $\frac{1}{\sqrt 2}(1, 1, 0)$
= Gli autovettori di 0, 1 e 3 sono $(1, -1, 1)$, $(1, 0, -1)$ e $(1, 2, 1)$: sono perpendicolari perché gli autovalori sono diversi, e vanno divisi per le lunghezze $\sqrt 3$, $\sqrt 2$ e $\sqrt 6$. La più insidiosa è la terna non divisa: è una base ortogonale di autovettori, ma i vettori non sono lunghi 1. La terna con $(1, 1, 1)$ è ortonormale ma non è fatta di autovettori.

D: Appello del 05/02/2026, problema 12. La matrice simmetrica è $S = \begin{pmatrix} 2 & k & 0 \\ k & 2 & k \\ 0 & k & 2 \end{pmatrix}$ e $u_2 = (1, \sqrt 2, 1)$ è uno dei vettori della base data nel testo. Con $k = 1$, $u_2$ è un autovettore di $S$? Con quale autovalore?
+ sì, con autovalore $2 + \sqrt 2$
- sì, con autovalore $2 - \sqrt 2$
- sì, con autovalore 2
- sì, con autovalore $\sqrt 2$
- no, non è un autovettore
= $S u_2 = (2 + \sqrt 2,\ 2 + 2\sqrt 2,\ 2 + \sqrt 2)$, che è $(2 + \sqrt 2) \cdot u_2$, perché $(2 + \sqrt 2) \cdot \sqrt 2 = 2\sqrt 2 + 2$. La più insidiosa è $2 - \sqrt 2$, che è l'autovalore di $u_3 = (1, -\sqrt 2, 1)$. L'autovalore 2 è quello di $u_1 = (1, 0, -1)$.

D: Appello del 05/02/2026, problema 12, punto 1. I tre vettori $u_1 = (1, 0, -1)$, $u_2 = (1, \sqrt 2, 1)$, $u_3 = (1, -\sqrt 2, 1)$ sono autovettori di $S$ con autovalori 2, $2 + \sqrt 2\,k$ e $2 - \sqrt 2\,k$. Qual è la matrice del prodotto scalare $g_S$ rispetto a questa base?
+ la matrice diagonale con 4, $8 + 4\sqrt 2\,k$ e $8 - 4\sqrt 2\,k$
- la matrice diagonale con 2, $2 + \sqrt 2\,k$ e $2 - \sqrt 2\,k$
- la matrice $S$ stessa
- la matrice identità
- una matrice non diagonale, perché la base non è ortonormale
= Il numero al posto $i, j$ è ${}^t u_i S u_j$, cioè l'autovalore di $u_j$ per il prodotto scalare di $u_i$ con $u_j$. I tre vettori sono perpendicolari, quindi fuori dalla diagonale c'è zero. Sulla diagonale c'è l'autovalore per la lunghezza al quadrato: le lunghezze al quadrato sono 2, 4 e 4. La più insidiosa è la diagonale con i soli autovalori: sarebbe giusta se i vettori fossero lunghi 1.
```

## Fonti

- Gli appunti della lezione [L26](L26_teorema_spettrale_2.html), scritti sulle dispense 2026 di Reto Buzano e Marco Radeschi (lezione 26, pp. 134–138).
- Appelli di Algebra lineare e Geometria con le soluzioni ufficiali: 15/01/2026 (problema 11, punti 1, 2 e 3) e 05/02/2026 (problema 12, punto 1). Nell'appello i problemi chiedono una risposta scritta: le cinque risposte di ogni domanda sono mie. La lettura del problema 12 con gli autovettori non è nella soluzione ufficiale, che calcola i prodotti uno per uno e arriva alla stessa matrice.
- La data della lezione viene dal calendario ufficiale del canale B.
