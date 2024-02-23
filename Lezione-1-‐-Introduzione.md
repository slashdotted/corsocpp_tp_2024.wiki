## Un primo assaggio di C++

In questa prima lezione vedremo qualche elemento caratteristico del linguaggio C++ e qualche differenza con i linguaggi C e Java.

Un semplice programma in C++ può essere scritto come:
```cpp
int main() {
}
```
oppure, il classico *hello world*:
```cpp
#include <iostream>
int main() {
  std::cout << "Hello world" << std::endl;
}
```
Potete notare l'inclusione di *iostream*, che è un header della libreria standard C++: in C++ i file header della libreria standard non hanno estensione (i.e. non hanno il *.h*)! Per scrivere sul terminale utilizziamo l'oggetto **std::cout** (simile a *System.out* di Java). Invece di usare un metodo *classico* viene utilizzato un *overload* dell'operatore *<<* (potete immaginarlo anche come una "freccia" che va dalla stringa *"Hello world"* verso lo *standard output*). Infine, *std::endl* produce un ritorno a capo e un *flush* del buffer.

## Cos'è **std::** ?
In C tutti i *nomi* che il compilatore incontra durante la compilazione finiscono all'interno di un unico *namespace*. Questo può risultare in situazioni "spiacevoli" in cui i gli stessi nomi definiti all'interno di file diversi producono dei conflitti. Supponiamo ad esempio che esista una *libreria* di funzioni matematiche con la seguente dichiarazione e definizione di una funzione **somma**:

```c
// File: matematica.h
#ifndef MATEMATICA_H
#define MATEMATICA_H
int somma(int x, int y);
#endif
```

```c
// File: matematica.c
#include "matematica.h"
int somma(int x, int y) {
  return x+y;
}
```

Supponiamo inoltre che esista un'altra *libreria* di funzioni generiche con la seguente dichiarazione e definizione di **somma**:

```c
// File: funzioni.h
#ifndef FUNZIONI_H
#define FUNZIONI_H
int somma(int x, int y, int z);
#endif
```
```c
// File: funzioni.c
#include "funzioni.h"
int somma(int x, int y, int z) {
  return x+y+z;
}
```
Cosa succede se vogliamo utilizzare entrambe le *librerie* nello stesso programma? 

```c
#include "matematica.h"
#include "funzioni.h"

int main() {
	somma(4,5);
}
```
Il compilatore segnalerà la presenza di due varianti *in conflitto* della funzione *somma* e non sarà possibile completare la compilazione del codice. 

Tipicamente i programmatori C risolvono questi problemi introducendo dei prefissi. Ad esempio, una funzione *somma* dichiarata nella libreria *matematica* potrà essere rinominata come *matematica_somma*, mentre quella di *funzioni* diventerà *funzioni_somma*. Questa modifica è evidentemente possibile solo se si ha a disposizione il codice sorgente di tali implementazioni!

In C++ il programmatore ha la possibilità di definire *namespace* diversi, evitando perciò che funzioni e tipi con lo stesso nome vadano in conflitto. È possibile "aprire" un **namespace** semplicemente utilizzando la parola chiave corrispondente, seguita dal nome del namespace e da un blocco delimitato dalle parentesi graffe, per esempio:

```cpp
// File: matematica.h
#ifndef MATEMATICA_H
#define MATEMATICA_H
namespace matematica {
	int somma(int x, int y);
}
#endif
```
In questo caso la funzione **somma** non si trova nel namespace globale bensì in un namespace **matematica**. Per quanto riguarda l'implementazione bisogna ricordarsi che il *namespace* va nuovamente indicato:
```cpp
// File: matematica.cpp
#include "matematica.h"
namespace matematica {
	int somma(int x, int y) {
		return x+y;
	}
}
```
Se si omettesse **namespace matematica { ... }** nel file *matematica.cpp* il compilatore non saprebbe che l'implementazione fornita corrisponde a quella della funzione dichiarata nel file *matematica.h*. 

In un programma C++ è possibile separare i nomi in più *namespace* a piacimento (conviene però ragionare sull'effettiva utilità prima di sbizzarrirsi troppo!), per esempio:

```cpp
namespace supsi {
  int moltiplica(int a, int b) {
    return a*b;
  }
}

namespace dti {
  int moltiplica(int a, int b) {
    return a*b;
  }
}
```
Per utilizzare una funzione (o un tipo, o una variabile) dichiarati all'interno di uno specifico namespace utilizziamo la sintassi **namespace::simbolo**, dove **::** è chiamato *operatore di risoluzione dello scope*. Quindi, ad esempio, per utilizzare la funzione **somma** dichiarata nel namespace **matematica** posso usare:

```cpp
#include "matematica.h"
#include "funzioni.h"

int main() {
	matematica::somma(4,5);
}
```
Allo stesso modo, quando ho utilizzato **std::cout** e **std::endl** ho indicato l'utilizzo del *simbolo* **cout** (rispettivamente **endl**) dichiarati all'interno del namespace **std**, che è il namespace predefinito della libreria **st**an**d**ard C++.

Se mi trovo all'interno di un namespace ho ancora la possibilità di *referenziare* qualcosa dichiarato nel namespace globale, utilizzando **::** senza indicare nessun namespace, ovvero:

```cpp
#include <iostream>
int moltiplica(int a, int b) {
  return a*b;
}

namespace supsi {
  int moltiplica(int a, int b) {
    return ::moltiplica(3,2); // richiama la funzione definita nel namespace globale
  }
}
int main() {
  std::cout << moltiplica(3,2) << supsi::moltiplica(3,2) << std::endl;
}

```
L'uso dei namespace non è obbligatorio, ma può essere un valido aiuto per evitare conflitti!

## Importare i simboli di un namespace

In diversi esempi di codice si trova spesso la seguente linea:
```cpp
using namespace std;
```
Questa direttiva fa sì che tutti i simboli dichiarati nel namespace std vengano *importati* nello scope corrente. Questo permette quindi di usare **cout** o **endl** senza specificare il namespace:
```cpp
#include <iostream>
using namespace std;
int main() {
  cout << "Hello world" << endl;
}
```
Per chi proviene da Java la direttiva **using naespace** può sembrare simile a **import**, ma attenzione perché **using namespace** non sostituisce l'include dei file header.

L'uso di tale direttiva a livello del file (peggio se si tratta di un *header*) è *sconsigliato*. Molto meglio è limitare lo scope alla singola funzione che fa effettivamente uso dei simboli, ad esempio:
```cpp
#inclu
int main() {
  using namespace std  cout << "Hello world" << endl;
}
```
oppure limitarsi ad "importare" i simboli che vengono realmente utilizzati:
```cpp
#include <iostream>
int main() {
  using std::cout;
  using std::endl;
  cout << "Hello world" << endl;
}
```
In questo modo risulta più evidente cosa stiamo utilizzando del namespace **std**.

## Namespace gerarchici e alias

È possibile dichiarare un namespace dentro un altro namespace:
```cpp
namespace supsi {
namespace dti {
  int moltiplica(int a, int b) {
    return a*b;
  }
}
}
```

In questo caso la funzione moltiplica potrà essere richiamata con **supsi::dti::moltiplica**. Per 
ridurre il numero di caratteri che dobbiamo scrivere possiamo anche dichiarare un *alias* per il 
namespace:
```cpp
namespace fun = supsi::dti;
```

in questo modo la funzione potrà essere richiamata con **fun::moltiplica**.
La creazione di *alias* si rivela utile in diversi ambiti in cui si vuole poter passare rapidamente
da un'implementazione all'altra senza dover ricorrere a direttive del preprocessore, per esempio:
```cpp
#include <iostream>
namespace supsi {
namespace dti {
namespace release {
int moltiplica(int a, int b)
{
    return a*b;
}
}
namespace debug {
int moltiplica(int a, int b)
{
    std::cerr << "(Debug) Calcolo moltiplicazione\n";
    return a*b;
}
}
}
}
//namespace fun = supsi::dti::release;
namespace fun = supsi::dti::debug;
int main()
{
    std::cout << fun::moltiplica(3,2)
              << std::endl;
}
```
Semplicemente cambiando l'alias **fun** è possibile passare da una all'altra definizione della funzione **moltiplica**.

## Funzioni

Come in C (e a differenza di Java) è necessario che il compilatore veda la dichiarazione o la definizione di una funzione prima che questa possa essere utilizzata, anche se
ci si trova all'interno dello stesso file. Per esempio, il codice seguente non funzionerà:
```cpp
void g() {
    f();
}

void f() {
    
}

int main() {
    g();
}
```
perché il compilatore non conosce ancora l'esistenza di *f* quando compila *g*. Possiamo risolvere il problema spostando il codice (**sconsigliato**) o introducendo dei prototipi (*forward declarations*):

```cpp

void f(); // prototipo
void g(); // non necessario per questo esempio

void g() {
    f();
}

void f() {

}

int main() {
    g();
}
```

A differenza di C, in C++ è possibile fare l'**overloading** delle funzioni (come in Java): possiamo definire funzioni con lo stesso nome ma argomenti diversi:
```cpp
void scrivi(int x) {
cout << "int=" << x << endl;
}
void scrivi(double x) {
cout << "double=" << x << endl;
}
void scrivi(int x, int y) {
cout << "int=" << x << " int=" << y << endl;
}
```
A dipendenza del tipo di argomento il compilatore decide quale versione di **scrivi** richiamare. 

Un'altra caratteristica utile di C++, che non ritroviamo né in C né in Java, è la possibilità di assegnare dei valori *predefiniti* ai parametri di una funzione. È perciò
possibile scrivere delle funzioni in cui una parte (o tutti) gli argomenti possono essere omessi senza dover ricorrere a un overloading esplicito:
```cpp
int somma(int a, int b=0, int c=0, int d=0) {
	return (a+b+c+d);
}
```
In questa funzione **somma** è possibile omettere gli argomenti per i valori di **b**, **c** e **d**. In questo senso il codice prodotto è equivalente al seguente overload:
```cpp
int somma(int a, int b, int c, int d) {
	return (a+b+c+d);
}

int somma(int a, int b, int c) {
	return somma(a,b,c,0);
}

int somma(int a, int b) {
	return somma(a,b,0,0);
}

int somma(int a) {
	return somma(a,0,0,0);
}
```
Ci sono alcune regole da rispettare riguardo ai parametri dichiarati con un valore predefinito: devono sempre apparire **dopo** i parametri senza valore predefinito e, se la
funzione prevede un prototipo, vanno **solo** nel prototipo. Perciò il codice seguente NON è valido:
```cpp
int somma(int a=0, int b, int c=0, int d=0) {
	return (a+b+c+d);
}
```
perché il parametro *a* ha un valore predefinito mentre *b* (che segue *a*) non ce l'ha. Mentre il codice seguente NON è valido:
```cpp
int somma(int a, int b=0, int c=0, int d=0);

// ...

int somma(int a, int b=0, int c=0, int d=0) {
	return (a+b+c+d);
}
```
Perché i valori predefiniti vanno indicati SOLO nel prototipo, ovvero:
```cpp
int somma(int a, int b=0, int c=0, int d=0);

// ...

int somma(int a, int b, int c, int d) {
	return (a+b+c+d);
}
```
Questa ultima regola vale anche nel caso in cui il prototipo si trovi in un file *header* (i valori predefiniti vanno indicati nell'header).

## Tipi, conversioni e ambiguità

I tipi fondamentali in C++ sono gli stessi di C (e sono simili a quelli di Java). Il compilatore spesso fa delle conversioni automatiche tra i tipi. Queste conversioni a volte portano
ad avere situazioni ambigue. Per esempio, consideriamo questi *overload* della funzione **scrivi**:
```cpp
void scrivi(double x, int y)
{
}
void scrivi(int x, double y)
{
}

```
Se da un lato chiamate come **scrivi(3.5,4)** oppure **scrivi(7,3.14)** sono chiaramente risolte a una o l'altra variante senza nessun problema (perché non è necessaria
nessuna conversione per ottenere una corrispondenza nei tipi dichiarati), ecco che **scrivi(6,13)** risulta in un'ambiguità. Il compilatore non sa quale conversione effettuare:
è il *6* che deve essere convertito a **double** o è il *13* ? In questi casi il compilatore si arrende ed è necessario fornirgli più informazioni, per esempio effettuando
una conversione esplicita **scrivi( int(6), double(13))**.

## string

Uno dei tipi più interessanti della libreria standard C++ per chi arriva da C è il tipo **string**. Permette di gestire delle stringhe senza preoccuparsi di allocare esplicitamente 
la memoria e offre diversi metodi utili per manipolare il testo. Purtroppo **string** non "comprende" la codifica Unicode, quindi alcuni metodi in presenza di caratteri multibyte 
ritornano dei valori incorretti. 
Possiamo usare **string** includendo il file header corrispondente:
```cpp
#include <string>
```
Ricordiamoci poi che il tipo **string** è dichiarato nel namespace **std**. Di seguito ecco un esempio di alcune funzionalità:
```cpp
#include <string>
#include <iostream>
// riferimento: http://www.cplusplus.com/reference/string/string/

int main(void) {
	using namespace std;
	string msg{"Hello world!"};
	// string str('x'); // Errore: posso costruire partendo da const char* non char
	cout << msg << endl
	<< msg.length() << endl
	<< msg.empty() << endl;
	string ciao{"Hello"}, mondo{"world"};
	string result;
	result = ciao + " "+ mondo + "!";
	// Il confronto tra stringhe viene effettuato con l'operatore ==
	if (result == msg) {
		cout << "Equal" << endl;
	}
	// Accesso ai singoli caratteri (con indice)
	cout << result[3] << endl;
	// Inserimento di una stringa in un'altra stringa
	// Ci pensa string a riallocare la memoria, se necessario
	result.insert(5, "large");
	cout << result << endl;
	// Estrazione di substrings
	cout << result.substr(1,3) << endl;
	// Eliminazione substrings
	result.erase(3,6);
	cout << result << endl;
	// Sostituzione substrings
	result.replace(0,5, "Hello");
	cout << result << endl;
	// Ricerca di substring
	cout << result.find("world", 0) << endl;
}

```

## Inizializzazione di variabili

Negli esempi precedenti avete intravisto l'uso delle parentesi graffe {} per l'inizializzazione delle
variabile. Nello specifico si tratta dello stile preferito introdotto a partire da C++11. Esempio:

```cpp
	double pi{3.14};
```

Questa sintassi è possibile SOLO per l'inizializzazione. L'assegnamento va (ancora) fatto con l'operatore = (uguale).
L'uso delle parentesi graffe impedisce le conversioni dette *narrowing conversions* che portano ad una perdita
di precisione già all'atto di inizializzare una variabile:

```cpp
	int pi_a = 3.14; // Convertito a intero diventa 3! (nessun errore, al massimo un warning)
	int pi_b{3.14}; // Il compilatore si accorge e produce un errore
```

## auto

Nell'esempio precedente (inizializzazione delle variabile con le parentesi graffe) il compilatore si è accorto
del nostro tentativo di assegnare un valore di tipo *double* a una variabile di tipo *int*. Questo ci fa capire
che il compilatore, guardando il valore che stiamo cercando di usare per l'inizializzazione, è in grado di inferire il tipo dei dati che stiamo manipolando.
A partire dallo standard C++11 è perciò possible omettere l'indicazione esplicita dei tipi. Ci basta sostituire il tipo della variabile con **auto**:

```cpp
auto pi{3.14}; // double
auto x{42}; // int
auto t{true}; // bool
auto f{false}; // bool
auto k{moltiplica(4,2)}; // tipo di ritorno di moltiplica
auto z; // Errore: non è possibile inferire il tipo perché non c'è un valore di inizializzazione

```
La parola chiave **auto** è simile a **var** introdotta in Java 10: non rende il tipo della variabile dinamico, ma permette semplicemente di lasciare al compilatore
il compito di capire la tipologia della variabile.
