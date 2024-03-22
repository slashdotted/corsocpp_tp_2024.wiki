## Composizione di oggetti

La composizione di oggetti può essere fatta in diversi modi. Consideriamo il seguente esempio di codice:

```cpp
#include <iostream>
using namespace std;
struct Label {
  Label(string t) : m_text{t} {
    cout << "Creating Label " << m_text << endl;
  }
private:
  string m_text;
};

class Box {
  public:
  Box(string e) : m_label{e} {
    cout << "Creating Box" << endl;
  }
};
private:
  Label m_label;
};
```
In questo esempio, un oggetto di tipo **Box** è composto da un oggetto di tipo **Label**, che a sua volta è composto da un oggetto di tipo **std::string**:

```
        +-------------------+                                        
        | Box               |                                        
        |                   |                                        
        |+-----------------+|                                        
        | Label            ||                                        
        ||+---------------+||                                        
        |||std::string    |||                                        
        |||               |||                                        
        ||+---------------+||                                        
        |+-----------------+|                                        
        +-------------------+ 
```

Possiamo osservare l'ordine di creazione degli oggetti grazie al messaggio che viene scritto a schermo dal costruttore di **Box** e **Label**.

Un altro modo per comporre questi oggetti è il seguente:

```cpp
#include <iostream>
using namespace std;
struct Label {
  Label(string t) : m_text{t} {
    cout << "Creating Label " << m_text << endl;
  }
private:
  string m_text;
};

class Box {
public:
  Box(string e) : m_label{new Label{e}} {
    cout << "Creating Box" << endl;
  }
private:
  Label *m_label;
};
```
Nel costruttore di **Box** abbiamo un'allocazione esplicita di memoria, con **new**, perciò l'oggetto di tipo **Label** in questo caso viene allocato sullo *heap*:

```
        +------------------+                                         
        | Box              |                                         
        |+----------------+|                        HEAP                    
        | Label*         --------------------+-----------------+     
        ||                ||                 | Label           |     
        |+----------------+|                 |+---------------+|     
        +------------------+                 ||std::string    ||     
                                             ||               ||     
                                             |+---------------+|     
                                             +-----------------+     
                                                                   
```
Come visto nelle precedenti lezioni, in C++ non c'è un garbage collector, quindi la domanda è: l'oggetto **Label** viene deallocato?
La risposta è, purtroppo, NO! 
Dobbiamo, da qualche parte, inserire un **delete** corrispondente per liberare esplicitamente la memoria. Ma dove va messo questo *delete*? A rigor di logica possiamo/dobbiamo deallocare l'oggetto **Label** quando smettiamo di utilizzare **Box** (se l'oggetto **Box** fosse sullo stack ci aspettiamo che questa distruzione avvenga quando usciamo dallo scope).

## Benvenuto al distruttore
In C++ possiamo definire un metodo chiamato **distruttore** che ha lo scopo di *spiegare* al compilatore cosa deve succedere alla distruzione di un oggetto (istanza della classe). In parole povere, il **distruttore** deve distruggere quello che il **costruttore** ha creato.

Il distruttore è un metodo con la seguente *signature*:
```cpp
~ClassName()
```
ovvero, ha lo stesso nome della classe, ma preceduto dal carattere *~* (tilde).
Nel nostro caso il **distruttore** di *Box* dovrà deallocare la memoria allocata per l'oggetto **Label**:
```cpp
~Box() {
  cout << "Destroying Box" << endl;
  delete m_label;
}
```
Il messaggio non è necessario, mentre il **delete** sì. Il distruttore viene invocato automaticamente quando un oggetto viene distrutto: se l'oggetto è sullo stack il distruttore viene invocato quando si esce dallo scope, se l'oggetto è sullo heap quando si utilizza l'operatore **delete** (per le variabili statiche il distruttore viene invocato prima della fine del programma).

## Il pattern RAII

Per evitare di dimenticare la deallocazione delle risorse, in C++ vige la seguente *regola*: **Resource Acquisition Is
Initialization (RAII)**, che può essere tradotto come *l'acquisizione di risorse va fatta durante l'inizializzazione (nel costruttore)* mentre *il rilascio delle risorse va fatto nel distruttore*. Adottare il pattern RAII permette di evitare allocazioni *selvagge* che possono portare a dimenticarsi di deallocare delle risorse (nel caso della memoria, portando a un *memory leak*).

## Copia

L'allocazione esplicita di una risorsa nel costruttore (e deallocazione nel distruttore, secondo il pattern RAII) non risolve completamente il problema quando si gestiscono risorse che stanno *fuori* dall'oggetto. Consideriamo ad esempio cosa succede quando creiamo un oggetto di tipo **Box**...

```cpp
Box b{"John"};
```
In memoria (sullo *stack*) avremo un oggetto di tipo **Box** identificato dalla variabile **b**, mentre sullo *heap* un oggetto di tipo **Label**: 

```
              STACK
   b->  +------------------+                                         
        | Box              |                                         
        |+----------------+|                       HEAP                    
        | Label*         --------------------+-----------------+     
        ||                ||                 | Label           |     
        |+----------------+|                 |+---------------+|     
        +------------------+                 ||std::string    ||     
                                             || "John"        ||     
                                             |+---------------+|     
                                             +-----------------+     
                                                                   
```

Supponiamo di passare *b* per valore ad una funzione:

```cpp

void foo(Box c) {
(...)
}
(...)

foo(b);
```
Il passaggio per valore crea una copia di *b*. La copia viene effettuata copiando i campi di *b* nell'oggetto *c*,
perciò durante l'esecuzione di **foo** il puntatore all'oggetto **Label** verrà copiato, generando la situazione seguente:

```
              STACK
   b->  +------------------+                                         
        | Box              |                                         
        |+----------------+|                       HEAP                    
        | Label*         --------------------+-----------------+     
        ||                ||              |  | Label           |     
        |+----------------+|              |  |+---------------+|     
        +------------------+              |  ||std::string    ||     
                                          |  || "John"        ||     
                                          |  |+---------------+|     
                                          |  +-----------------+   
                                          |
   c->  +------------------+              |                         
        | Box              |              |                           
        |+----------------+|              |                             
        | Label*         -----------------|
        ||                ||                 
        |+----------------+|                 
        +------------------+  
                                                                   
```
Quindi **b** e **c** si *condividono* lo stesso oggetto di tipo **Label**. Cosa succede quando **foo** termina? La variabile **c** esce dallo scope e l'oggetto viene distrutto, il distruttore viene richiamato e... l'oggetto **Label** viene deallocato!
Il nostro **Box** originale (variabile **b**) rimane quindi con un puntatore verso un oggetto che non esiste più: quando anche **b** viene distrutto si produrrà  un tentativo di distruggere nuovamente l'oggetto **Label**, con un errore dovuto al *double free*. 

Un problema dovuto alla copia lo si può incontrare anche nel seguente esempio:

```cpp
Box b{"John"};
Box c{"Paul"};
```

Graficamente la situazione in memoria risulta essere.

```

              STACK
   b->  +------------------+                                         
        | Box              |                                         
        |+----------------+|                       HEAP                    
        | Label*         --------------------+-----------------+     
        ||                ||                 | Label           |     
        |+----------------+|                 |+---------------+|     
        +------------------+                 ||std::string    ||     
                                             || "John"        ||     
                                             |+---------------+|     
                                             +-----------------+     
                                                                   
   c->  +------------------+                                         
        | Box              |                                         
        |+----------------+|                                           
        | Label*         --------------------+-----------------+     
        ||                ||                 | Label           |     
        |+----------------+|                 |+---------------+|     
        +------------------+                 ||std::string    ||     
                                             || "Paul"        ||     
                                             |+---------------+|     
                                             +-----------------+     
```                               

Immaginiamo di fare il seguente assegnamento

```cpp
c = b;
```

Il risultato sarà:
```
              STACK
   b->  +------------------+                                         
        | Box              |                                         
        |+----------------+|                       HEAP                    
        | Label*         --------------------+-----------------+     
        ||                ||              |  | Label           |     
        |+----------------+|              |  |+---------------+|     
        +------------------+              |  ||std::string    ||     
                                          |  || "John"        ||     
                                          |  |+---------------+|     
                                          |  +-----------------+   
                                          |
   c->  +------------------+              |                         
        | Box              |              |                           
        |+----------------+|              |                             
        | Label*         -----------------|
        ||                ||                 
        |+----------------+|                 
        +------------------+ 

                                              
                                             +-----------------+     
                                             | Label           |     
                                             |+---------------+|     
                                             ||std::string    ||     
                                             || "Paul"        ||     
                                             |+---------------+|     
                                             +-----------------+   
```
Quindi non solo **b** e **c** condividono lo stesso **Label**, ma l'oggetto **Label** originariamente collegato a **c** è rimasto allocato ma senza nessuna possibilità di deallocazione (**LEAK**!)

## Costruttore di copia e operatore di assegnamento di copia

Per gestire la prima situazione (passaggio per valore) dobbiamo *spiegare* al compilatore come copiare gli oggetti di una classe. Per *default* infatti il compilatore crea delle copie con una logica predefinita che non è adatta alla situazione. Per fare ciò dobbiamo definire (fare un overload di) un **costruttore di copia** (ovvero un costruttore per costruire delle copie). Il **costruttore di copia** ha la seguente *signature*:

```cpp
ClassName(const ClassName& other);
```

Come un qualsiasi altro costruttore prende il nome dalla classe, ma come parametro abbiamo un riferimento ad un alto oggetto dello stesso tipo. Il passaggio per riferimento è importante, perché un eventuale passaggio per valore produrrebbe una richiesta *ricorsiva* per la creazione di una copia. 


Il costruttore di copia deve indicare come copiare i campi della classe. Nel nostro caso il costruttore di copia di **Box** sarà:

```cpp
Box(const Box& o)
: m_label{new Label{*o.m_label}} {
}
```
Quindi il costruttore di copia crea una nuova etichetta copiando la stringa dall'etichetta dell'oggetto **Box** di origine.

Come visto in precedenza non è solo il passaggio per valore a generare dei problemi. Anche l'assegnamento può portare ad avere due oggetti che condividono la stessa allocazione (e un'allocazione persa). Per risolvere questo problema dobbiamo anche fare l'overloading dell'**operatore di assegnamento di copia**, che ha la seguente *signature*:

```cpp
ClassName& operator=(const ClassName& other);
```

Come per il costruttore, il parametro (che è il valore che starà a destra dell'operatore *=*) è di tipo *riferimento costante a un oggetto dello stesso tipo*. Rispetto al costruttore di copia, per l'implementazione dobbiamo considerare il fatto che l'oggetto di *destinazione* (quello a sinistra dell'uguale, che possiamo referenziare con il puntatore *this*) è già stato costruito. Per la classe **Box** l'operatore può essere definito come:

```cpp
Box& operator=(const Box& o) {
  *m_label = *o.m_label;
  return *this;
}
```
Come si può vedere, il valore dell'oggetto **Label** viene semplicemente riassegnato (non c'è nessuna allocazione/ri-allocazione). Questa soluzione presuppone che gli oggetti di tipo **Label** siano in grado di gestire correttamente la loro copia.

## La regola dei tre

L'introduzione del **costruttore di copia** e dell'**operatore di assegnamento di copia** si è resa necessaria perché **Box** *gestisce* una risorsa esterna (di tipo *Label*) allocata esplicitamente sullo *heap*. Questo in origine ci aveva portato alla necessità di implementare un **distruttore**. Il problema di *deallocare* correttamente le risorse allocate nel costruttore (tramite un distruttore) e il problema della copia sono perciò legati tra di loro, tanto da portarci a una regola importante in C++ chiamata *regola dei tre*. 

La **regola dei tre** ci dice che se abbiamo bisogno di (ri-)definire uno tra i seguenti metodi, **distruttore**, **costruttore di copia**, **operatore di assegnamento di copia**, allora dobbiamo (ri-)definirli tutti e tre.

## Membri static

I campi di una classe sono normalmente associate alle singole istanze. È però possibile dichiarare dei campi condivisi tra tutte le instanze di una classe, attraverso la parola chiave **static**. Supponiamo di voler contare il numero di istanze di **Box**. Per questo dichiariamo un campo **static** chiamato *istanze* e un metodo **static** per leggere questo valore:

```cpp
class Box {
public:
  Box(string e) : m_label{new Label{e}} {
    ++istanze;
  }
  Box(const Box& o) : m_label{new Label{*o.m_label}} {
    ++istanze;
  }
  ~Box() {
    --istanze;
    delete m_label;
  }
  Box& operator=(const Box& o) {
    *m_label = *o.m_label;
    return *this;
  }
  static int getIstanze() {
    return istanze;
  }
private:
  Label *m_label;
  static int istanze;
};

```
Se compiliamo questo codice ci accorgeremo che qualcosa non funziona. Questo perché la dichiarazione di un campo *static* non è sufficiente. Infatti in C++ oltre alla dichiarazione dobbiamo fornire anche uno *storage* per questa variabile (dove la variabile esiste in memoria). Chiaramente *istanze* non può essere messa dentro ogni oggetto **Box** (visto che deve essere lo stesso intero per ogni istanza). La soluzione implica perciò l'inizializzazione di una *variabile globale*, per esempio in un file *Box.cpp*:

```cpp
// una sola volta, in qualche file .cpp, per esempio Box.cpp
int Box::instanze = 0;
```
Questa forma di inizializzazione va fatta per ogni campo *static*. Come si vede nell'esempio, per questa inizializzazione non importa se il campo è *private*.
