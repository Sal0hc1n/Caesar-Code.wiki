```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>

/* Valore massimo delle righe indicato nel testo. */
#define MAX_RIGA 80

/* Creazione tipo stringa utile per lo svolgimento della prova */
typedef char stringa[MAX_RIGA + 1];

/* Struttura che rappresenta un evento letto nel file. */
struct evento
{
	int orario; // In secondi dal 1/1/2015.
	stringa nome_evento; // Nome della bevanda oppure "RICARICA"
	int importo; // importo in centensimi di euro
	
};

/*
 * Legge i dati memorizzati nel file specificato e restituisce un array 
 * allocato dinamicamente contenente gli eventi presenti.
 * il numero degli elementi dell'array viene memorizzato nell'intero
 * puntato da 'numero_eventi'
 */
struct evento *leggi_file(const char *nome, int *numero_eventi) {
    /* tipo FILE */
    FILE *f;

    /* numero di elementi da allocare */
    int elementi_allocati = 16;

    /* numero riga letta */
    int numero_riga = 0;

    /* variabili d'appoggio per la struttura */
    int orario;
	stringa nome_evento;
	int importo;

    /* numero campi letti */
    int campi_letti;
	
    /* array che conterrà l' evento letto */
    struct evento *chiavetta;


    /* apertura del file */
	f = fopen( nome, "r");  
	if( f == NULL) {
		perror("leggi_file");
		exit(1);
	}
	
	/* alloca_memoria:
     * Iniziamo allocando lo spazio per 16 elementi.
     * Se ne dovessero servire di piu`, allocheremmo uno spazio maggiore
     * con realloc. 
     */
	chiavetta = malloc(sizeof(struct evento) * elementi_allocati);
	if(chiavetta == NULL) { 
		perror("alloca_memoria");
		fclose(f);
		exit(1);
	}
	
	/* leggi_riga */
	printf("\n######### memoria allocata %d #######\n\n",elementi_allocati);
	while( fgets(riga, MAX_RIGA + 1, f) != NULL) {
		campi_letti = sscanf( riga, "%d %s %d", &orario, nome_evento, &importo);
		if(campi_letti == 3) {
            chiavetta[numero_riga].orario = orario;
			strcpy(chiavetta[numero_riga].nome_evento, nome_evento);
			chiavetta[numero_riga].importo = importo;
			
			printf("%d %s %d\n" ,chiavetta[numero_riga].orario, chiavetta[numero_riga].nome_evento, chiavetta[numero_riga].importo);
			
		} else {
			printf("numero campi_letti= %d\n",campi_letti);
			printf("riga numero %d saltata a causa di un errore di formattazione\n", numero_riga + 1);
            free(chiavetta);
            fclose(f);
            exit(1);
        }
		numero_riga++;

        /* realloca_memoria:
         * se lo spazio di memoria è esaurito lo raddoppiamo
         */
		if(numero_riga == elementi_allocati) {
			elementi_allocati *= 2;
			chiavetta = realloc(chiavetta, sizeof(struct evento) * elementi_allocati );
			if (chiavetta == NULL) {
			  perror("realloca_memoria");
              fclose(f);
			  exit(1);
			} 
			
			printf("\n######### memoria allocata %d #######\n\n",elementi_allocati);
			
		}
	}
	
	printf("\nnumero righe lette: %d\n", numero_riga);

    /* Regitriamo il numero di eventi letti. */
	*numero_eventi = numero_riga;

    // chiudi file
	fclose(f);
	return chiavetta;
}

/* Calcola il credito residuo al termine del periodo monitorato. */
int credito_residuo( struct evento *chiavetta, int numero_eventi) {
	int residuo = 0;
	int i;
	
	for(i = 0; i < numero_eventi; i++) {
		if(strcmp(chiavetta[i].nome_evento, "RICARICA") == 0) {
			residuo += chiavetta[i].importo;
		}else{
			residuo += -chiavetta[i].importo;
		}
	} 
	
    return residuo;
}

/* Calcola il credito massimo raggiunto nel periodo. */
int massimo(struct evento *chiavetta, int numero_eventi)  {
  int i;
  int residuo = 0;
  int max = 0;

  /* Si procede come nel calcolo del residuo finale, ma tenendo
     traccia anche del massimo valore raggiunto. */

  for(i = 0; i < numero_eventi; i++) {
		if(strcmp(chiavetta[i].nome_evento, "RICARICA") == 0) {
			residuo += chiavetta[i].importo;
		} else {
			residuo += -chiavetta[i].importo;
		}

		if (residuo > max) {
			max = residuo;
		}
	} 

  return max;
}

/* Determina la piu` lunga sequenza di ricariche consecutive.
 * Ne restituisce l'indice a cui tale sequenza inizia e memorizza
 * nell'intero puntato da 'n_elementi' la sua lunghezza.
 */
int sequenza_ricariche(struct bevanda *b, int n, int *n_elementi)
{
  int i;
  int m = 0;  /* lunghezza massima */
  int c = 0;  /* lunghezza della sequenza corrente */
  int inizio = 0;  /* inizio della sequenza piu` lunga. */
  
  for (i = 0; i < n; i++) {
    if (strcmp(b[i].nome, "RICARICA") == 0) {
      /* Se trovo una ricarica incremenento il contatore. */
      c++;
      if (c > m) {
	m = c;  /* Trovato un nuovo massimo */
	inizio = i + 1 - c;
      }
    } else {
      /* Se non si tratta di una ricarica allora il contatore viene
	 azzerato. */
      c = 0;
    }
  }

  *n_elementi = m;

  return inizio;
}

int main(int argc, char *argv[])
{
	//if (argc != 2) { printf("UTILIZZO_CORRETTO: ");}
	int numero_eventi = 0;
	struct evento *chiavetta;
	
	chiavetta = leggi_file("chiavetta.txt", &numero_eventi);
	
	credito_residuo(chiavetta, numero_eventi);
	
	free(chiavetta);
	
}



```