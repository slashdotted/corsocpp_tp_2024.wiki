(... perché dire argomenti avanzati sembra brutto)

# friend
La visibilità dei campi o dei metodi di una classe è dichiarata attraverso **public**, **protected** e **private**. Applicando le regole dell'*information hiding* è normalmente facile differenziare tra dati o metodi *privati* e *pubblici*, ma ci sono situazioni in cui si vorrebbe mantenere qualcosa *privato* aggiungendo però delle eccezioni specifiche.

Consideriamo questa situazione:
```cpp
#include <iostream>

class Machine;

void log(const Machine&);

class Inspector {
public:
    void inspect(const Machine&);
    void spy(const Machine&);
};

class Machine {
public:
    Machine(int serialnr);
private:
    void self_test() const;
protected:
    int m_serialnr;
};

Machine::Machine(int serialnr) : m_serialnr{serialnr} {}

void Machine::self_test() const {
    std::cout << "Machine: " << m_serialnr << "... self-test\n";
}

void Inspector::inspect(const Machine& m) {
    std::cout << "Inspect Serial nr:" << m.m_serialnr << '\n';
    m.self_test();
}

void Inspector::spy(const Machine& m) {
    std::cout << "Spy Serial nr:" << m.m_serialnr << '\n';
    m.self_test();
}

void log(const Machine& m) {
    std::cout << "Log Serial nr:" << m.m_serialnr << '\n';
    m.self_test();
}

int main() {
    Machine m{12345};
    Inspector i;
    i.inspect(m);
    log(m);
}
```

La classe **Machine** contiene un campo *protected* **m_serialnr** e un metodo *private* **self_test** che vorremmo poter utilizzare dall'esterno, in particolare dai metodi della class **Inspector** e dalla funzione **log**. È ovvio che rendere il campo e il metodo *public* risolverebbe il problema, ma non per forza è una soluzione attuabile (dipende dal contesto e dall'informazione).

In Java il livello predefinito di accessibilità è **package private**: un campo o un metodo sono accessibili a tutte le classi nello stesso package. In C++ non esiste il concetto di package, perciò dobbiamo affidarci a un'altra soluzione: **friend**.

Attraverso la parola chiave **friend** è possibile dichiara quali classi, metodi o funzioni avranno la possibilità di aggirare i vincoli di visibilità della classe (in particolare **private** e **protected**).

Vediamo come utilizzare **friend** modificando la classe **Machine**:

```cpp
class Machine {
    // Rendo la classe Machine accessibile da qualsiasi metodo di Inspector
    friend class Inspector;

    // Rendo la classe Machine accessibile a un metodo specifico di Inspector
    friend void Inspector::inspect(const Machine&);

    // Rendo la classe Machine accessibile a una funzione
    friend void log(const Machine&);
public:
    Machine(int serialnr);
private:
    void self_test() const;
protected:
    int m_serialnr;
};
```
Nella classe in cui voglio permettere l'accesso dichiaro le classi, i metodi o le funzioni che voglio abilitare (con la *signature* corrispondente).

# move

Una delle priorità del linguaggio C++ è quella di produrre codice eseguibile performante. Una parte delle ottimizzazioni viene fatta direttamente dal compilatore (per esempio quando usiamo **const** o **noexcept**), mentre altre ottimizzazioni possono essere fatte dal programmatore. La **move semantic** è una di queste ottimizzazioni: l'idea è quella di evitare copie inutili di oggetti, e di trasferire l'*ownership* di una risorsa anziché duplicarla.

Facciamo un esempio. Consideriamo la seguente classe **Appunti**:
```cpp
struct Appunti {

    Appunti(const std::string& titolo) : m_titolo{new std::string{titolo}} {
        std::cout << "Construisco Appunti " << *m_titolo << "\n";
    }

    virtual ~Appunti() {
        if (m_titolo) {
            std::cout << "Distruttore Appunti " << *m_titolo << "\n";
        } else {
            std::cout << "Distruttore Appunti vuoti"<< "\n";
        }
        delete m_titolo;
    }

    // ***************************************
    // COPIA
    // ***************************************
    // Allocazione di memoria + copia
    Appunti(const Appunti& o) : m_titolo{new std::string{*o.m_titolo}} {
        std::cout << "Costruttore di copia di Appunti " << *m_titolo << "\n";
        sleep(3);
    }

    Appunti& operator=(const Appunti& a) {
        // Copia
        *m_titolo = *a.m_titolo;
        std::cout << "Operatore di assegnamento di copia di Appunti " << *m_titolo << "\n";
        sleep(3);
        return *this;
    }

private:
    std::string *m_titolo;
};
```
La classe gestisce un'allocazione di una stringa sullo heap (non sarebbe necessario usare un'allocazione esplicita sullo heap, ma a scopo didattico vogliamo avere a che fare con una risorsa esterna all'oggetto). Per questa allocazione manteniamo un puntatore (**m_titolo**). Per rispettare la regola dei 3, nella classe abbiamo definito, oltre al distruttore, anche un costruttore di copia e un operatore di assegnamento di copia.

Supponiamo adesso che questa classe venga utilizzata da una classe **Studente**:
```cpp
struct Studente {
    void prendi_appunti(const Appunti& a) {
        m_appunti = a;
        std::cout << "Ho preso gli appunti (l-value)\n";
    }
private:
    Appunti m_appunti{"Personali"};
};
```
Uno **Studente** può quindi prendere degli appunti (attraverso il metodo con lo stesso nome) e copiarli nell'oggetto **m_appunti**. 
Con queste definizioni possiamo permettere la creazione di nuovi **Appunti** e di istanze di **Studente**:
```cpp
Appunti scrivi_appunti() {
    Appunti a{"Linguaggi"};
    return a;
}

int main() {
    Studente luca;
    std::cout << "==============================" << std::endl;
    luca.prendi_appunti(scrivi_appunti());
    std::cout << "==============================" << std::endl;
    Appunti b{"Parallela"};
    luca.prendi_appunti(b);
    std::cout << "==============================" << std::endl;
}
```

Il codice funziona: quando scriviamo **luca.prendi_appunti(scrivi_appunti());** viene richiamata la funzione **scrivi_appunti**, che ritorna un oggetto *temporaneo* che viene **copiato** dallo studente **luca** (nel metodo **prendi_appunti**). Il risultato di questa operazione è corretto, visto che alla fine **luca** avrà una copia degli appunti, ma è veramente necessaria questa copia? Cosa succede all'oggetto temporaneo ritornato da **scrivi_appunti** dopo che è stato *utilizzato*?

Il problema di questo codice è che fa una copia di un oggetto temporaneo che non è realmente necessaria. Una soluzione più efficiente dovrebbe accorgersi che il parametro passato a **prendi_appunti** è un oggetto temporaneo e se possibile evitare la copia.

Per riconosce se un oggetto è *temporaneo* oppure no dobbiamo introdurre (o riprendere) il concetto di *r-value reference*. Un valore ritornato da una funzione è una *r-value*, quindi creando un *overload* di **prendi_appunti** che accetta un riferimento a *r-value* possiamo distinguere tra **Appunti** temporanei (*r-value*) o non *temporanei* (*l-value*):

```cpp
    // nella classe Studente
    void prendi_appunti(Appunti&& a) {
        m_appunti = a;
        std::cout << "Ho preso gli appunti (r-value)\n";
    }
```
Possiamo verificare che nel nostro esempio viene richiamata proprio questa implementazione, ma la copia viene ancora effettuata. Il motivo è che in questo *overload* di **prendi_appunti** la variabile **a** (il parametro del metodo) è una *l-value*, quindi l'assegnamento **m_appunti** causa nuovamente una copia (primo, perché non abbiamo spiegato al compilatore come gestire diversamentte l'assegnamento, secondo perchè **a** NON viene considerato un valore temporaneo). 

Per risolvere questo problema dobbiamo fare due ulteriori modifiche: la prima è quella di introdurre una logica speciale _anche_ in **Appunti** per gestire quello che viene chiamato **move** (*spostamento*, ovvero assegnamento o creazione di un oggetto partendo da una *r-value*).

```cpp
    // Nella classe Appunti

    // "Rubo" l'allocazione da o
    Appunti(Appunti&& o) : m_titolo{std::move(o.m_titolo)} {
        // Invalido il puntatore in o
        o.m_titolo = nullptr;
        std::cout << "Costruttore di spostamento di Appunti " << m_titolo << "\n";
    }

    Appunti& operator=(Appunti&& a) {
        // Libero la mia allocazione
        delete m_titolo;
        // Rubo l'allocazione di a
        m_titolo = a.m_titolo;
        a.m_titolo = nullptr;
        std::cout << "Operatore di assegnamento di spostamento di Appunti " << m_titolo << "\n";
        return *this;
    }
```
I due nuovi metodi chiamati **costruttore di spostamento** e **operatore di assegnamento di spostamento** e definiscono la logica (alternativa a quella della copia) da utilizzare quando l'*origine* è un valore temporaneo. Quello che viene fatto è **rubare** l'allocazione sullo heap in modo da non dover copiare i dati. L'allocazione dell'oggetto che **subisce** l'assegnamento viene liberata.

La seconda modifica necessaria va fatta nel metodo **prendi_appunti**: per evitare che venga fatta una copia di **a** dobbiamo *produrre* una *r-value* a partire dalla *l-value*, utilizzando **std::move**:

```cpp
    void prendi_appunti(Appunti&& a) {
        m_appunti = std::move(a);
        std::cout << "Ho preso gli appunti (r-value)\n";
    }
```

In questo modo l'assegnamento **m_appunti = std::move(a);** utilizzerà l'*overload* proposto dall'operatore di assegnamento di spostamento, evitando la copia degli appunti. Visto che i metodi *originali* per gestire la copia sono ancora presenti la soluzione funziona correttamente anche con *l-values*, per esempio:
```cpp
    Appunti b{"Parallela"};
    luca.prendi_appunti(b); // b viene copiato, perché è una l-value
```
# template

I template permettono la definizione di tipi o algoritmi generici. Un esempio concreto di classi *template* sono i container della libreria standard. A partire da un tipo *non-template* possiamo facilmente rendere il nostro codice *generico*. Consideriamo il seguente codice:

```cpp
struct Tupla {
  int a;
  int b;

  void scambia() {
    auto temp{a};
    a = b;
    b = temp;
  }
};
```

La funzionalità della classe **Tupla** può essere resa generica aggiungendo le seguenti dichiarazioni:

```cpp
template<typename T>
struct Tupla {
  T a;
  T b;

  void scambia() {
    auto temp{a};
    a = b;
    b = temp;
  }
};
```

Nell'esempio usiamo **T** come parametro del template (rappresenta un tipo generico). Per istanziare il template con un tipo specifico possiamo scrivere:

```cpp
Tupla<int> t;
Tupla<double> k;
```
I template vengono istanziati *al volo*, in base al tipo specifico che viene sostitutito al tipo generico (negli esempi *int* oppure *double* si sostituiscono a *T*). Per questo motivo non possiamo normalmente separare l'implementazione in un file **.cpp**. Possiamo però implementare i metodi fuori dalla classe, avendo l'accortezza di ripetere l'intestazione del template prima di ogni metodo:

```cpp
template<typename T>
struct Tupla {
  T a;
  T b;

  void scambia();
};

template<typename T>
void Tupla<T>::scambia() {
    auto temp{a};
    a = b;
    b = temp;
}
```

# PIMPL

In C++ la struttura in memoria di un oggetto è determinata dai campi dichiarati dalla classe. Cambiando i campi tipicamente cambia anche la dimensione dell'oggetto. In aggiunta la dichiarazione dei campi privati nella dichiarazione della classe (nell'*header*) espone dei dettagli dell'implementazione e anche dei cambiamenti minimi dell'implementazione possono richiedere una ricompilazione moltre altre parti del programma. Il pattern PIMPL (Private IMPLementation) risolve questo problema spostando i campi privati in una struttura opaca.

Consideriamo questo esempio:

```cpp
// nel file recorder.h
#include <vector>

struct Recorder {
  void memorizza(int x);

private:
  std::vector<int> m_v;
};
```

Chi utilizza **Recorder** includerà il file *recorder.h*, per questo motivo se cambio un dettaglio dell'implementazione come la tipologia di container da **vector** a **list** tutte le altre parti del programma che hanno incluso *recorder.h* dovranno essere ricompilate.

Per implementare il pattern PIMPL dichiaro un puntatore a una struttura opaca nell'header e definisco la struttura nel file *.cpp*. Per semplificare la gestione della memoria e non incorrere nel problema della copia il puntatore utilizzato è di tipo *intelligente*, come **unique_ptr**:


```cpp
// nel file recorder.h
#include <memory>

struct Recorder {
  Recorder();
  ~Recorder();
  void memorizza(int x);

private:
  struct pimpl;
  std::unique_ptr<pimpl> m_pimpl;
};
```

```cpp
// nel file recorder.cpp
#include "recorder.h"
#include <vector>

struct Recorder::pimpl {
   std::vector<int> m_v;
};

Recorder::Recorder() : m_pimpl{std::make_unique<pimpl>()} {}

Recorder::~Recorder() = default; // necessario per unique_ptr

void Recorder::memorizza(int x) {
  m_pimpl->m_v.push_back(x);
}
```

# lambda

In C++ è possibile fare l'overloading del metodo **()** e permettere l'utilizzo di un oggetto come funzione. Ad esempio:

```cpp
#include <iostream>
#include <typeinfo>
using namespace std;

template <typename T>
class Comparator
{
public:
   Comparator(const T& val) : m_val{val} {};
   bool operator()(const T& x) { return x == m_val; }
private:
   const T m_val;
};
int main() {
   Comparator<int> equal_to_ten{10};
   std::cout << std::boolalpha << equal_to_ten(10) << ", " << equal_to_ten(13) << std::endl;
}
```

L'istanza di **Comparator** oltre ad essere richiamata come funzione può anche memorizzare dei valori (in questo caso **m_val**). Per ottenere qualcosa di simile, da C++ 11 è possibile dichiarare delle funzioni anonime, chiamate **lambda**:

```cpp
auto equal_to_ten = [] (int i) { return i == 10;};
```
La sintassi generale di una lambda è:
```cpp
[ capture-list ] ( params ) -> tiporitorno { body }
```
Il tipo di ritorno può essere omesso. Se la lambda dipende da variabili esterne è necessario indicare come catturarle nella *capture-list*. Con **&** catturiamo tutto per riferimento, con **=** tutto per valore. Con **&nomevar** possiamo catturare una variabile specifica per riferimento, mentre **nomevar** indica che la variabile è catturata per valore.

```cpp
int x {10};
int y {10};

auto equal_by_reference = [&] (int i) { return i == x;};
auto equal_by_value = [=] (int i) { return i == x;};
auto equal_by_value_ref = [=,&y] (int i) { return x == y && i == x;};
```