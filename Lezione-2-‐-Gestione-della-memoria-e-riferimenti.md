## I dati ci sono? E se sì, dove sono?

Quando si ha esperienza con il linguaggio Java e si inizia programmare in C++ alcune situazioni potrebbero apparire confuse. Consideriamo 
ad esempio il seguente codice:

```cpp
int x{13};
```
**Cosa fa questa linea di codice?** *Dichiara una variabile di tipo intero e la inizializza a 13.* **Dove sta la variabile x in memoria?** *Sullo stack*. **Quanto occupa?** *sizeof(x)*

Ok, fin qui nessun problema. Consideriamo però quest'altra situazione (gli include sono stati omessi per brevità):

```cpp
std::string e;
```
**Cosa fa questa linea di codice?** *Dichiara una variabile di tipo std::string che viene inizializzata in modo predefinito*. **Dove sta la variabile e in memoria?** *Sullo stack*. **Quanto occupa?** *sizeof(e)*

Queste nuove risposte potrebbero apparire ovvie o sorprendenti, a dipendenza di quanto forte sia il proprio *background* Java. È importante sottolineare che questa riga di codice, se "tradotta" alla bell'e meglio in Java potrebbe apparire come:
```java
String e;
```
Ma non è così! Se questa riga di codice in Java si limita a dichiarare un riferimento ad un oggetto di tipo *String*, non ancora inizializzato, ecco che in C++ la nostra variabile **e** sarà una oggetto di tipo *string* fatto e finito.

Se volessimo allocare qualcosa sullo heap utilizziamo l'operatore **new** (alternativa C++ al *malloc* di C), mentre per liberare la memoria utilizziamo **delete** (alternativa C++ al *free* di C). Esempio:
```cpp
int *p{new int{34}};
// ...
delete p;
```
È importante ricordarsi di fare il **delete** perche in C++ **non c'è un garbage collector che ripulisce lo heap***. È altresì importante evitare di mischiare **new** e **delete** con **malloc** e **free**.

La sintassi per l'allocazione di array sullo heap merita una breve precisazione, perché se da un lato l'uso di **new** non è niente di speciale, l'operatore **delete** per gli array necessita di qualche carattere in più:

```cpp
int* p1{new int[5]}; // Array
delete[] p1;
```

Come potete vedere è necessario aggiungere le parentesi dopo *delete* per liberare la memoria dell'array (questo per "distruggere" ogni elemento dell'array).

## Noi amiamo lo stack, e voi?

Se da un lato i programmatori Java amano profondamente lo **heap** (visto l'abbondare di **new** all'interno del codice) ecco che come futuri programmatori C++ inizierete ad amare lo stack. Per quale motivo? L'allocazione sullo stack è molto semplice e non richiede la deallocazione esplicita (gli oggetti sullo stack sono liberati automaticamente quando si esce dallo scope).

Per questo motivo, la prima regola per passare (in modo ragionato) dalla programmazione Java a C++ è evitare il più possibile di scrivere codice come:
```cpp
void fun() {
   std::string *s{new std::string{"ciao mondo"}};
   // ...
   delete s;
}
```
Notate che la memoria che allochiamo all'inizio della funzione viene liberata alla fine della funzione. In questa situazione è da preferire la seguente soluzione:
```cpp
void fun() {
   std::string r{"ciao mondo"};
   // ...
}
```
Oltre ad evitarvi la noia di dereferenziare ogni volta il puntatore **s**, il secondo esempio non vi richiede la deallocazione esplicita di **r** (quindi se la funzione **fun** termina prima del *delete* non rischiate di avere un *memory leak*).

Lo stack è fantastico, ma... sfortunatamente lo spazio a disposizione è **limitato**. Se dobbiamo allocare grandi quantità di memoria dobbiamo comunque usare lo **heap** e lasciare sullo stack un semplice **puntatore**. Come in C fate attenzione a non "perdere" il puntatore, altrimenti non sarà più possibile liberare la memoria (se non terminando il programma)!

## Noi puntiamo in alto
I puntatori non vengono utilizzati solo nell'ambito dell'allocazione dinamica della memoria (sullo heap). Un puntatore memorizza un indirizzo di memoria e può quindi essere utile in tutte le situazioni in cui vogliamo indicare una posizione nella RAM, sia che questa si trovi sullo stack, sia che si trovi sullo heap.

In particolare, avrete sicuramente visto l'uso dei puntatori in quello che è comunemente chiamato "passaggio per puntatore". A cosa serve?

Normalmente quando viene richiamata una funzione gli argomenti vengono copiati (passati per valore). Per esempio:
```cpp

void fun(int a, int b) {
 // ...
}

int main() {
  int x{5};
  int y{7};
  fun(x,y);
}
```
Nella funzione **fun**, al netto delle eventuali ottimizzazioni fatte dal compilatore, le variabili locali *a* e *b* conterranno delle **copie** dei valori di *x* e *y*. Questa situazione non pone normalmente nessun problema, ma impedisce l'implementazione funzioni che, ad esempio, scambiano i valori memorizzati in due variabili.

Supponiamo perciò di voler implementare una funzione **scambia**:
```cpp
void scambia(int x, int y) {
  int temp{x};
  x = y;
  y = temp;
}
int main(void) {
  int a{13}, b{17};
  cout << "a=" << a << " b=" << b << endl;
  scambia(a, b); 
  cout << "a=" << a << " b=" << b << endl;
}
```
Se osserviamo il risultato scopriamo, in modo non troppo soprendente, che non è avvenuto nessuno scambio, perché abbiamo "lavorato" su delle copie di *a* e *b*. 

Per implementare correttamente la funzione **scambia** dobbiamo utilizzare dei puntatori:
```cpp
void scambia(int* x, int* y) {
  int temp{*x};
  *x = *y;
  *y = temp;
}
int main(void) {
  int a{13}, b{17};
  cout << "a=" << a << " b=" << b << endl;
  scambia(&a, &b); 
  cout << "a=" << a << " b=" << b << endl;
}
```
In questo modo la funzione riceve l'indirizzo delle variabili *a* e *b* e può "lavorare" sui valori effettivi e non sulle copie.
Lo svantaggio nell'uso dei puntatori è la necessità di ottenere l'indirizzo (con l'operatore *&*) e di dereferenziare *x* e *y* nella funzione **scambia**. Inoltre senza una adeguato controllo sui parametri (che in questo esempio è stato volontariamente omesso) sarebbe possibile mandare in crash il programma passando degli indirizzi non validi alla funzione **scambia**.
Nota: dal punto di vista semantico, i puntatori sono passati per valore (*x* e *y* conterrano una copia dell'indirizzo delle variabili *a* e *b*).


## Riferimenti (references): l'alternativa intelligente

In C++, se il nostro scopo è evitare la copia degli argomenti, possiamo utilizzare i riferimenti (*references*) anziché dei puntatori. 
Cos'è un riferimento a una variabile? È semplicemente un altro nome (o alias) per la stessa posizione di memoria.
Per fare un paragone (o un collegamento) con quanto visto nel corso di ambienti operativi: se un puntatore può essere paragonato a un
soft-link (perché di fatto contiene l'indirizzo di un'altra posizione in memoria), il riferimento è paragonabile ad un hard-link, ovvero 
un altro nome con cui posso accedere agli stessi dati.

Posso creare un riferimento ad una variabile che si trova nello stesso scope in modo abbastanza semplice:
```cpp
int a{45}; // dichiaro una variabile
int& c{a}; // dichiaro un riferimento (alias) di a
```

Nel codice che segue queste due dichiarazioni posso usare indistintamente *a* oppure *c*, in quanto rappresentano la stessa posizione 
in memoria. 
```cpp
a = 4; // sia a che c hanno valore 4
c = 9; // sia a che c hanno valore 9
```

La dichiarazione di un riferimento viene perciò fatta aggiungendo il carattere *&* dopo i tipo della variabile, ed è obbligatorio
indicare il valore (la variabile "originale") per poter inizializzare il riferimento: a differenza di un puntatore, non posso dichiarare un
riferimento che non referenzia (ancora) nulla.

```cpp
int *k; // Ok, il puntatore è dichiarato ma non inizializzato
int& z; // Errore! Devo per forza inizializzare il riferimento
```

I riferimenti possono essere utilizzati anche come "tipi" di parametri di una funzione. Per esempio, posso dichiarare la funzione
**scambia** in modo che venga usato un riferimento:

```cpp
void scambia(int& x, int& y) {
  int temp{x};
  x = y;
  y = temp;
}

int main(void) {
  int a{13}, b{17};
  cout << "a=" << a << " b=" << b << endl;
  scambia(a, b); 
  cout << "a=" << a << " b=" << b << endl;
}
```

Con questa soluzione nella funzione **scambia** l'utilizzo di *x* e *y* corrisponde a "lavorare* con *a* e *b*. Come si vede l'uso dei riferimenti non richiede
una dereferenziazione esplicita o il passaggio esplicito dell'indirizzo di memoria.

## Manipolazione di un array attraverso i riferimenti

I riferimenti sono utili per manipolare gli array o semplicemente per iterare su un array senza copiare di volta in volta gli elementi:
```cpp
#include <iostream>
using namespace std;
int main(void) {
	int myarray[] { 1, 5, 3, 6, 2};
	for (auto& i : myarray) {
		i++; // incremento ogni elemento dell'array
	}
	for (auto& i : myarray) {
		cout << i << endl;
	}
}
```
In questo caso si nota anche l'utilizzo di **auto** in alternativa al tipo **int** (non è necessario, ma permette facilmente di cambiare il 
tipo di array senza dover cambiare il resto del codice).

## Ritorno di riferimenti

Una funzione può ritornare un riferimento anziché un valore. In questo caso è necessario prestare attenzione e evitare che il riferimento venga
invalidato perché il dato viene distrutto (succede ad esempio con riferimenti a variabili locali). Per esempio:

```cpp
using namespace std;
int& f(int& x, int& y) {
	return x > y ? x : y; // corretto, x e y rimangono validi quanto f termina
}
int& g(int& x, int& y) {
	int temp;
	if (x > y)
		temp = x;
	else temp = y;
	return temp; // sbagliato! ritorno un riferimento a una variabile locale
}
int main(void) {
	int a{13}, b{17};
	cout << "a=" << a << " b=" << b << " max=" << f(a,b) << endl;
	cout << "a=" << a << " b=" << b << " max=" << g(a,b) << endl;
}

```

## Passaggio per riferimento di valori temporanei (o meglio, di r-value)

Il passaggio per riferimento ha qualche vincolo importante che è bene studiare e ricordare. Abbiamo detto che un riferimento è
essenzialmente un alias (un altro nome) per una variabile. Cosa succede se cerco di creare un riferimento a qualcosa che non è una variabile?
Nello specifico, supponiamo di avere la seguente definizione:
```cpp

void fun(int& k) {

}
```

Cosa succede se cerco di chiamare **fun** con un valore intero, per esempio **fun(42)** ? Oppure se cerco di richiamare la funzione passando
direttamente il valore di ritorno ottenuto da un'altra funzione, per esempio **fun(getInt())** ?  Semplicemente il compilatore si rifiuterà
di compilare il codice, perché non è (normalmente) possibile passare una *r-value* per riferimento.

Ma cos'è una *r-value*? In parole semplici, le *r-value* sono valori *temporanei* che non esistono dopo che l'espressione ha finito di utilizzarli.

Le variabili sono invece *l-value*, perché hanno un nome che permette di utilizzarle per il resto dello scope. Il termine *l-value* e *r-value* 
è associato alla posizione che queste espressioni possono avere nell'ambito di un assegnamento: una *l-value* (*l* per *left*) può apparire a sinistra dell'assegnamento,
mentre una *r-value* (*r* per *right*) può apparire solo a destra dell'assegnamento.

Il compilatore però non è così pignolo come sembra. Il passaggio per riferimento di r-value può avvenire, ma solo ad una condizione: il 
programmatore deve garantire che il valore non verrà modificato dalla funzione. Come fare? Semplice, basta aggiungere il vincolo **const** al
tipo del parametro:

```cpp

void fun(const int& k) {

}
```
In questo modo sarà possibile chiamare **fun(42)** oppure **fun(getInt())** . 
