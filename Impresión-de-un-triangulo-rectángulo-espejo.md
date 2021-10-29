#include <stdio.h>

void imprimereturn (int n);

int  main (void){

    int n;

    printf("Ingrese el limete a llegar: ");
    scanf("%d", &n);

    imprimereturn (n);

    return 0;
}

void imprimereturn (int n){

    int i, j, h;

    for (i=1; i<=n; i++){
        for (j=n; j>i; j--){
            printf("\t");
        }
        for (h=i; h>0; h--){
            printf("%d\t", h);
        }
        printf("\n");
    }
}