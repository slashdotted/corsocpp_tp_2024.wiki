## Containers

Nella libreria standard di C++ sono presenti numerose classi *container*. 

### vector
Tra le classi più utili troviamo **vector** (dichiarata nel file header **vector**). Come altre classi contenitore, **vector** è una classe *template* (generica), perciò va indicato il tipo di dato che vogliamo inserire, per esempio:

```cpp
    std::vector<int> contenitore;
```

Per aggiungere nuovi elementi in fondo al contenitore utilizziamo il metodo **push_back**:

```cpp
    // Aggiunta
    contenitore.push_back(1);
    contenitore.push_back(2);
    contenitore.push_back(3);
    contenitore.push_back(4);
    contenitore.push_back(5);
    contenitore.push_back(6);
```

Mentre per rimuovere degli elementi dobbiamo utilizzare un *iteratore*. Possiamo ottenere un iteratore per l'inizio del contenitore con il metodo **begin**. Questo iteratore può essere spostato grazie a un *overload* dell'operatore **+**. Esempio:

```cpp
    // Rimozione
    contenitore.erase(contenitore.begin());
    contenitore.erase(contenitore.begin() + 3);
```

Possiamo anche iterare sugli elementi, sia utilizzando la forma *semplice* (*for each*), sia accedendo esplicitamente agli elementi tramite un indice numerico e l'operatore **[]**:

```cpp
    // Iterare sugli elementi
    for(auto& e : contenitore) {
        e *= 2;
        std::cout << e << '\n';
    }
    // Dimensione
    std::cout << contenitore.size() << '\n';
    // Iterazione con indice
    for(auto i{0}; i < contenitore.size(); ++i) {
        std::cout << contenitore[i] << '\n';
    }
    contenitore.at(3); // accesso "sicuro"
```
Il metodo **size** ritorna la dimensione (numero di elementi). Possiamo anche utilizzare il metodo **at** per accedere ai singoli elementi: a differenza di **[]**, **at** lancia un'eccezione se l'indice non è valido.

Infine è possibile inizializzare il contenitore tramite una **initializer list** (da non confondere con la **init-list**):

```cpp
    std::vector<int> contenitore2 {1,2,3,4,5,6,7,8};
```

### list

La classe **list** implementa una lista concatenata. L'utilizzo è simile a **vector**. Esempio:

```cpp
    std::list<int> contenitore;
    // Aggiunta
    contenitore.push_back(1);
    contenitore.push_back(2);
    contenitore.push_back(3);
    contenitore.push_back(4);
    contenitore.push_back(5);
    contenitore.push_back(6);
```
L'uso degli iteratori è un po' diverso, perché dobbiamo usare la funzione **std::advance** per spostare la posizione all'interno del contenitore:

```cpp
    // Rimozione
    contenitore.erase(contenitore.begin());
    auto it{contenitore.begin()};
    std::advance(it, 3);
    contenitore.erase(it);
```

L'iterazione con *for each* è invece identica a quella di **vector**:

```cpp
    // Iterare sugli elementi
    for(auto& e : contenitore) {
        e *= 2;
        std::cout << e << '\n';
    }
```

Come per vector possiamo utilizzare **size** per conoscere il numero di elementi:
```cpp
    // Dimensione
    std::cout << contenitore.size() << '\n';
```

Infine, gli operatori supportano la dereferenziazione, che permette di accedere direttamente all'elemento:
```cpp
    auto e{*it}; // accesso agli elementi
    std::cout << e << '\n';
```

Anche **list** supporta l'inizializzazione tramite initializer list:

```cpp
    std::list<int> contenitore2 {1,2,3,4,5,6,7,8};
```

### map

La classe **map** implementa un array associativo (chiave-valore) basato su un albero (simile a **TreeMap** di Java):
```cpp
std::map<std::string,std::string> mappa;
```

L'aggiunta di un elemento viene fatta con l'operatore **[]**:

```cpp
    mappa["Corso"] = "Approfondimento Linguaggi";
```

Per verificare se un elemento (chiave) esiste nella map utilizzo il metodo **count**:

```cpp
    // Verifica se una chiave esiste:
    // SBAGLIATO:
    //if (mappa["Scuola"] != nullptr) {
    //    std::cout << "La chiave Scuola esiste\n";
    //}
    // GIUSTO:
    if (mappa.count("Scuola") == 1){
        std::cout << "La chiave Scuola esiste\n";
    }
```

Infine per rimuovere un elemento (chiave) utilizzo il metodo **erase**:

```cpp
    // Rimozione
    mappa.erase("Scuola");
```

## Puntatori intelligenti

La gestione della memoria allocata dinamicamente (con **new** e **delete**) può risultare difficile. A volte non è chiaro chi e quando debba rilasciare la memoria allocata. Consideriamo l'esempio seguente:

```cpp
    std::vector<int*> v;
    int *a{new int{56}};

    v.push_back(a);
    v.push_back(new int{9});

    delete a;
``` 
Chi rilascia la memoria allocata per l'intero *9* ? Purtroppo nessuno. Quando il contenitore **v** esce dallo scope l'oggetto (di tipo **vector**) viene distrutto e perdiamo qualsiasi riferimento alle allocazioni (legate ai puntatori inseriti nel contenitore) fatte sullo heap. Per quanto riguarda la variable *a* fortunatamente abbiamo la possibilità di deallocare la memoria, ma per l'altra allocazione è più complicato. Una soluzione potrebbe essere quella di deallocare esplicitamente il contenuto del contenitore, ma bisogna fare attenzione a non deallocare ulteriormente gli elementi:

```cpp
 std::vector<int*> v;
    int *a{new int{56}};

    v.push_back(a);
    v.push_back(new int{9});
    // Libera la memoria di tutti gli elementi
    for(auto& p : v) {
        delete p;
    }

    v.clear();
    // Questo delete va tolgo, altrimenti produco un errore
    // causato da una doppia deallocazione (double free)
    //delete a;
```
### unique_ptr
Il primo tipo di *smart pointer* che consideriamo è **unique_ptr**, definito nel namespace **std** e dichiarato nel file header **memory**. Uno smart pointer fa da *wrapper* intorno a un puntatore: quando lo smart pointer viene distrutto procede con il **delete** del puntatore.

```cpp
 std::unique_ptr<double> p{new double{3.14}};
 std::unique_ptr<int> p2{new int{33}};
 auto p3{std::make_unique<int>(5)};
```
Tutti questi smart pointer *rilasciano* la memoria dei puntatori che hanno *in gestione* quando vengono a loro volta distrutti. Gli smart pointer risiedono normalmente sullo stack o all'interno di altri oggetti, permettendo al programmatore di semplificare la gestione della memoria. Una limitazione di **unique_ptr** è l'impossibilità di creare copie (per questo si chiama *unique*): per ogni allocazione c'è perciò solo un oggetto *unique_ptr* responsabile (che detiene l'*ownership*). Il passaggio per valore o l'assegnamento di una copia non sono perciò permessi:

```cpp
void fun(std::unique_ptr<int> x) {
}
...
std::unique_ptr<int> p{new int{33}};
std::unique_ptr<int> p2{new int{33}};
fun(p); // ERRORE
p2 = p; // ERRORE
```

L'*ownership* può però essere *spostata*, attraveso la funzione **std::move**. Per esempio, per mettere uno smart pointer di tipo **unique_ptr** in un vector possiamo fare:

```cpp
    std::unique_ptr<int> p{new int{33}};
    std::vector<std::unique_ptr<int>> v;
    v.push_back(std::move(p)); // trasferisco l'ownership di p
```
Quando il contenitore **v** viene distrutto gli oggetti, di tipo **unique_ptr**, al suo interno verranno distrutti, e a loro volta le allocazioni di memoria sullo heap verranno rilasciate.

La classe **unique_ptr** mette a disposizione anche altri metodi, tra cui **get** (per otterere il puntatore all'interno dello smart pointer) e **release** (per togliere il puntatore dallo smart pointer).

### shared_ptr
La classe **shared_ptr** implementa uno smart pointer che può essere condiviso (copiato). Al suo interno un contatore tiene traccia delle copie che vengono fatte: la costruzione di una copia incrementa il contatore, mentre la distruzione di una copia decrementa il contatore. Quando il contatore torna a zero significa che la memoria associata con il puntatore gestito dallo smart pointer può essere rilasciata.

```cpp
 std::shared_ptr<double> p{new double{3.14}};
 std::shared_ptr<int> p2{new int{44}};
 auto p3{std::make_shared<int>(85)};
```
Le istanze di **shared_ptr** possono essere passate per valore. Ci sono anche dei metodi per *leggere* il valore del contatore:

```cpp
std::shared_ptr<double> p{new double{3.14}};
p.use_count();
```

## Eccezioni

Come in Java, anche in C++ è possibile *lanciare* eccezioni. Le principali differenze rispetto a Java sono: è possibile *lanciare* qualsiasi cosa (anche un semplice *int*) e **NON** esiste *finally*. 
Le eccezioni sono lanciate con **throw**, e possono essere catturate in un blocco **try** **catch**:

```cpp
 try {
        Foo s{"Computer"};
        //auto x{new Foo{"Casa"}};
        auto x{std::make_unique<Foo>("Casa")};
        throw "Houston abbiamo un problema";
        //delete x;
    } catch(const char* e) {
        std::cout << "Eccezione: " << e << '\n';
        throw; // Rilancio eccezione
    } catch(int e) {
        std::cout << "Eccezione: " << e << '\n';
    } catch(...) { // Tutti gli altri tipi
        std::cout << "Eccezione: " << '\n';
        throw; // Rilancio eccezione
    }
```

Per il **catch** è necessario indicare il tipo di eccezione che intendiamo catturare. Se mettiamo **...** possiamo catturare tutte le eccezioni. In un blocco **catch** possiamo rilanciare l'eccezione con **throw**: se un'eccezione non viene catturata *risale* nello stack delle chiamate e se neanche nel *main* viene catturata il programma termina. Il fatto che le eccezioni interrompino l'esecuzione del programma rende necessaria un'attenta gestione delle risorse allocate dinamicamente: nell'esempio precedente la memoria associata al puntatore **x** viene rilasciata correttamente (con **delete x**) solo se non viene lanciata l'eccezione (in questo caso è palese che un'eccezione di tipo **const char* ** viene rilasciata, quindi il delete non viene mai eseguito). 
Fortunatamente, quando lancio un'eccezione, le variabili sullo stack vengono comunque liberate: nell'esempio, l'uso di uno smart pointer risolve il problema.

Nella libreria standard ci sono delle eccezioni predefinite che derivano da **std::exception** (ad esempio **std::out_of_range**), ma come detto prima non è necessario utilizzarle perché qualsiasi tipo può essere utilizzato.

## noexcept

Attraverso il suffisso *noexcept* è possibile dichiarare che una funzione o un metodo non possono lanciare delle eccezioni. Il modificatore *noexcept* permette al compilatore di effettuare delle ottimizzazioni sapendo che non è possibile che un'eccezione *esca* dal quella parte di codice. Per esempio:

```cpp
void esempio() noexcept {
    throw "Houston abbiamo un problema";
}
```
Visto che dalla funzione **esempio** non possono essere lanciate delle eccezioni, e la funzione stessa non gestisce l'eccezione che viene lanciata, il programma verrà terminato.
