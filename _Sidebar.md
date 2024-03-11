## Tipi definiti dall'utente (enum)

A volte i tipi di dato messi a disposizione dal linguaggio ci vanno un po' stretti. Nei nostri programmi magari vogliamo indicare in modo più chiaro la tipologia di informazioni con cui stiamo lavorando, oppure vogliamo aggregare più dati dentro un'unica struttura. Vediamo quindi come l'utente (cioè noi) può definire dei tipi.

Come nel linguaggio C posso creare degli enumerativi con la parola chiave **enum**. A differennza di C++ non è necessario usare **typedef** per poter usare l'enumerativo senza ripetere ogni volta **enum**:

```cpp
enum Colore {
   Rosso, Giallo, Verde
};
```

Successivamente posso usare l'enumerativo *Colore* nel mio codice:

```cpp
void cambiaColore(Colore c) {
// ..
}

int main() {
  cambiaColore(Colore::Rosso); // opzionalmente posso indicare lo "scope" 
  Colore c2{Verde}; 
}
```
Come in C gli enum NON sono fortemente tipizzati, quindi è possibile che vengano convertiti in modo automatico a un tipo aritmetico (numero):

```cpp
int c1{Rosso}; // la conversione da Colore a int è possibile
Colore c2{Verde};
if (c2 == 3) { // la conversione da Colore a int è possibile
        // ..
}
```

## Enum... ma con classe

In C++ 11 sono stati introdotti degli enum fortemente tipizzati la cui conversione a un tipo aritmetico è possibile solo in modo esplicito (vedremo come si fa più avanti). 
Per dichiarare un enum di questo tipo si usa **enum class** (che a dispetto del nome NON c'entra con le classi):

```cpp
enum class Color {
    Red, Yellow, Green
};
```

L'utilizzo di un tipo **enum class** è simile a quello di **enum**, ma è sempre necessario indicare lo scope:

```cpp
void changeColor(Color c) {
}

int main() {
  changeColor(Color::Green); // Ok
  // changeColor(Green); // Errore

  // int c3{Red}; // la conversione da Color a int NON è possibile
  Color c4{Color::Green};
  /*if (c4 == 3) { // la conversione da Colore a int NON è possibile
      // ..
  }*/
}
```
## Struct

Arriviamo infine a **struct**, che come in C permette di definire delle strutture dati. Anche qui notiamo una differenza: in C++ non è necessario usare **typedef** per poter usare la struttura senza ripetere ogni volta la parola chiave **struct**:

```cpp
// typedef non necessario in C++
struct Persona {
   int eta;
   int altezza;
};


int main() {
    Persona p; // Posso usare direttamente il tipo Persona
    p.eta = 42;
    p.altezza = 175;
}
```

Nuovamente un promemoria per chi arriva da Java: la dichiarazione di **p** crea una *Persona* sullo stack, quindi posso già utilizzare questo "oggetto" e accedere ai suoi campi (in questo casto *eta* e *altezza*).

## Verso la programmazione a oggetti e oltre

Come in Java, anche con C++ possiamo programmare "a oggetti". Iniziamo con la dichiarazione di una **struct** (che già conosciamo dal linguaggio C e dalla sezione precedente)... per questo esempio vogliamo implementare il tipo **Frazione**. Dividiamo la dichiarazione (che andrà nel file *frazione.h*) e l'implementazione (che andrà nel file *frazione.cpp*):

```cpp
// frazione.h
#ifndef FRAZIONE_H
#define FRAZIONE_H

struct Frazione {
    int numeratore;
    int denominatore;
};

Frazione creaFrazione(int num, int den);
void stampa(const Frazione& f);

#endif // FRAZIONE_H
```

Oltre alla struttura, che contiene due campi d tipo **int** per numeratore e denominatore, dichiariamo due metodi: il primo (chiamato **creaFrazione** ci permette di *costruire* una nuova Frazione (verificando che il denominatore sia diverso da 0), mentre **stampa** permette di scrivere sul terminale il valore della frazione.
Passiamo all'implementazione:

```cpp
// frazione.cpp
#include "frazione.h"
#include <iostream>

Frazione creaFrazione(int num, int den) {
   Frazione f;
   f.numeratore = num;
   if (den == 0) {
     f.denominatore = 1;
   } else {
     f.denominatore = den;
   }
   return f;
}

void stampa(const Frazione& f) {
  std::cout << f.numeratore << "/" << f.denominatore << " = " << (double(f.numeratore) / f.denominatore) << '\n';
}
```
Possiamo poi utilizzare la nostra frazione come segue:

```cpp
int main() {
    Frazione f{creaFrazione(3,5)};
    stampa(f);
}
```
Abbiamo però un problema in questa soluzione: non vige nessun obbligo di costruire una frazione con **creaFrazione**, quindi il controllo che facciamo sul valore del denominatore può essere facilmente aggirato. Per esempio:

```cpp
int main() {
    Frazione f;
    f.denominatore = 0;
    stampa(f); // Divisione per 0!
}
```

Quello che ci manca (ma che adesso aggiungermo) è un meccanismo di *encapsulation / information hiding"...
Modifichiamo la nostra struttura dati come segue:

```cpp
// frazione.h
#ifndef FRAZIONE_H
#define FRAZIONE_H

// Dichiarazione di una "classe" con struct
struct Frazione {
    double valore; // Il livello di accesso predefinito è public!
private: // "Apre" una sezione private
    int numeratore;
    int denominatore;
public: // "Apre" una sezione public

    // Metodo
    void stampa();

    // Come in Java il costruttore è un metodo che ha
    // lo stesso nome della classe
    Frazione(int num, int den);

protected: // "Apre" una sezione protected
    // ..
};

#endif // FRAZIONE_H
```

Cosa abbiamo cambiato? Nella **struct** abbiamo introddotto delle sezioni con **public:**, **private:** e **protected:**. Queste sezioni permettono di definire il livello di accessibilità dei campi che seguono. Per *defaul* il livello di accessibilità di una **struct** è **public**. Un'altra importante modifica è stata quella di trasformare le funzioni *creaFrazione* e *stampa* in un *costruttore*, rispettivamente un *metodo* della classe **Frazione**. 

Il *costruttore*, come in Java, è un metodo che permette di inizializzare un oggetto (istanza), e ha lo stesso nome della classe. 

Vediamo adesso l'implementazione (nel file **frazione.cpp**):

```cpp
#include "frazione.h"
#include <iostream>

// con Frazione:: dichiaro che il metodo stampa
// che sto implementando è quello di Frazione
void Frazione::stampa() {
    // visto che sono nello scope di Frazione posso
    // accedere direttamente ai campi
    std::cout <<
        numeratore << "/" << denominatore << "\n";
    // this c'è anche in C++ ma è un puntatore
    // quindi va dereferenziato per accedere ai membri
    // o devo usare ->
    std::cout <<
        this->numeratore << "/" << this->denominatore << "\n";
}

// Come in Java il costruttore è un metodo che ha
// lo stesso nome della classe
Frazione::Frazione(int num, int den) {
    if (den == 0) {
        denominatore = 1;
    } else {
        denominatore = den;
    }
    numeratore = num;
}
```
Per "spiegare" al compilatore che la definizione del construttore e del metodo **stampa** appartengono al tipo **Frazione** aggiungiamo il "prefisso" **Frazione::** davanti al nome del metodo. Come in Java posso accedere direttamente ai campi della classe o posso usare **this**: ricordate però che in C++ **this** è un puntatore verso l'oggetto, quindi va dereferenziato!

## Implementazione inline
La separazione tra dichiarazione e implementazione permette di "ottimizzare" il processo di compilazione. Se cambio qualcosa nel file *.cpp* non sarà necessario ricompilare tutti gli "utilizzatori" della classe, ma solo procedere con il link del nuovo file oggetto. In C++ è però ugualmente possibile dichiarare una classe e inserire direttamente l'implementazione nel file *header*:

```cpp
#ifndef FRACTION_H
#define FRACTION_H
#include <iostream>

class FrazioneInline {
    double valore; // private!
private:
    int numeratore;
    int denominatore;
public:
    // definizione inline
    FrazioneInline(int num, int den) {
        if (den == 0) {
            denominatore = 1;
        } else {
            denominatore = den;
        }
        numeratore = num;
    }
    // definizione inline
    void print() {
        std::cout << numeratore << "/" << this->denominatore << '\n';
    }

    int getNumeratore() {
        return numeratore;
    }
protected:
    // ..
};

#endif // FRAZIONE_H
```

Cosa cambia? Dal punto di vista dell'utilizzo praticamente nulla, ma dietro le quinte i metodi che sono implementati dentro la struct sono implicitamente **inline**. 

## Struct vs Class
Per dichiarare una classe possiamo usare indistintamente la parola chiave **struct** oppure **class**. L'unica differenza riguarda il livello di visibilità predefinito, che è **public** per le **struct** e **private** per le **class**.



## Costruttori e dintorni

Il costruttore ha il compito di inizializzare gli oggetti (le instanze) di una classe. Quando ci troviamo nel *body* del costruttore (tra le graffe) l'oggetto è però già stato inizializzato (anche se i campi *numeratore* e *denominatore* in questo caso non lo sono).
Possiamo fornire un valore predefinito per inizializzare questi due campi in due modi. Il primo è indicare i valori predefiniti direttamente nella dichiarazione:

```cpp
// frazione.h
// (...)
struct Frazione {
// (...)
    int numeratore{0};
    int denominatore{1}
// (...)
};
```

In alternativa (o in aggiunta, se ho altri campi da inizializazre) posso utilizzare quella che è chiamata *init-list*. La *init-list* va scritta nel **costruttore** nel seguente modo:
```cpp
Frazione::Frazione(int num, int den)
    : numeratore{num}, denominatore{den == 0 ? 1 : den}  // init-list
{
}
```
Va perciò separata con il simbolo **:** seguito da una lista, separata da virgole, delle inizializzazioni dei campi dell'oggetto. Ogni campo può essere inizializzato una sola volta. Anche se il *body* del costruttore risulta vuoto è obbligatorio lasciare le parentesi graffe.

## Passare la mano tra un costruttore e l'altro
Supponiamo di voler permettere la costruzione di una frazione con zero, uno o due parametri. Sappiamo che in C++ è possibile l'overloading, quindi possiamo dichiarare più varianti del metodo costruttore:
```cpp
// frazione.h
// (...)
struct Frazione {
// (...)
   Frazione();
   Frazione(int num);
   Frazione(int num, int den);
// (...)
};
```
Per quanto riguarda l'implementazione vorremmo che i costruttori con zero e un parametro utilizzino il costruttore già esistente.
Per fare questo è importante evitare un errore comune per chi arriva da Java, ovvero scrivere qualcosa come:

```cpp
Frazione::Frazione() {
  Frazione{0,1};
}

Frazione::Frazione(int num) {
  Frazione{num,1}; 
}
```
Questo codice in realtà crea un oggetto temporaneo di tipo **Frazione** anziché delegare la costruzione al costruttore esistente.
La sintassi corretta utilizza la *init-list*:
```cpp
Frazione::Frazione() : Frazione{0,1} {
}

Frazione::Frazione(int num) : Frazione{num,1} {
}
```

Dopo la "chiamata" al costruttore **Frazione(int,int)** non è possibile fare nessun altra inizializzazione!


## Una soluzione più pulita in C++

La soluzione precedente, che sfrutta l'overloading, è superflua in C++. Possiamo infatti sfruttare la possibilità di assegnare un valore predefinito ai parametri del costruttore e snellire il codice. Per permettere l'istanziazione di una Frazione con zero, uno o due argomenti possiamo infatti scrivere:

```cpp
// frazione.h
// (...)
struct Frazione {
// (...)
   Frazione(int num = 0, int den = 0);
// (...)
};
``` 

## Il const in fondo al metodo

Consideriamo il seguente esempio di codice che utilizza la classe *Frazione*:

```cpp
#include "frazione.h"

void mostra(const Frazione& f) {
  f.stampa();
}

int main() {
  Frazione frac{3,4};
  mostra(frac);
}
```

Il codice compila? No, perché?
Il problema è che la funzione **stampa** non può garantire che il vincolo **const** sia soddisfatto e che lo stato dell'oggetto non venga modificato. Per ovviare al problema, dobbiamo sottoscrivere un *contratto* con il compilatore impegnandoci a non modificare lo stato (i campi) di un oggetto Frazione nel metodo **stampa**. Per farlo, la dichiarazione del metodo va cambiata aggiungendo **const** alla fine. Questo andrebbe fatto per tutti i metodi che NON modificano lo stato dell'oggetto, per esempio i *getters*. Nel nostro caso:
```cpp
struct Frazione {
    (...)
    void stampa() const ;
    (...)
}
``` 
Il **const** modifica la signature del metodo, ed è perciò necessario fare la stessa modifica anche nell'implementazione (nel file *.cpp*):
```cpp
(...)
void Frazione::stampa() const {
   (...)
}
```
In questo modo se proviamo a modificare lo stato (per esempio *numeratore* o *denominatore*) in **stampa** otterremmo un errore da parte del compilatore. Avremo però guadagnato la possibilità di richiamare tale metodo anche quando stiamo utilizzando un oggetto Frazione (o un riferimento a un oggetto) di tipo **const**.

## Costruttore di conversione

Potrebbe sembrare sorprendente, ma il codice seguente non presenta nessun errore:

```cpp
Frazione f;
f = 5;
```
Com'è possibile che l'assegnamento di un intero (5) ad una variabile di tipo *Frazione* (f) possa funzionare? Il segreto sta nelle *conversioni automatiche* che il compilatore può fare quando svolge il suo lavoro. Nello specifico, il compilatore trasforma il *5* in una Frazione utilizzando il costruttore che abbiamo dichiarato (quindi viene assegnato il valore *5/1*).

In generale i costruttori che ammettono *un solo parametro* sono automaticamente considerati *costruttori di conversione* e possono essere utilizzati per convertire il tipo del parametro nel tipo della classe.

Quindi nel nostro caso, il costruttore che abbiamo dichiarato, cioè:

```cpp
// frazione.h
// (...)
struct Frazione {
// (...)
   Frazione(int num = 0, int den = 0);
// (...)
};
``` 

è considerato un costruttore di *conversione* da **int** a **Frazione**, perché è ammesso il suo utilizzo con un solo argomento di tipo *int*. 
Se volessimo impedire la conversione automatica con questo costruttore dobbiamo aggiungere la parola chiave **explicit**:

```cpp
// frazione.h
// (...)
struct Frazione {
// (...)
   explicit Frazione(int num = 0, int den = 0);
// (...)
};
```

con questa modifica il codice seguente risulta errato:

```cpp
Frazione f;
f = 5; // errore, impossibile assegnare int a Frazione
```

## Overloading degli operatori

In C++ è possibile *sovraccaricare* non solo le funzioni / i metodi ma anche gli operatori. Questa possibilità risulta particolarmente utile quando si implementano dei tipi *matematici*, perché risulta più semplice utilizzarli. Per la classe frazione vogliamo implementare gli operatori per incrementare o decrementare una frazione, cioè **+=** e **-=**. L'*overloading* di questi due operatori è relativamente semplice, ci basta dichiarare (e poi implementare) i seguenti metodi:

```cpp
// frazione.h
// (...)
struct Frazione {
// (...)
    Frazione& operator += (const Frazione& f);
    Frazione& operator -= (const Frazione& f);
}
```

Come indicato, basta aggiungere **operator** davanti all'operatore. I parametri di un operatore dipendono dalla tipologia di operatore. Per quelli indicati l'utilizzo sarà:

```cpp
Frazione f{3,7};
Frazione g{2,5};
f += g;
g -= f;
```

Sia **+=** che **-=** sono operatori binari, che *vogliono* due *frazioni*. Il parametro che sta a sinistra dell'operatore è il primo operando, ed è **implicito** nel metodo (corrisponde a **this**), mentre il parametro che sta a destra è quello che passiamo esplicitamente al metodo (parametro **f**). Utilizziamo il passaggio per riferimento per evitare la copia (non necessaria) della frazione da aggiungere o togliere. Il tipo di ritorno è invece il risultato dell'espressione, che tipicamente corrisponde al riferimento all'oggetto che abbiamo incrementato o decrementato. Come per gli altri metodi è possibile optare per un'implementazione inline (nel file *.h*) o separata (nel file *.cpp*).

Riportiamo di seguito l'implementazione dell'operatore **+=**:

```cpp
Frazione &Frazione::operator +=(const Frazione &f) {
    int temp_numeratore { f.numeratore *
                       denominatore };
    denominatore *= f.denominatore;
    numeratore *= f.denominatore;
    numeratore += temp_numeratore;
    return *this;
}
```

## Overloading degli operatori come funzioni *standalone*

Gli operatori possono essere sovraccaricati anche senza modificare la classe (in questo caso Frazione). Possiamo infatti implementare degli operatori come funzioni standalone esterne alla classe. Ad esempio, se volessimo sovraccaricare l'operatore **+** e permettere la somma di due Frazioni possiamo definire:

```cpp
Frazione operator+(Frazione a, const Frazione& b)
{
  return a += b;
}
```
Per poter implementare un operatore come funzione standalone a volte è necessario disporre dei metodi per cambiare lo stato dell'oggetto, oppure, come in questo caso, sfruttiamo un altro operatore già presente.
Un operatore che può tornare utile e che può essere implementato come funzione standalone è **<<** per i tipi **ostream** (come **cout**):

```cpp
ostream& operator << (ostream& o, const Frazione& f)
{
  o << f.getNumeratore() << "/" << f.getDenominatore();
  return o;
}
```

Con questa definizione possiamo *stampare* a schermo il valore di una frazione.
```cpp
Frazione f{3,5};
cout << f;
```

La scelta tra l'implementazione **come metodo**  o come **funzione standalone** dipende da diversi fattori. Uno è sicuramente la possibilità o meno di modificare la classe (nel caso precedente non possiamo modificare la classe *ostream*, perciò siamo obbligati a fare l'*overloading* con una funzione standalone). In altri casi, la funzione standalone permette più flessibilità, per esempio di ottenere la proprietà commutativa dell'operatore anche quando sono necessarie delle conversioni:

Per esempio, sappiamo che la somma di frazioni gode della proprietà commutativa, quindi a+b = b+a. Traducendo questo in codice:

```cpp
Frazione f{3,5};
Frazione g{2,8};
```

posso scrivere indistintamente:

```cpp
f+g;
```
oppure 

```cpp
g+f;
````

Se però introduco dei tipi che devono essere convertiti potrei avere dei problemi. 
Consideriamo un'implementazione della sottrazione di frazioni implementata come metodo della classe **Frazione**:

```cpp
// frazione.h
// (...)
struct Frazione {
// (...)
    Frazione operator - (const Frazione& f) const;
}
```

```cpp
Frazione Frazione::operator-(const Frazione& f) const
{
  Frazione temp = *this;
  return temp -= f;
}
```

In questo caso il primo operando è per forza **this**, perciò la sottrazione seguente funzionerà correttamente:



```cpp
Frazione f{7,9};
Frazione g;
g = f-6;
````
perché il compilatore converte automaticamente **6** in una *Frazione* per poter effettuare la sottrazione. Mentre il codice seguente non funzionerà:

```cpp
Frazione f{7,9};
Frazione g;
g = 6-f;
````

Se cosideriamo la somma (che abbiamo implementato come funzione standalone) entrambe le varianti saranno compilate, perché entrambi gli operandi possono essere convertiti.

## Operatore di conversione

Se il costruttore di conversione permette di passare da un tipo *arbitrario* al tipo dichiarato dalla classe, ecco che un operatore di conversione permette di fare l'operazione inversa. Se volessi ad esempio permettere la conversione di una *Frazione* in un *double* mi basterebbe dichiarare l'operatore di conversione seguente:

```cpp
// frazione.h
// (...)
struct Frazione {
// (...)
operator double () const {
  return (double) numeratore / denominatore;
}
}
```

Rendendo il codice seguente perfettamente funzionante:

```cpp
Frazione k{4,2};
double t;
t = k;
```
Gli operatori di conversione possono essere implementati solo come metodi di classe (NON come funzioni standalone).


## Operatori unari

Alcuni opeatori possono essere usati  in forma binaria o unaria. Per esempio, l'operatore **-** può essere utilizzato per effettuare una sottrazione o per ottenere un valore negativo. 
Vediamo come queste due varianti possono essere implementate (in questo caso come funzioni standalone):

```cpp
// Operatore binario
Frazione operator-(Frazione a, const Frazione& b)
{
  return a -= b;
}

// Operatore unario
Frazione operator-(const Frazione& a)
{
  return Frazione{ - a.getNumeratore(), a.getDenominatore() };
}
```
Se l'operatore unario fosse implementato come metodo non sarebbe necessario indicare il parametro *a*:

```cpp
// Operatore unario
Frazione Frazione::operator-() const
{
  return Frazione{ - getNumeratore(), getDenominatore() };
}
```

## Prefix, postfix

Alcuni operatori possono essere usati sia in modalità prefix (prima) che postfix (dopo). Ad esempio, l'operatore **++** può essere usato in due modi:

```cpp
Frazione f{6,7};
f++; // postfix
++f; // prefix
```

Possiamo fare l'*overloading* di questi due operatori nel seguente modo (consideriamo in questo caso l'implementazione tramite funzioni standalone, anche se sarebbe possibile l'implementazione come metodo):

```cpp
// Prefix
Frazione& operator++(Frazione& f)
{
  return f += 1;
}

// Postfix
Frazione operator++(Frazione& f, int)
{
  Frazione x{f};
  f += 1;
  return x;
}
```

Nella variante postfix notiamo la necessità di salvare il valore corrente della frazione prima di fare l'incremento e la presenza di un parametro *fittizio* **int** per distinguere l'implementazione da quella prefix.
