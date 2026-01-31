# Task09

## 1) Implementation of DAXPY code: daxpy_serial.c

```c
#include <stdio.h>      // printf, scanf
#include <stdlib.h>     // malloc, free
#include <sys/time.h>   // gettimeofday

// Funzione per misurare il tempo in secondi (wall clock)
double wall_time() {
    struct timeval t;
    gettimeofday(&t, NULL);
    return t.tv_sec + t.tv_usec * 1e-6;
}

int main() {

    long N;

    // Richiesta input all'utente
    printf("Inserisci N: ");
    if (scanf("%ld", &N) != 1 || N <= 0) {
        printf("Errore: N deve essere un intero positivo\n");
        return 1;
    }

    // Alloco memoria per i vettori x, y, d
    double *x = malloc(N * sizeof(double));
    double *y = malloc(N * sizeof(double));
    double *d = malloc(N * sizeof(double));

    if (x == NULL || y == NULL || d == NULL) {
        printf("Errore allocazione memoria\n");
        return 1;
    }

    // Inizializzo i vettori
    for (long i = 0; i < N; i++) {
        x[i] = 1.0;
        y[i] = 2.0;
    }

    // Misuro il tempo del ciclo DAXPY
    double t0 = wall_time();

    for (long i = 0; i < N; i++) {
        d[i] = x[i] + y[i];
    }

    double t1 = wall_time();

    // Controllo veloce correttezza
    printf("Esempio: d[0] = %f (atteso 3.0)\n", d[0]);

    // Stampo il tempo impiegato
    printf("Serial time: %.6f sec (N = %ld)\n", t1 - t0, N);

    // Libero la memoria
    free(x);
    free(y);
    free(d);

    return 0;
}
 ```
## Compile

```c
gcc daxpy_serial.c -o daxpy_serial
```

## Run, then choose N

```c
./daxpy_serial
```



