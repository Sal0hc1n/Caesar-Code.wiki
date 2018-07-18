```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* Valore massimo delle righe indicato nel testo. */
#define MAX_RIGA 80

/* Creazione tipo stringa utile per lo svolgimento della prova */
typedef char stringa[MAX_RIGA + 1];

/* Struttura che rappresenta un evento letto nel file. */
struct evento
{
	int orario;			 // In secondi dal 1/1/2015.
	stringa nome_evento; // Nome della bevanda oppure "RICARICA"
	int importo;		 // importo in centensimi di euro
};

/*
 * Legge i dati memorizzati nel file specificato e restituisce un array 
 * allocato dinamicamente contenente gli eventi presenti.
 * il numero degli elementi dell'array viene memorizzato nell'intero
 * puntato da 'numero_eventi'
 */
struct evento *leggi_file(const char *nome, int *numero_eventi)
{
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

	/* array che conterra'  l' evento letto */
	struct evento *chiavetta;
	
	/*riga*/
	stringa riga;
	
	/* apertura del file */
	f = fopen(nome, "r");
	if (f == NULL)
	{
		perror("leggi_file");
		exit(1);
	}

	/* alloca_memoria:
     * Iniziamo allocando lo spazio per 16 elementi.
     * Se ne dovessero servire di piu`, allocheremmo uno spazio maggiore
     * con realloc. 
     */
	chiavetta = malloc(sizeof(struct evento) * elementi_allocati);
	if (chiavetta == NULL)
	{
		perror("alloca_memoria");
		fclose(f);
		exit(1);
	}

	/* leggi_riga */
	while (fgets(riga, MAX_RIGA + 1, f) != NULL)
	{
		campi_letti = sscanf(riga, "%d %s %d", &orario, nome_evento, &importo);
		if (campi_letti == 3)
		{
			chiavetta[numero_riga].orario = orario;
			strcpy(chiavetta[numero_riga].nome_evento, nome_evento);
			chiavetta[numero_riga].importo = importo;

		}
		else
		{
			printf("numero campi_letti= %d\n", campi_letti);
			printf("riga numero %d saltata a causa di un errore di formattazione\n", numero_riga + 1);
			free(chiavetta);
			fclose(f);
			exit(1);
		}
		numero_riga++;

		/* realloca_memoria:
         * se lo spazio di memoria e' esaurito lo raddoppiamo
         */
		if (numero_riga == elementi_allocati)
		{
			elementi_allocati *= 2;
			chiavetta = realloc(chiavetta, sizeof(struct evento) * elementi_allocati);
			if (chiavetta == NULL)
			{
				perror("realloca_memoria");
				fclose(f);
				exit(1);
			}

		}
	}

	/* Regitriamo il numero di eventi letti. */
	*numero_eventi = numero_riga;

	// chiudi file
	fclose(f);
	return chiavetta;
}

/* Calcola il credito residuo al termine del periodo monitorato. */
int credito_residuo(struct evento *chiavetta, int numero_eventi)
{
	int residuo = 0;
	int i;

	for (i = 0; i < numero_eventi; i++)
	{
		if (strcmp(chiavetta[i].nome_evento, "RICARICA") == 0)
		{
			residuo += chiavetta[i].importo;
		}
		else
		{
			residuo += -chiavetta[i].importo;
		}
	}

	return residuo;
}

/* Calcola il credito massimo raggiunto nel periodo. */
int massimo(struct evento *chiavetta, int numero_eventi)
{
	int i;
	int residuo = 0;
	int max = 0;

	/* Si procede come nel calcolo del residuo finale, ma tenendo
     traccia anche del massimo valore raggiunto. */

	for (i = 0; i < numero_eventi; i++)
	{
		if (strcmp(chiavetta[i].nome_evento, "RICARICA") == 0)
		{
			residuo += chiavetta[i].importo;
		}
		else
		{
			residuo += -chiavetta[i].importo;
		}

		if (residuo > max)
		{
			max = residuo;
		}
	}

	return max;
}

/* Determina la piu` lunga sequenza di ricariche consecutive.
 * Ne restituisce l'indice a cui tale sequenza inizia e memorizza
 * nell'intero puntato da 'n_elementi' la sua lunghezza.
 */
int sequenza_ricariche(struct evento *chiavetta, int numero_elementi, int *ricariche)
{
	int i;
	int lunghezza_massima = 0;			// lunghezza massima
	int lunghezza_massima_corrente = 0; // lunghezza della sequenza corrente
	int inizio = 0;						// inizio della sequenza piu` lunga.

	for (i = 0; i < numero_elementi; i++)
	{
		if (strcmp(chiavetta[i].nome_evento, "RICARICA") == 0)
		{
			/* Se trovo una ricarica incremenento il contatore. */
			lunghezza_massima_corrente++;
			if (lunghezza_massima_corrente > lunghezza_massima)
			{
				/* Trovato un nuovo massimo */
				lunghezza_massima = lunghezza_massima_corrente;
				inizio = i + 1 - lunghezza_massima_corrente;
			}
		}
		else
		{
			/* Se non si tratta di una ricarica allora il contatore viene azzerato. */
			lunghezza_massima_corrente = 0;
		}
	}

	*ricariche = lunghezza_massima;

	return inizio;
}

/* Numero massimo di caffe` in un periodo di un'ora. */
int caffe_orari(struct evento *chiavetta, int numero_eventi)
{
	int massimo = 0; // Numero massimo di caffe`
	int caffe = 0;   // Contatore dei caffe`
	int inizio = 0;  // indice a cui inizia il periodo
	int fine = 0;	// indice dove il periodo finisce

	/* finche' non arriviamo in fondo... */
	while (fine < numero_eventi)
	{
		if (strcmp(chiavetta[fine].nome_evento, "CAFFE") == 0)
		{
			/* Aggiunge un nuovo caffe` per il periodo corrente */
			caffe++;
			/* Aggiorna il periodo spostandone l'inizio finche' la durata
	  non scende sotto un'ora. */
			while (chiavetta[fine].orario - chiavetta[inizio].orario > 60 * 60)
			{
				if (strcmp(chiavetta[inizio].nome_evento, "CAFFE") == 0)
				{
					caffe--; /* Rimuove il caffe` che e` uscito dal periodo */
				}
				inizio++;
			}
			if (caffe > massimo)
			{
				massimo = caffe; /* Aggiorna il massimo. */
			}
		}
		fine++;
	}

	return massimo;
}

int main(int argc, char *argv[])
{
	int numero_eventi = 0;
	int ricariche;
	int sequenza;
	
	int i;

	struct evento *chiavetta;

	/* Controllo degli argomenti e lettura dei dati. */
	/*if (argc != 2) {
    printf("UTILIZZO: ./programma NOME_FILE\n");
    return 1;
  }*/

	chiavetta = leggi_file("chiavetta.txt", &numero_eventi);

	/* Prima domanda. */
	printf("[RESIDUO]\n");
	printf("%d\n\n", credito_residuo(chiavetta, numero_eventi));

	/* Seconda domanda. */
	printf("[MASSIMO]\n");
	printf("%d\n\n", massimo(chiavetta, numero_eventi));

	/* Terza domanda. */
	printf("[RICARICHE]\n");
	sequenza = sequenza_ricariche(chiavetta, numero_eventi, &ricariche);
	for (i = sequenza; i < sequenza + ricariche; i++)
	{
		printf("%d\n", chiavetta[i].importo);
	}
	printf("\n");

	/* Quarta domanda. */
	printf("[CAFFE]\n");
	printf("%d\n\n", caffe_orari(chiavetta, numero_eventi));

	/* Chiusura del programma. */
	free(chiavetta);
	return 0;
}

```