## Index
- II [Strutture Avanzate](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#ii-strutture-avanzate)
  - 2.1 [Static](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#21-static)
  - 2.2 [Struct](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#22-struct)
  - 2.3 [Typedef](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#23-typedef)
  - 2.4 [Union](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#24-union)
  - 2.5 [Enum](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#25-enum)
  - E2 [Tesla](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#esercizio-2---prenotazione-tesla)
- III [Puntatori](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#iii-puntatori)
  - 3.1 [I Puntatori](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#31-i-puntatori)
  - 3.2 [Puntatori e Funzioni](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#32-puntatori-e-funzioni)
  - 3.3 [Puntatori ed Array](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#33-puntatori-ed-array)
  - 3.4 [Puntatori e Strutture](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#34-puntatori-e-strutture)
  - E3 [Biblioteca](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#esercizio-3---biblioteca)
- IV [Gestione della Memoria](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#iv-gestione-della-memoria)
  - 4.1 [Organizzazione della Memoria](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#41-organizzazione-della-memoria)
  - 4.2 [Malloc e le Funzioni per Allocare Dinamicamente](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#42-malloc-e-le-funzioni-per-allocare-memoria-dinamicamente)
  - 4.3 [Realloc Array di Dimensioni Variabili](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#43-realloc-array-di-dimensioni-variabili)
- V [Liste](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#v-liste)
  - 5.1 [Introduzione alle Liste](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#51-introduzione-alle-liste)
  - 5.2 [Gestione di una Lista Parte 1](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#52-gestione-di-una-lista-parte-1)
  - 5.3 [Gestione di una Lista Parte 2](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#53-gestione-di-una-lista-parte-2)
- VI [Input/Output sui file](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#vi--input--output-sui-file)
  - 6.1 [introduzione I/O](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#61-introduzione-io)
  - 6.2 [fopen](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#62-fopen)
  - 6.3 [fprinf e fscanf](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#63-fprintf-e-fscanf)
  - 6.4 [fflush e fclose](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#64-fflush-e-fclose)
  - 6.5 [I/O su stringhe](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#65-io-su-stringhe)
- [Aiuti e soluzioni esercizi](https://github.com/Sal0hc1n/Caesar-Code/wiki/Guida-Galattica-al-C#aiuti-e-soluzioni-esercizi)

##  II) Strutture Avanzate
### 2.1 Static
La variabili hanno la possibilità di essere visibili solo in una funzione (**variabili locali**) o in tutto il programma (**variabili globali**); le variabili locali possono avere un’altra caratteristica, possono essere **statiche**, ovvero, essere definite una volta, ed avere vita propria all’interno di una funzione, con il vantaggio di mantenere il loro valore per tutta la durata dell'esecuzione del programma.

La parola chiave che identifica le variabili statiche è **static** e deve essere messa prima del tipo della variabile. Come mostrato nell’esempio, vengono definite due variabili in una funzione, una statica ed una non:
```c
#include <stdio.h>
// prototipo della funzione
void stampa();

int main()
{
   int i;
   for(i=0; i<5; i++) stampa();
}

void stampa()
{
   int alfa = 0;
   static int beta = 0;
   printf("(int) alfa = %d, (static int) beta = %d n", alfa, beta);
   alfa++;
   beta++;
}
```
l'output sarà:
```c
(int) alfa = 0, (static int) beta = 0
(int) alfa = 0, (static int) beta = 1
(int) alfa = 0, (static int) beta = 2
(int) alfa = 0, (static int) beta = 3
(int) alfa = 0, (static int) beta = 4
```

### 2.2 Struct

Le strutture del C permettono l’aggregazione di più variabili, in modo simile a quella degli array, ma a differenza di questi **non** ordinata e **non** omogenea (una struttura può contenere variabili di tipo diverso). Per denotare una struttura si usa la parola chiave **struct** seguita dal nome identificativo della struttura, che è opzionale.
Nell’esempio sottostante si definisce una struttura `libro` e si crea un’istanza di essa chiamata `guida`:
```c
// dichiarazione della struct
struct libro
{
  char titolo[100];
  char autore[50];
  int anno_pubblicazione;
  float prezzo;
};

//dichiarazione dell'istanza guida
struct libro guida;
```
La variabile `guida` può essere dichiarata anche mettendo il nome stesso dopo la parentesi graffa:
```c
// dichiarazione della struct e della variabile biblio
struct libro
{
  char titolo[100];
  char autore[50];
  int anno_pubblicazione;
  float prezzo;
} guida; 
```

Per **inizializzare i valori alla dichiarazione**, basterà mettere i valori (giusti nel tipo) compresi tra parentesi graffe:
```c
struct libro guida = {"Guida Galattica al C", "Nicholas Sollazzo", 2018, 25.0};
```
Per **accedere alle variabili** interne della struttura si usa l’operatore punto ‘`.`‘. Una variabile interna può essere poi manipolata come qualsiasi altra variabile:

```c
// assegna un valore al prezzo del libro
guida.prezzo = 67.32;

// assegna ad una variabile int l'anno di pubblicazione del libro
int anno = guida.anno_pubblicazione;

// stampa il titolo del libro
printf ("%s \n", guida.titolo);
```
### 2.3 Typedef
la parola chiave **typedef** permette di creare nuovi tipi di dato.
L'uso combinato di `typedef` e `struct` permette di creare tipi di dati molto complessi, come mostrato nell’esempio seguente:
```c
typedef struct libro
{
  char titolo[100];
  char autore[50];
  int anno_pubblicazione;
  float prezzo;
} t_libro;

// creazione di una variabile di tipo t_libro
t_libro guida = {"Guida Galattica al C", "Nicholas Sollazzo", 2018, 25.0};
```
In questo modo abbiamo definito un nuovo tipo di nome `t_libro`, che non è altro che una struttura. Ora possiamo utilizzare il nuovo tipo come ogni altro, ad esempio possiamo creare un array di elementi di tipo `t_libro`.
```c
t_libro raccolta[5000];
```
Per accedere agli elementi dell’array, o per inizializzare i valori, è sufficiente utilizzare l’indice per identificare l’elemento dell’array ed il punto (`.`) per accedere alle variabili interne del tipo `t_libro`.
```c
// assegna un valore al prezzo del 341mo libro
raccolta[340].prezzo = 67.32;

// assegna ad una variabile int per l'anno di pubblicazione del 659mo libro
int anno = raccolta[658].anno_pubblicazione;

// stampa il titolo del 23mo libro
printf ("%s \n", raccolta[22].titolo);
```
### 2.4 Union

Il tipo di dato **union** serve per memorizzare tipi di dati diversi nella stessa locazione di memoria.
Un tipo di dato *union* viene dichiarato con molti campi differenti ma essi sono in mutua esclusione e cioè la scelta di uno esclude automaticamente le altre.
In C una unione viene definita tramite la parola chiave **union**, come mostrato di seguito:
```c
union xtype {
	char   ctype; // 1 byte
	int    itype; // 4 byte
	float  ftype; // 4 byte
	double dtype; // 8 byte
};
```
l'utilità delle union è quella di permettere di risparmiare memoria; anche se la dimensione di una union è uguale alla dimensione del suo dato più grande, questo sarà sempre inferiore alla somma della memoria utilizzata dai singoli dati.
Nel nostro esempio l'union `xtype` ha size di 8 byte, mentre la somma dei singoli type da 17 byte avendo quindi un risparmio di 9 byte.

Le union vengono usato come le struct, però è possibile inizializzare una sola delle varibili presenti.
```c
union foo {
  int a;   // non posso usare a e b insime
  char b;
} foo;

struct bar {
  int a;   // posso usare a e b insieme
  char b;
} bar;

union foo x;
x.a = 3; // OK
x.b = 'c'; // NO! questo modifica il valore di x.a!

struct bar y;
y.a = 3; // OK
y.b = 'c'; // OK
```
### 2.5 Enum
Un'enumerazione è un set di costanti di tipo Integer caratterizzate da un tag.
Le variabili di tipo `enum` possono essere utilizzate nelle espressioni di indicizzazione e come operandi di tutti gli operatori aritmetici e relazionali. Le enumerazioni forniscono un'alternativa alla direttiva per il preprocessore `#define` con il vantaggio che i valori possono essere generati automaticamente e sono conformi alle normali regole di ambito.
```c
#include <stdio.h>

enum settimana { lunedi=1, martedi, mercoledi, giovedi, venerdi, sabato, domenica };

int main()
{
    enum settimana oggi;
    oggi = sabato;
    printf("Oggi e' il giorno numero %d della settimana!",oggi);
    return 0;
}
```
il risultato sarà:
```
Oggi e' il giorno numero 6 della settimana!
```
Gli enum vengono usati poiché analogamente a quello che succede con le union, essi possono prendere un solo valore e quindi vi è un risparmio di memoria nell'utilizzarli.

## ESERCIZIO 2 - Prenotazione Tesla

Per la sua Tesla l'utente potrà scegliere:
- Modello (S, 3, X, Y)
- Colore (Bianco, Nero, Rosso, Giallo, Blu)
- Full Optional (Si o No)

Il costo sarà assegnato in base alla scelta del modello e del Full Optional.
Il numero di matricola verrà assegnato alla prenotazione del modello e sarà formato da S, 3, X o Y  e da un numero progressivo di 7 cifre.
L'utente sceglierà il giorno in cui ritirarla in base ad alcune date fornite dal programma che terranno conto del tempo di costruzione del veicolo.

**NB**: *Aiuti e soluzioni a fine libro*

## III) Puntatori
### 3.1 I Puntatori
> **Un puntatore è una variabile che contiene l’indirizzo di memoria di un’altra variabile**.

L’importanza dei puntatori risiede nel fatto che si possono manipolare sia il puntatore che la variabile puntata (cioè la variabile memorizzata a quell’indirizzo di memoria).

Per definire un puntatore è necessario anteporre al nome della variabile un asterisco (`*`), esaminiamo la differenza tra la dichiarazione di una variabile e quella di un puntatore:
```c
// variabile intera
int variabile;

// puntatore ad un intero
int *puntatore;
```
L’asterisco **(*)** viene chiamato **operatore di indirezione o deferenziazione** e restituisce il contenuto dell’oggetto puntato dal puntatore; mentre l’operatore “e commerciale” (**&**) restituisce l’indirizzo della variabile e va usato nella seguente forma:
```c
// assegno al puntatore l'indirizzo di variabile
puntatore = &variabile;
```
Per fare un esempio pratico, assumiamo di avere due variabili, `alfa` e `beta` ed un puntatore di nome `pointer`; assumiamo anche che `alfa` risieda alla locazione di memoria `100`, `beta` alla locazione `200` e `pointer` alla locazione `1000` e proviamo ad eseguire il codice sotto proposto:
```c
#include <stdio.h>

int main()
{
    int alfa = 4;
    int beta = 7;
    int *pointer;

    pointer = &alfa;
    printf("alfa -> %d, beta -> %d, pointer -> %dn", alfa, beta, pointer);

    beta = *pointer;
    printf("alfa -> %d, beta -> %d, pointer -> %dn", alfa, beta, pointer);
    
    alfa = pointer;
    printf("alfa -> %d, beta -> %d, pointer -> %dn", alfa, beta, pointer);

	*pointer = 5;
	printf("alfa -> %d, beta -> %d, pointer -> %dn", alfa, beta, pointer);

}
```
Il risultato sarà la stampa a video dei valori corretti di `alfa` e `beta` (`4` e `7`) e l’indirizzo di `alfa` memorizzato nel puntatore (`100`):

`alfa -> 4, beta -> 7, pointer -> 100`

poi assegniamo a `beta` il valore dell’oggetto puntato da `pointer` (`alfa`), e quindi il valore `4`:

`alfa -> 4, beta -> 4, pointer -> 100`

successivamente assegniamo ad `alfa` il valore memorizzato in `pointer` e quindi l’indirizzo di memoria di `alfa` stesso:

`alfa -> 100, beta -> 4, pointer -> 100`

continuiamo memorizzando in `alfa` (l’oggetto puntato da `pointer`) il valore `5`:

`alfa -> 5, beta -> 4, pointer -> 100`

#### Operazioni sui puntatori

Anche sui puntatori è possibile effettuare operazioni aritmetiche di base, ad esempio si puo sommare o sottrarre valori interi e ottenere puntatori che puntano rispettivamente a locazioni successive o precedenti in memoria. Inoltre è possibile effettuare operazioni tra puntatori.

Nelle operazioni con i puntatori dobbiamo tenere a mente che un puntatore esiste sempre in funzione del tipo di oggetto puntato, se creiamo un puntatore ad `int`, il blocco di memoria vale 4 byte, un puntatore a `char`, invece, usa blocchi di 1 byte.

Per questo motivo quando utilizziamo sommiamo al puntatore un intero o utilizziamo l’operatore **++**, il puntatore si sposta in avanti di tanti byte quanti ne prevede il tipo di variabile puntata. La stessa cosa vale per la sottrazione o il decremento (`--`).

Prediamo ad esempio tre variabili: due puntatori che chiamiamo `p` e `q` e un intero che chiamiamo `i`. Possiamo rappresentare i risultati in questo modo:

| Operazione  | Descrizione                                    |
|-------------|------------------------------------------------|
| p + i       | Sposta il puntatore di `i` posizioni in avanti |
| Equivale a: | `posizione + (i * dimensione del tipo puntato)` |
| p – i       | Sposta il puntatore di `i` posizioni indietro |
| Equivale a: | `posizione - (i * dimensione del tipo puntato)` |
| p – q       | È un intero che rappresenta il numero di elementi del tipo puntato che si possono inserire tra la posizione `p` e `q` |
| Equivale a: | `(posizione1 - posizione2) / dimensione del tipo puntato` |

Ad esempio se il nostro puntatore `p`, punta alla prima posizione di un array di interi, `p++` punterà alla seconda posizione, avendo compiuto un balzo in avanti di 4byte, la dimensione dell’intero appunto.

Come mostreremo di seguito i puntatori possono essere usati con successo in combinazione con **funzioni**, **array** e **strutture**.

### 3.2 Puntatori e funzioni
I puntatori risultano molto utili anche usati con le funzioni. Generalmente vengono passati alle funzioni gli argomenti (le variabili) per **valore** (utilizzando return). Ma questo modo di passare gli argomenti, non modifica gli argomenti stessi e quindi potrebbe risultare limitativo quando, invece, vogliamo che vengano modificate le variabili che passiamo alle funzioni.

Pensiamo ad un caso esemplare, uno su tutti, l’uso della funzione **swap (alfa, beta)** che scambia il valore di alfa con beta e viceversa; in questo caso il valore restituito dalla funzione (con return) non va minimamente ad intaccare i valori delle variabili alfa e beta, cosa che vogliamo, invece, accada per poter effettivamente fare lo scambio. In questo caso si passano alla funzione, non i valori delle variabili, ma il loro indirizzo, trovandoci, quindi, ad operare con i puntatori a tali valori. Facciamo un esempio pratico per chiarire:
```c
#include <stdio.h>  
  
void swap(int *apt, int *bpt);  
  
int main()  
{  
	int alfa = 5;  
	int beta = 13;  
  
	printf(“alfa -> %d, beta -> %dn”, alfa, beta);  
  
	swap(&alfa, &beta);  
  
	printf(“alfa -> %d, beta -> %dn”, alfa, beta);  
}  
  
void swap(int *apt, int *bpt)  
{  
	int temp;  
	temp = *apt;  
	*apt = *bpt;  
	*bpt = temp;  
}
```
### 3.3 Puntatori ed Array
Una digressione su array e puntatori potrebbe portare via moltissimo tempo; in questo ambito ci limitiamo ad accennare alla correlazione tra i due strumenti a disposizione nel linguaggio C.

L’aspetto che accomuna i puntatori e gli array è sostanzialmente il fatto che **entrambi sono memorizzati in locazioni di memoria sequenziali**, ed è quindi possibile agire su un array (se lo si vede come una serie di blocchi ad indirizzi di memoria sequenziali) come se si stesse agendo su un puntatore (e viceversa); ad esempio se dichiariamo un array “alfa” ed un puntatore “pointer”:
```c
// definisco un array ed una variabile intera
int alfa[20], x;

// creo il puntatore
int *pointer;

// puntatore all'indirizzo di alfa[0]
pointer = &alfa[0];

// x prende il valore di pointer, cioè di alfa[0]
x = *pointer;
```
Se volessi scorrere, ad esempio, alla posizione `i-ma` dell’array, basterebbe incrementare il puntatore di `i`; cioè

pointer + i "è equivalente a " alfa[i]

Graficamente questo viene rappresentato come:
```c

         0  1  2  3  4 ... n
         __ __ __ __ __ __ __
alfa    |__|__|__|__|__|__|__|

pointer     +1 +2 .. +i 
```
Comunque tra array e puntatori ci sono sostanziali differenze:

-   Un puntatore è una variabile, sulla quale possiamo eseguire le più svariate operazioni (come l’assegnamento).
-   Un array non è una variabile convenzionale (è un contenitore di variabili) ed alcune operazioni da array a puntatore potrebbero non essere permesse.

### 3.4 puntatori e strutture
Nell’uso congiunto di strutture e puntatori, come mostrato nell’esempio seguente:
```c
struct PIPPO { int x, y, z; } elemento;  
struct PIPPO *puntatore;  
  
puntatore = &elemento;  
  
puntatore->x = 6;  
puntatore->y = 8;  
puntatore->z = 5;
```
  

si può notare che abbiamo creato una struttura di tipo PIPPO e di nome “elemento”, ed un puntatore ad una struttura di tipo PIPPO. Per accedere ai membri interni della struttura “elemento” abbiamo usato l’operatore **->** sul puntatore alla struttura. Inoltre è possibile utilizzare i puntatori anche per, ad esempio, le liste semplici, in cui per collegare due elementi, basta scrivere:
```c
typedef struct { int inf; ELEMENTO *p; } ELEMENTO;  
  
ELEMENTO el1, el2;  
  
// in questo modo faccio puntare il primo elemento al secondo  
el1.p = &el2;
```
Il C è per natura un linguaggio molto flessibile e un esempio di questa flessibilità è dato dalla gestione della memoria. A differenza di altri linguaggi (come C++ o Java), il C permette di assegnare la giusta quantità di memoria (solo e solamente quella necessaria) alle variabili del programma. In particolare l’uso della memoria allocata dinamicamente risulta utile con gli array. Utilizzare queste caratteristiche del C permette di creare programmi altamente portabili, in quanto utilizzano di volta in volta i valori giusti per la piattaforma.

## ESERCIZIO 3 - Biblioteca
Scrivere un programma che permette di ordinare i libri di una biblioteca per:
- anno di pubblicazione
- autore
- titolo
- genere

**NB**: *Aiuti e soluzioni a fine libro*

## IV) Gestione della memoria
### 4.1 Organizzazione della memoria

La memoria è divisa sostanzialmente in due parti:

|Tipo di memoria    | Descrizione |
|-------------------|-------------|
| **Stack**         |È una parte *statica*, che contiene tutto ciò che sappiamo sarà allocato di certo |
| **Heap**          | È una parte *dinamica*, in cui la dimensione degli elementi può cambiare a *runtime* ovvero durante l’esecuzione del programma |

### 4.2 Malloc e le funzioni per allocare memoria dinamicamente

Le funzioni utilizzate per gestire la memoria dinamica sono:
-  **`malloc()`**  = allocazione della memoria;
-  **`free()`** = liberarazione della memoria allocata;
- **`realloc()`** =  modifica di uno spazio di memoria precedentemente allocato.

Un comando particolarmente utile risulta essere **`sizeof`**, che restituisce la dimensione del tipo di dato da allocare.

Per far funzionare il programma dobbiamo includere la libreria **`malloc.h`**, senza la quale queste funzioni non potrebbero fare il loro dovere. Presentiamo un esempio per chiarire meglio l’uso di queste funzioni, in particolare allocheremo la memoria per un array con `malloc()`, lavoreremo sull’array stesso ed, infine, libereremo la memoria con `free()`.
```c
#include <stdio.h>
#include <stdlib.h>
#include <malloc.h>

int main()
{
	int numero, *array, i;
	int allocati;
	
	numero = 100;
	printf("Numero di elementi dell'array: %d\n", numero);
	
	/*alloca il numero di elementi interi che ci servono (4x100)
	e opera un cast che permette alla memoria di essere
	trattata come array di int`*/
	array = (int *) malloc(sizeof(int) * numero);

	if(array == NULL)
	{
	printf("Memoria esaurita\n");
	exit(1);
	}

	allocati = sizeof(int) * numero;

	for(i=0; i<numero; i++)
	{
		array[i] = i;
	}

	printf("Valori degli elementi\n");

	for(i=0; i<numero; i++)
	{
	    printf("%6d",array[i]);
	    
	    if (i%10 == 9){
	        printf("\n");
	    }else{
	        printf(" ");
	    }
	    
	}

	printf("\n\nNumero elementi %d\n", numero);
	printf("Dimensione elemento %d\n",(int) sizeof(int));
	printf("Bytes allocati %d\n", allocati);

	free(array);

	printf("\nMemoria Liberata\n");

	return 0;
}
```
In questo programma possiamo notare l’uso della funzione **malloc()** che ritorna un puntatore a carattere, corrispondente al punto di inizio, in memoria, della porzione riservata della dimensione “intera” passata come argomento; se la memoria richiesta non può essere allocata, ritorna un puntatore *nullo*.

Nel caso citato si può notare che è stato usata la funzione **sizeof** per specificare il numero esatto di byte, mentre è stato usato il **casting** per convertire il tipo di dato “puntatore a carattere” a “puntatore ad int”, questo per garantire che i puntatori aritmetici vengano rappresentati correttamente. Esiste, inoltre, un legame molto forte tra puntatori ed array per trattare la memoria riservata come un array, ed è per questo che in realtà la variabile “array” non è stata definita inizialmente come array, ma come puntatore ad int.

### 4.3 Realloc, array di dimensioni variabili
In questa lezione proporremo l’uso della funzione **realloc()** per definire un _array flessibile_ la cui dimensione viene quindi ridefinita a seconda delle necessità.

La sintassi della funzione `realloc()` ha due argomenti, il primo riguarda l’**indirizzo di memoria**, il secondo specifica la **nuova dimensione del blocco**; il tipo restituito è un tipo puntatore a `void`, del quale provvederemo ad effettuare il casting all’interno del programma per trasformarlo in un puntatore ad intero, in questo caso, o nel tipo relativo al nostro array.

Assegneremo al nostro array un primo blocco di memoria e, una volta “saturato” quello, utilizzeremo `realloc()` per allocare il blocco successivo. La suddivisione in blocchi avviene durante la fase di lettura dei dati da tastiera, ignorando a priori il numero di informazioni che dovremo memorizzare.

```c
#include <stdio.h>
#include <stdlib.h>
#include <malloc.h>

int main()
{
	int i=0, n=0, x, *array, nb;

	int allocati; /* byte allocati */
	int dimbloc;  /* byte in un blocco */
	int dimint;   /* byte in un intero */
	int usati;    /* byte contenenti interi */

	nb = 1;
	printf("Elementi in un blocco: %d\n", nb);

	dimint = sizeof(int);
	dimbloc = nb * dimint;
	usati = 0;

	array = (int *) malloc(dimbloc);

	if(array == NULL)
	{
		printf("Memoria insufficiente\n");
		exit(1);
	}

	allocati = dimbloc;
	printf("Allocati: %d bytes\n", allocati);
	printf("Input di numeri terminati da [invio]:\n");
	printf("(per terminare digitare un non numero)")

	while(scanf("%d", &x))
	{
		usati += dimint;

		if(usati>allocati)
		{
			allocati += dimbloc;
			array = (int *) realloc(array, allocati);

			if(array == NULL)
			{
				printf("Memoria insufficiente\n");
				exit(1);
			}

			i++;
		}

		/* in questo modo vengono letti n interi */
		array[n++] = x;
	}

	printf("\n");
	printf("Allocati: %d bytes\n", allocati);
	printf("Dim. blocchi: %d bytes\n", dimbloc);
	printf("Dim. intero: %d bytes\n", dimint);
	printf("Usati: %d bytes\n", usati);
	printf("Chiamate realloc: %d\n", i);
	printf("Numeri: %d\n", n);
	printf("\nEcco i numeri\n");

	for(i=0; i<n; i++)
	{

	printf("%5d%c", array[i], (i%10 == 9)?'\n':' ');

	}

	printf("\n");

	return 0;
}
```

## V) Liste
### 5.1 Introduzione alle Liste
Le liste sono uno strumento potente e versatile, ma anche molto fragile. Basti pensare che l’uso delle liste permette di impostare programmi di ordinamento in modo molto efficiente (un esempio su tutti l’algoritmo **MergeSort**), ed offre quella dinamicità, tra l’altro tipica del C, di cui si può avere bisogno durante lo sviluppo di un programma.

Una lista non è altro che una collezione di elementi omogenei, ma, **a differenza dell’array**, occupa in memoria una posizione qualsiasi, che tra l’altro può cambiare dinamicamente durante l’utilizzo della lista stessa; inoltre la sua dimensione non è nota a priori e può variare nel tempo (l’opposto dell’array, in cui la dimensione è ben nota e non è modificabile). Una lista può contenere uno o più campi contenenti informazioni, e, necessariamente, deve contenere un puntatore per mezzo del quale è legato all’elemento successivo.

La lista base ha un solo campo informazione ed un puntatore, come mostrato di seguito:

```c
Elemento = informazione + puntatore
```

che, tradotto in codice, risulta essere:
```c
struct elemento {  
int informazione;  
struct elemento *puntatore;  
}
```
Come si è detto prima, una lista può contenere uno o più campi di informazione, che possono essere di tipo int (come nell’esempio), char, float, ecc.; mentre deve esserci sempre un campo che punta ad un altro elemento della lista, che è `NULL` se non ci sono altri elementi, mentre risulta essere una `struct elemento` nel caso vi sia un successore. Per dichiarare una lista, basta scrivere (riferendosi alla struttura dichiarata precedentemente):

```c
struct elemento *lista;
```
  
che altro non è che un puntatore ad una struttura elemento, e come tale potrebbe essere inizializzata anche ad un valore `NULL`, che identificherebbe una lista vuota. In questo modo definiamo, quindi, una **lista lineare**, ovvero una lista che deve essere visitata (o scandita) in ordine, cioè dal primo elemento fino all’ultimo, che viene identificato perché punta a `NULL`. Da ricordare che, anche se nella sua rappresentazione, una lista risulta essere sequenziale, in realtà l’allocazione di memoria relativamente agli elementi è **libera**, cioè ogni volta che devo aggiungere un elemento alla lista, devo allocare la memoria relativa, connetterlo all’ultimo elemento ed inserirvi l’informazione.
La rappresentazione grafica di un elemento della lista è la seguente:

![figura](http://html.it/guide/img/c/elemento.png)

mentre quella di una lista risulta essere come segue:

![figura](http://html.it/guide/img/c/lista.png)

### 5.2 Gestione di una lista (parte 1)
Adesso abbiamo intenzione di presentare un programma che permetta di memorizzare e stampare una lista composta da un determinato numero di interi. 

Creiamo il tipo elemento, alla base della lista, che contiene un campo intero di nome `informazione` ed un campo puntatore al tipo elemento di nome `puntatore`:
```c
/* struttura elementi della lista */  
struct elemento {  
int informazione;  
struct elemento *puntatore;  
}  
```

Si dovranno quindi creare i prototipi delle due funzioni adibite alla soluzione del nostro problema; la prima funzione ha il compito di creare la lista, chiedendo i dati di input all’utente tramite tastiera, che poi verrà restituita dalla funzione stessa; la seconda, invece, restituisce un `void` e prende in input la lista da stampare.

```c
/* prototipi delle funzioni */  
struct elemento *crea_lista();  
void visualizza_lista(struct elemento *);  
```

Il codice prosegue con l’ovvia creazione del `main`, la dichiarazione della una variabile lista di tipo puntatore ad elemento, l’esecuzione della funzione **crea_lista()**, che ha il compito di “riempire” di valori la lista, e l’esecuzione della funzione **visualizza_lista()** che stamperà a video tutti gli elementi della lista;
```c
int main()  
{  
struct elemento *lista; // puntatore della lista  
lista = crea_lista(); // crea la lista  
visualizza_lista(lista); // stampa la lista  
}  
```

Procediamo con la definizione del corpo della funzione **crea_lista()**, la quale crea due puntatori ad elemento, uno di nome **p** e l’altro di nome **puntatore**; queste due variabili serviranno per scorrere la lista, infatti `p` è il puntatore al primo elemento della lista, mentre `puntatore` è un puntatore ausiliario che permette di scorrere la lista; la variabile **i** è l’indice del ciclo, mentre **n** serve a memorizzare il numero degli elementi che si intende inserire.
```c
struct elemento *crea_lista()  
{  
struct elemento *p, *puntatore;  
int i, n;  
```

La variabile n viene inserita tramite tastiera dall’utente,
```c
printf("n Specificare il numero di elementi…");  
scanf("%d", & n);  
```

Se n vale 0, viene richiesto di creare una lista vuota, quindi si assegna a **p** il valore `NULL`,
```c
if(n==0)  
{  
p = NULL; // lista vuota
```
  

altrimenti si costruisce il primo elemento della lista, chiedendo il suo valore da tastiera:
```c
} else {  
/* creazione primo elemento */  
p = (struct elemento *)malloc(sizeof(struct elemento));  
printf("\nInserisci il primo valore:");  
scanf("%d", & p->inf);  
puntatore = p;
```

### 5.3 Gestione di una lista (Parte 2)
Vediamo che è stata usata la funzione **malloc()** insieme a **sizeof** per allocare dinamicamente la memoria necessaria ad un elemento della lista (vedere sezione **4.2**); il valore ritornato viene castato ad un puntatore allo spazio allocato, che viene assegnato a p.

![figura](http://html.it/guide/img/c/lista_ele0.png)

Assumendo che sia stato inserito un valore di `n` (il numero di elementi della lista) uguale a 3; nella prima iterazione, viene creato il primo elemento della lista con il codice sopra esposto e viene assegnato (tramite tastiera), ad esempio, il valore 5;

![figura](http://html.it/guide/img/c/lista_ele1.png)

Successivamente viene creato un altro puntatore alla prima posizione, di nome `puntatore`, tale puntatore ausiliario, servirà per scorrere gli elementi della lista e mantenere il collegamento all’ultimo elemento inserito.

![figura](http://html.it/guide/img/c/lista_ele2.png)

Proseguendo con l’esecuzione del codice, arriviamo ad inserire il secondo ed il terzo elemento (grazie al ciclo `for`):
```c
/* creazione elementi successivi */  
for(i=2; i<=n; i++)  
{  
puntatore->pun = (struct elemento *)malloc(sizeof(struct elemento));  
puntatore = puntatore->pun;  
printf("\nInserisci il %d elemento: ", i);  
scanf("%d", & puntatore->inf);  
} // chiudo il for  
puntatore->pun = NULL; // marcatore fine lista  
} // chiudo l’if-else  
return(p);  
} // chiudo la funzione  
```

Per prima cosa viene creato un altro oggetto della lista, identificato con `puntatore->pun`,

![figura](http://html.it/guide/img/c/lista_ele3.png)

poi `puntatore`, il puntatore ausiliario, viene fatto puntare, non più al primo elemento, bensì al secondo, all’atto pratico `puntatore` diventa il puntatore dell’oggetto da lui puntato (`puntatore = puntatore->pun;`).

![figura](http://html.it/guide/img/c/lista_ele4.png)

Quindi viene inserito il campo informazione dell’elemento tramite l’input da tastiera dell’utente; in questo caso viene inserito il valore 20;

![figura](http://html.it/guide/img/c/lista_ele5.png)

La procedura, ovviamente, si ripete per il terzo elemento, e, se vi fossero stati altri elementi da aggiungere, si sarebbe ripetuta fino all’inserimento dell’ultimo elemento;

![figura](http://html.it/guide/img/c/lista_ele6.png)

All’ultimo elemento, alla fine del ciclo, viene fatto puntare il valore `NULL` che serve come marcatore di fine lista.

![figura](http://html.it/guide/img/c/lista_ele7.png)

La funzione **visualizza _lista()** risulta essere molto più semplice di quanto si pensi; essa prende in input la lista da scorrere, viene considerato il primo oggetto puntato da `p` (che è il primo elemento) e viene stampata la sua informazione; l’iterazione inizia e si assegna a `p` il suo oggetto puntato, ovvero il secondo elemento, di cui verrà stampata l’informazione relativa; il ciclo continua fino a quando il puntatore p non vale `NULL`, cioè non coincide con il marcatore di fine lista, momento in cui si esce dal ciclo e la funzione `visualizza_lista()` termina il suo compito.
```c
void visualizza_lista(struct elemento *p)  
{  
printf("\nlista —> ");  
  
/* ciclo di scansione */  
while(p != NULL)  
{  
printf("%d", p->inf); // visualizza l’informazione  
printf(" —> ");  
p = p->pun; // scorre di un elemento  
}  
  
printf("NULL\n\n");  
}
```

## VI)  Input / Output sui file
### 6.1 introduzione I/O
Abbiamo già accennato alle operazioni di input/output limitandoci a quelle che coinvolgevano la tastiera come dispositivo di input e lo schermo come dispositivo di output. Per poter operare correttamente è necessario includere l’header file **`<stdio.h>`** che contiene tutte funzioni per l’input/output, comprese quelle che operano sui file.

In C le operazioni di I/O vengono semplificate attraverso l’uso degli **stream**, altro non sono che delle astrazioni rappresentative di un file o di un dispositivo fisico, che vengono manipolate attraverso l’uso di puntatori. L’enorme vantaggio di usare gli stream è quello di potersi riferire ad un identificatore senza preoccuparsi di come questo venga implementato; generalmente le operazioni che si compiono su uno stream sono tre, lo si **apre**, vi si **accede** (nel senso di operazioni di lettura e scrittura) e lo si **chiude**. 
L’altra importante caratteristica è che lo stream è **bufferizzato**, ovvero viene riservato un buffer per evitare ritardi o interruzioni nella fase di lettura e scrittura, infatti il contenuto del buffer non viene mandato al dispositivo (che si tratti di un dispositivo fisico o di un file non ha importanza) fino a quando non viene svuotato o chiuso.

Gli **stream** predefiniti nel linguaggio C  (che vengono messi a disposizione includendo la `<stdio.h>`) sono:

| Puntatore | Stream          |
| ----------|-----------------|
| `stdin`   | Input standard  |
| `stdout`  | Output standard |
| `stderr`  | Errore standard |
 
Questi stream utilizzano principalmente il testo come metodo di comunicazione I/O, anche se i primi due possono essere usati con i file, con i programmi, con la tastiera, con la consolle e lo schermo, lo **stderr** può scrivere soltanto su console o sullo schermo. La console è il dispositivo di default per **stdout** e **stderr**, mentre per **stdin** il dispositivo di default è la tastiera.

### 6.2 fopen
I file sono la parte più importante degli stream perché, come già detto, sono un elemento essenziale per permettere al programmatore di fare applicazioni interattive. Come menzionato prima, la prima cosa da fare è _aprire un file_; per fare ciò si usa la funzione **`fopen`**, strutturata nel seguente modo:

```c
FILE *fopen(char *nome_file, char *modo);
```

che prende come parametri di input il nome del file al quale si intende accedere ed il modo in cui si vuole aprirlo, conforme al seguente schema:

| Parametro | Azione                | Descrizione                                          |
|-----------|-----------------------|------------------------------------------------------|
| **r**     | (_read_) lettura      | Legge il contenuto di un file esistente              |
| **w**     | (_write_) scrittura   | Scrive un nuovo file o sovrascrive un file esistente |
| **a**     | (_append_) aggiugnere | Aggiunge dati alla fine del file                     |

restituendo un puntatore all’oggetto **`FILE`** che servirà, dopo l’apertura, per poter accedere correttamente allo stream; se non si può accedere al file, viene restituito un puntatore a `NULL`. 

```c
#include<stdio.h>
#include<stdlib.h>

int main(){
	char a;
	
	FILE *f;//creo un tipo file
	
	f=fopen("ciao.txt","a");//apro il file e la modalità di apertura
	//ATTENZIONE non c'è bisogno di creare il file fuori se usi 'w' o 'a' perché si crea automaticamente
	
	fprintf(f,"ciao");//scive nel file il testo 
	
	fclose(f);//chiude il file, NON DIMENTICARLO MAI!
	
	f=fopen("ciao.txt","r");//riapro il file nella modalità lettura
	
	while(feof(f)==0){//feof indica la fine del file, quindi in questo while leggo carattere per carattere 
	//finchè non giungo all'ultimo carattere
		fscanf(f,"%c",&a);
		printf("%c",a);
		a=' ';//dico che a è vuoto perchè legge l'ultimo carattere 2 volte
	}
	
	fclose(f);
	return 0;
}

```
### 6.3 fprintf e fscanf
Una volta aperto un file con la funzione **`fopen`**, possiamo usare due funzioni per accedervi: la **`fprintf`** e la **`fscanf`** che, per quanto simili `printf` e `scanf`, operano sullo stream del file aperto da `fopen()`; la forma con la quale si presentano le due funzioni è la seguente:

```c
int fprintf(FILE *stream, char *formato, argomenti ...);

int fscanf(FILE *stream, char *formato, argomenti ...);
```

La **fprintf**, come si può intuire, *scrive sullo stream*, mentre la **fscanf** *legge dallo stream*; entrambe seguono per i parametri della `printf` e `scanf`. 

Naturalmente `fprintf` e `fscanf` possono lavorare con gli stream predefiniti, **stdout** – **stderr** e **stdin** rispettivamente, come mostrato dall’esempio seguente:

```c
/* stampa un messaggio di errore */
fprintf(stderr, "Impossibile continuare!n");

/* scrive a video un messaggio */
fprintf(stdout,"Operazione completata!n");

/* riceve da tastiera una stringa e la
/* salva nella variabile "miastringa" */
fscanf(stdin, "%s", miastringa);
```

Esistono, inoltre altre quattro funzioni che operano su file scrivendo un carattere per volta, esattamente come fanno la **getchar** e la **putchar** per gli stream predefiniti; queste quattro funzioni sono:
```c
int getc(FILE *stream);
int fgetc(FILE *stream);
int putc(char ch, FILE *stream);
int fputc(char ch, FILE *stream);
```
Una curiosità risiede nel fatto che **getc** è una macro del preprocessore, mentre **fgetc** è una funzione di libreria, ma fanno esattamente la stessa cosa.

###  6.4 fflush e fclose
Infine gli stream, qualunque uso ne sia stato fatto, devono essere prima “puliti” e poi chiusi, questo si può fare comodamente con le funzioni **fflush** e **fclose**, formalizzate come segue:

```c
fflush(FILE *stream);  
fclose(FILE *stream);
```

Il seguente programma chiarirà meglio l’uso delle funzioni spiegate per operare su file; infatti simuleremo un input da tastiera che verrà scritto su un file insieme ad un testo predefinito e che verrà appeso al testo già presente nel file:
```c
#include <stdio.h>  
  
int main()  
{  
char miastringa[40];  
FILE *stream = fopen(“miofile.txt”,”a”);  
printf(“Inserisci meno di 40 caratteri -> “);  
fscanf(stdin, “%s”, miastringa);  
fprintf(stream, “La mia stringa e’ : %sn”, miastringa);  
fflush(stream);  
fclose(stream);  
}
```
Le ultime funzioni che operano su file servono principalmente per eseguire operazioni di debug, le quali sarebbero difficili da implementare in maniera proprietaria:
```c
int feof(FILE *stream);  
int ferror(FILE *stream);  
void clearerr(FILE *stream);  
int fileno(FILE *stream);
```

il cui uso viene chiarito qui sotto:

-   **`feof()`** – Ritorna un valore vero (true) se lo stream raggiunge la fine del file;
-   **`ferror()`** – Riporta uno stato di errore dello stream e ritorna vero (true) se ne incontra uno;
-   **`clearerr()`** – Cancella le indicazioni di errore per un dato stream;
-   **`fileno()`** – Ritorna il descrittore di file intero associato con lo stream.

### 6.5 I/O su stringhe
Esistono due funzioni molto simili alla fprintf ed alla fscanf, che però prendono come input una stringa e non uno stream; queste funzioni risultano molto utili perché in C una stringa è un array di caratteri, e potrebbe essere difficile gestirla con gli strumenti presentati fino ad ora. I due prototipi di funzione sono:
```c
int sprintf(char *stringa, char *formato, argomenti …);  
int sscanf(char *stringa, char *formato, argomenti …);
```

Le modalità di utilizzo sono analoghe a quelle spiegate in questa lezione (o nella lezione 7), ma proponiamo comunque un semplice pezzo di codice per far capire meglio come operano queste due funzioni:
```c
#include <stdio.h>  
  
int main()  
{  
char miastringa[80];  
int distanza;  
int tempo;  
float velocita;  
printf(“*** Calcolo della velocita’ ***”);  
printf(“nInserisci la distanza -> “);  
scanf(“%d”, & distanza);  
printf(“Inserisci il tempo -> “);  
scanf(“%d”, & tempo);  
velocita = (float)distanza/(float)tempo;  
sprintf(miastringa,”Velocita’ -> %2.3fn”, velocita);  
printf(“%s”, miastringa);  
}
```

## Aiuti e soluzioni esercizi
### ESERCIZIO 3 - aiuti
>Scrivere un programma che permette di ordinare i libri di una biblioteca per:
>- anno di pubblicazione
> - autore
> - titolo
> - genere
 #### hint 1)
 creare una struct libro con:
- anno di pubblicazione
- autore
- titolo
- genere
 istanziare un array (o typedef) di tipo struct libro e attraverso un algoritmo di ordinamento a scelta, ordinare le in base alla scelta dell'utente
