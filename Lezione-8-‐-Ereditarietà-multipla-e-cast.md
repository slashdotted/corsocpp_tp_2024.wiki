# Ereditarietà multipla
Vogliamo estendere la nostra gerarchia di classi *Employee*, *Lecturer* e *Researcher*, aggiungendo una nuova classe **LecturerResearcher**.
```cpp
             +--------------+              
             |  Employee    |              
             +--------------+              
                /-     -\                  
              /-         -\                
            /-             -\              
          --                 -\            
+--------------+           +--------------+
|   Lecturer   |           |  Researcher  |
+--------------+           +--------------+
        \-                       -/        
          \-                   -/          
            \                -/            
             \-            -/              
               \-        -/                
                 \-    -/                  
          +--------\--/---------+          
          | LecturerResearcher  |          
          +---------------------+                                                
```
La classe **LecturerResearcher** rappresenta un dipendente che è attivo sia nella ricerca che nell'insegnamento. Per questo motivo specializza entrambe le classi *Lecturer* e *Researcher*, aggiungendo un campo specifico di tipo *double* per indicare la percentuale di ricerca.

Definiamo perciò la classe come segue:
```cpp
#pragma once
#include <string>
#include "lecturer.h"
#include "researcher.h"

class LecturerResearcher : public Lecturer, public Researcher
{
public:
    LecturerResearcher(
        std::string name, std::string institute, int nr,
        std::string studies, std::string course,
        std::string researcharea, double research_perc);
    ~LecturerResearcher();
    std::string classname() const override;
    double researchpercentage() const;

protected:
    double m_researchperc;
};
```
Possiamo notare che le due classi che deriviamo sono indicate, una dopo l'altra, nell'intestazione della classe. È necessario indicare in entrambe le derivazioni la parola chiave **public**. Vediamo anche il campo dedicato alla percentuale di ricerca e il relativo metodo *getter*.

Per quanto riguarda l'implementazione, nel file **lecturerresearcher.cpp** troviamo:

```cpp

using std::cout;
using std::endl;
using std::string;

LecturerResearcher::LecturerResearcher(
    std::string name, std::string institute, int nr,
    std::string studies, std::string course,
    std::string researcharea, double research_perc)
    : Lecturer{name, institute, nr, studies, course},
    Researcher{name, institute, nr, researcharea},
    m_researchperc{research_perc}
{
    cout << "Costructing LecturerResearcher" << endl;
}
LecturerResearcher::~LecturerResearcher()
{
    cout << "Destroying LecturerResearcher" << endl;
}

string LecturerResearcher::classname() const
{
    return "LecturerResearcher";
}

double LecturerResearcher::researchpercentage() const
{
    return m_researchperc;
}
```
Se tentiamo di compilare e utilizzare questo codice sembra che tutto funzioni correttamente. Purtroppo però quando cerchiamo di utilizzare uno dei metodi di **Employee** otteniamo un errore che ci indica un'ambiguità. Infatti, i metodi di **Employee** sono risolvibili in due modi: attraverso un percorso che passa da **Lecturer** e attraverso un percorso che passa da **Employee**.

Per risolvere la chiamata potremmo ridefinire questi metodi in **LecturerResearcher**, oppure *forzare* un percorso nel nostro codice, per esempio:

```cpp
LecturerResearcher lr{"Guglielmo", "ISIN", 1291, "CS", "OS", "Networks", 0.5};
std::cout << lr.Lecturer::institute() << std::endl;
```
Anche se il codice compila e sembra eseguirsi correttamente rimane un problema importante: in ogni istanza di **LecturerResearcher** abbiamo due **Employee** (uno dentro l'istanza di **Lecturer** e uno dentro **Researcher**). Schematicamente infatti abbiamo:

```
+---------------------+
| LecturerResearcher  |
|                     |
|+-------------------+|
|+Lecturer-----------+|
||      Employee     ||
|+-------------------+|
||                   ||
|+-------------------+|
|+-------------------+|
||Researcher--------+||
||       Employee   |||
||------------------+||
||                   ||
|+-------------------+|
|                     |
+---------------------+
```
Come risolvere il problema (detto del *dreaded diamond*)?

# Ereditarietà virtuale
Per evitare la duplicazione di *Employee* dobbiamo rendere la derivazione di tale classe fatta da *Lecturer* e *Researcher* di tipo **virtual**. In questo modo esisterà solo un'istanza di **Employee** in ogni **LecturerResearcher**:

La dichiarazione della classe **Lecturer** va modificata come segue:
```cpp
(...)
class Lecturer : public virtual Employee
{
(...)
};
```
mentre quella di **Reseracher** diventerà:

```cpp
(...)
class Researcher : public virtual Employee
{
(...)
};
```

Se proviamo a compilare nuovamente otteniamo nuovamente un errore, questa volta perché non esiste un costruttore di *default* di **Employee** (un costruttore che non richiede parametri). Il motivo è che il costruttore di **LecturerResearcher** vuole questo costruttore per poter inizializzare **Employee**... ma non ci sono già i costruttori di **Lecturer** e di **Researcher** che chiamano il costruttore di **Employee**?

Putroppo nella nuova situazione (in **LecturerResearcher**) no! Consideriamo innanzitutto la situazione che si è venuta a creare con la derivazione *virtual*. In memoria, per ogni istanza di **LecturerResearcher** abbiamo la seguente situazione:
```
+---------------------+                           
| LecturerResearcher  |                           
|                     |     -                     
|+-------------------+|                           
||Lecturer           ||                           
||                   ||                           
||                   ||                           
||                   ||                          -
|+-------------------+|                           
|+-------------------+|                           
||Researcher         ||                           
||                   ||                           
||                   ||                           
||                   ||                           
|+-------------------+|                           
|+-------------------+|                           
||     Employee      ||                           
|+-------------------+|                           
+---------------------+                           
```
Come vediamo esiste un solo *oggetto* di tipo **Employee**. La domanda è: quando inizializziamo questo oggetto? Quando istanziamo un **Lecturer** o un **Researcher** è ovvio che l'operazione avviene prima del costruttore di queste classi (e infatti abbiamo una chiamata esplicita al costruttore di **Employee** in entrambe le classi). Per **LecturerResearcher** il problema è che non possiamo chiedere sia a **Lecturer** che a **Researcher** di inizializzare lo stesso oggetto. In questo caso le due chiamate al costruttore di **Employee** vengono ignorate, e sta al costruttore di **LecturerResearcher** intervenire. Il compilatore cerca già di fare questa inizializzazione, ma attraverso il costruttore di *default* di **Employee**, che purtroppo non è più disponibile (visto che abbiamo definito un altro costruttore). Per risolvere il problema dobbiamo quindi richiamare esplicitamente il costruttore nella init-list di **LecturerResearcher**:

```cpp
LecturerResearcher::LecturerResearcher(
    std::string name, std::string institute, int nr,
    std::string studies, std::string course,
    std::string researcharea, double research_perc)
    : Employee{name, institute, nr},
    Lecturer{name, institute, nr, studies, course},
    Researcher{name, institute, nr, researcharea},
    m_researchperc{research_perc}
{
    cout << "Costructing LecturerResearcher" << endl;
}
```

# Cast
Il **cast** è l'operazione che converte un tipo in un altro. In C++ esistono diversi tipi di cast. Di seguito studieremo il più importanti.
Nella programmazione ad oggetti il **cast** esplicito è necessario quando facciamo *downcasting*, ovvero passiamo da un *puntatore* o *riferimento* ad una classe base, verso una classe derivata.

## static_cast
Lo **static_cast** è una conversione fatta sulla base delle informazioni disponibili al compilatore. Questo rende lo **static_cast** efficiente (senza alcun costo a runtime), ma soggetto ad alcune limitazioni. Consideriamo il seguente esempio:
```cpp
    Employee giacomo{"Giacomo", "DTI", 789};
    Researcher aldo{"Aldo", "ISIN", 123, "Programming Languages"};
    Lecturer giovanni{"Giovanni", "ISEA", 456, "Electronics", "Signal Processing"};
    LecturerResearcher ada{"Ada", "ISIN", 525, "Informatics", "Operating Environments", "Databases", 0.7};
```
Benché non sia necessario, possiamo fare *upcasting* (cast verso una classe base) utilizzando **static_cast**. 
Questo cast permette di convertire dei valori:
```cpp
    // upcast
    Lecturer ada_lecturer = static_cast<Lecturer>(ada); // cast di un valore
    Lecturer ada_lecturer2 = ada; // cast di un valore
```
In questo caso avviene uno *slicing*, visto che il tipo di destinazione è più *piccolo*.
Possiamo fare *upcasting* anche di riferimenti o puntatori:
```cpp
    // upcast
    Lecturer& ref_ada_lecturer = static_cast<Lecturer&>(ada); // cast di riferimento
    Lecturer* ptr_ada_lecturer = &ada; // cast di un puntatore
```
Più interessante è invece il *downcasting*:
```cpp
    // downcast
    LecturerResearcher& ref_ada = static_cast<LecturerResearcher&>(ref_ada_lecturer);
    LecturerResearcher* ptr_ada = static_cast<LecturerResearcher*>(ptr_ada_lecturer);
```
Attraverso le informazioni disponibili in compilazione, **static_cast** è in grado di impedire alcuni tipi di cast:
```cpp
    // cast tra rami (che static_cast mi impedisce di fare)
    // Researcher& ref_ada_researcher = static_cast<Researcher&>(ref_ada_lecturer);
    // Researcher* ptr_ada_researcher = static_cast<Researcher*>(ptr_ada_lecturer);
```
Purtroppo le sole informazioni disponibili al compilatore non impediscono dei cast non validi:
```cpp
    // cast non validi (che static_cast mi PERMETTE di fare)
    LecturerResearcher& ref_lr_giovanni = static_cast<LecturerResearcher&>(giovanni);
    LecturerResearcher* prt_lr_giovanni = static_cast<LecturerResearcher*>(&giovanni);
    std::cout << "Percentuale: " << ref_lr_giovanni.researchpercentage() << '\n';
```
Infine, **static_cast** non può fare un *downcast* attraversando una derivazione di tipo **virtual**:
```cpp
    // Upcast da researcher a employee
    Employee* aldo_empl = static_cast<Employee*>(&aldo);
    // Il downcast attraverso una derivazione virtual non è possibile
    // Researcher* aldo_research = static_cast<Researcher*>(aldo_empl);
```

## dynamic_cast
Il **dynamic_cast** è una conversione fatta sulla base di informazioni disponibili a **runtime**. Per funzionare il valore di partenza deve essere un puntatore o un riferimento a un tipo **polimorfico** (un'istanza di una classe che contiene almeno un metodo *virtual*). Rispetto a *static_cast*, il **dynamic_cast** non permette la conversione di valori.

L'upcast di riferimenti o puntatori è possibile:
```cpp
    // upcast
    // Lecturer ada_lecturer = dynamic_cast<Lecturer>(ada); // cast di un valore non permesso
    Lecturer ada_lecturer2 = ada; // cast di un valore
    // upcast
    Lecturer& ref_ada_lecturer = dynamic_cast<Lecturer&>(ada); // cast di riferimento
    Lecturer* ptr_ada_lecturer = &ada; // cast di un puntatore
```
I downcast sono sempre verificati a runtime:
```cpp
    // downcast
    LecturerResearcher& ref_ada = dynamic_cast<LecturerResearcher&>(ref_ada_lecturer);
    LecturerResearcher* ptr_ada = dynamic_cast<LecturerResearcher*>(ptr_ada_lecturer);
```
Questa verifica mi permette delle conversioni (purché valide) che *static_cast* impedice:
```cpp
    // cast tra rami (che static_cast mi impedisce di fare)
    Researcher& ref_ada_researcher = dynamic_cast<Researcher&>(ref_ada_lecturer);
    std::cout << "ref_ada_researcher.researcharea():"  << ref_ada_researcher.researcharea() << '\n';
    Researcher* ptr_ada_researcher = dynamic_cast<Researcher*>(ptr_ada_lecturer);
    std::cout << "ptr_ada_researcher->researcharea():"  << ptr_ada_researcher->researcharea() << '\n';
```

Per segnalare un cast non valido, **dynamic_cast** ritorna **nullptr** nel caso di un puntatore, o lancia un'eccezione (di tipo **std::bad_cast**) nel caso di riferimenti:
```cpp
    // cast non validi
    try {
        LecturerResearcher& ref_lr_giovanni = dynamic_cast<LecturerResearcher&>(giovanni);
    } catch (...) {
        std::cout << "Cast non valido\n";
    }
    LecturerResearcher* prt_lr_giovanni = dynamic_cast<LecturerResearcher*>(&giovanni);
    std::cout << "prt_lr_giovanni=" << prt_lr_giovanni << '\n';
```
Infine, con **dynamic_cast** posso tranquillamente fare un downcast attraverso una derivazione *virtual*:
```cpp
    // Upcast da researcher a employee
    Employee* aldo_empl = dynamic_cast<Employee*>(&aldo);
    // Il downcast attraverso una derivazione virtual è possibile
    Researcher* aldo_research = dynamic_cast<Researcher*>(aldo_empl);
```


## const_cast
Il **const_cast** è l'unica tipologia di conversione che permette di rimuovere **const**. Per capirne l'utilizzo consideriamo la seguente situazione...
Abbiamo una classe **Calcolatore** che definisce un metodo per calcolare il fattoriale di un numero (metodo chiamato **fattoriale**):
```cpp
struct Calcolatore {
  unsigned long  fattoriale(unsigned long  n) const {
     unsigned long  r = 1;
     for(unsigned long  i=n;i>1;--i) {
          r = r*i;
     }
     return r;
  }
};
```
Il metodo **fattoriale** è dichiarato come **const** perché non modifica lo stato dell'oggetto. La classe **Calcolatore** viene utilizzata in altre parti del programma, ad esempio:
```cpp
#include <iostream>

// qui va la definizione di Calcolatore

void foo(const Calcolatore& c, unsigned long  v) {
  std::cout << "Fattoriale di " << v << ": " << c.fattoriale(v) << std::endl;
}

int main() {
  Calcolatore c;
  foo(c, 15);
  foo(c, 12);
  foo(c, 15);
}
```
Nell'esempio, il fattoriale di 15 viene calcolato due volte: per rendere più efficiente la nostra implementazione vogliamo memorizzare il valori calcolati in precedenza (una tecnica chiamata *memoizzazione*). Aggiungiamo perciò un contenitore alla classe **Calcolatore** per memorizzare i valori:

```cpp
#include <map>
(...)
struct Calcolatore {
  unsigned long  fattoriale(unsigned long  n) const {
    if (cache.count(n)) {
        return cache.at(n);
    } else {
     unsigned long  r = 1;
     for(unsigned long  i=n;i>1;--i) {
          r = r*i;
     }
     cache[n] = r;
     return r;
    }
  }
  private:
  std::map<unsigned long ,unsigned long > cache;
};
```
Purtroppo il nostro codice non compila più, perché per poter memorizzare un valore in **cache** dovremmo rimuovere **const** dal metodo **fattoriale** (questo perché **const** si estende anche agli oggetti che compongono **Calcolatore**). Se lo facessimo, non sarebbe più possibile usare **fattoriale** dalla funzione **foo**, perché verrebbe violato il **const** imposto al parametro **c**. 
Per risolvere il problema possiamo usare **const_cast**: nel metodo **fattoriale** prima di salvare il valore nella cache otteniamo un puntatore **non const** all'istanza corrente. In questo modo possiamo accedere ai campi senza il vincolo **const**:

```cpp
struct Calcolatore {
  unsigned long  fattoriale(unsigned long  n) const {
    if (cache.count(n)) {
        return cache.at(n);
    } else {
     unsigned long  r = 1;
     for(unsigned long  i=n;i>1;--i) {
          r = r*i;
     }
     Calcolatore* t{const_cast<Calcolatore*>(this)};
     t->cache[n] = r;
     return r;
    }
  }
  private:
  std::map<unsigned long ,unsigned long > cache;
};
```

