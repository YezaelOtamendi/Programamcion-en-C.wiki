#include <stdio.h>

int main (void){

    int matriz[50][50];
    int cmat[50][50];
    int x, y, i, j;

    printf("Cuantas filas quiere: ");
    scanf("%d", &x);
    printf("Cuantas columnas quiere: ");
    scanf("%d", &y);

    for(i=0; i<x; i++){
        for(j=0; j<y; j++){
            printf("Inserte el valor para la posicion [%d][%d] = ", i, j);
            scanf("%d", &matriz[i][j]);
        }
    }

    printf("La matriz escrita fue:\n");
    for(i=0; i<x; i++){
        for(j=0; j<y; j++){
            printf("%d\t", matriz[i][j]);
        }
        printf("\n");
    }

    for(i=0; i<x; i++){
        for(j=0; j<y; j++){
            cmat[j][i]=matriz[i][j];
        }
    }
    printf("La traspuesta de la matriz es:\n");
    for(i=0; i<y; i++){
        for(j=0; j<x; j++){
            printf("%d\t", cmat[i][j]);
        }
        printf("\n");
    }
    return 0;
}
