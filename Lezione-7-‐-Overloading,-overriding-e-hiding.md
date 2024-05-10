# Overloading

Quando una funzione o un metodo viene ridefinito con lo stesso nome e parametri diversi abbiamo quello che è chiamato **overloading**. Per esempio:

```cpp
class Example {
public:
    void f(double x)
    {
        cout << "f(double x)" << endl;
    }
    void f(int x)
    {
        cout << "f(int x)" << endl;
    }
};
```
Il metodo **f** ha due varianti (*overload*): una che accetta un parametro di tipo **double** e una che accetta un parametro di tipo **int**. In base al valore utilizzato per la chiamata, il compilatore sceglierà l'implementazione più corretta.

# Overriding

L'overriding è la sovrascrittura di un metodo polimorfico (*virtual*) in una classe derivata. È possibile fare l'override solo dei metodi polimorfici. Per indicare un override è utile usare il suffisso **override**. Esempio:

```cpp
class Base {
public:
    virtual void f(double x)
    {
        cout << "Base::f(double x)" << endl;
    }
};

class Derived : public Base {
public:
    void f(double x) override
    {
        cout << "Derived::f(double x)" << endl;
    }
};
```

Grazie al polimorfismo, la risoluzione di **f** viene fatta a runtime (**binding dinamico**). Se togliessimo **virtual** dal metodo **f** nella classe **Base** il suffisso **override** nella classe **Derived** produrrebbe un errore.

# Hiding
A differenza di linguaggi come Java, non è possibile fare l'overloading di un metodo di una classe base all'interno di una classe derivata.
Esempio:

```cpp
#include <iostream>
using namespace std;
class Base {
public:
    virtual void f(double x)
    {
        cout << "Base::f(double x)" << endl;
    }
};

class Derived : public Base {
public:
    // Queste 2 versioni di f nascondono quelle di Base

    void f()
    {
        cout << "Derived::f()" << endl;
    }

    void f(int x)
    {
        cout << "Derived::f(int x)" << endl;
    }
};
```
In questo codice le due varianti di **f** (overload) della classe **Derived**, nascondono quella della classe **Base**. Questa situazione porta a usare **f(int)** anche quando il parametro è di tipo **double** (se stiamo utilizzando un'istanza di derived) e prende il nome di *hiding*.

Per risolvere questa situazione ho diverse possibilità. La prima è quella di ridefinire **f** in **Derived**, delegando l'implementazione a quella di **Base**:

```cpp
class Derived : public Base {
public:
    void f(double x) {
       Base::f(x);
    }

    void f()
    {
        cout << "Derived::f()" << endl;
    }

    void f(int x)
    {
        cout << "Derived::f(int x)" << endl;
    }
};
```
La seconda possibilità è *forzare* l'utilizzo dell'implementazione di **Base**, per esempio:
```cpp
  Derived d;
  d.Base::f(3.14); 
```

La terza possibilità è quella di *importare* il simbolo **f** da **Base** in **Derived**, attraverso l'uso di **using**:
```cpp
class Derived : public Base {
public:
    using Base::f;
    void f()
    {
        cout << "Derived::f()" << endl;
    }

    void f(int x)
    {
        cout << "Derived::f(int x)" << endl;
    }
};
```
In questo modo tutte le definizioni di **f** verranno rese visibili e disponibili nella classe **Derived**.

# Default
Attraverso la parola chiave **default** è possibile richiedere al compilatore l'implementazione predefinita di un metodo (per esempio, il costruttore). Consideriamo il caso di una classe che dichiara un costruttore di copia:

```cpp
struct Foo {
  Foo(const Foo& x) { ... }
};
```
Il costruttore di copia rende impossibile l'istanziazione della classe attraverso il costruttore di default. Possiamo però *ripristinarlo* attraverso una dichiarazione che richiede l'implementazione di *default*:
```cpp
struct Foo {
  Foo(const Foo& x) { ... }
  Foo() = default;
};
```

# Delete
Attraverso la parola chiave *delete* è possibile impedire l'utilizzo di un metodo. Supponiamo ad esempio di voler impedire la copia di un oggetto. Possiamo dichiarare l'operatore di assegnamentdo di copia e il costruttore di copia come *deleted*:
```cpp
struct Foo {
  Foo(const Foo&) = delete;
  Foo& operator=(const Foo&) = delete;
};
```

# Final
Con la parola chiave *final* possiamo impedire la derivazione di una classe o l'override di un metodo. Per impedire che una classe possa essere derivata / specializzata mettiamo la parola chiave **final** dopo la dichiarazione:
```cpp
class Base final
{
};
```
Per impedire che si possa fare l'override di un metodo polimorfico, mettiamo **final** in fondo alla dichiarazione:
```cpp
class Base
{
public:
    virtual void f() const {}
};

class Derived : public Base
{
public:
    void f() const final override {}
};

class Derived2 : public Derived
{
public:
    void f() const override {} // ERRORE!
};
```