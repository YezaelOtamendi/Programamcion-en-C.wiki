#include <stdio.h>

int main (void){

    int n, b = 0;
    char D;
    D='S';

    while (D == 'S'){
        printf(" Escriba el numero a factoriar: ");
        scanf("%d", &b);
        n=1;

        while (b>1){
            n=n*b;
            printf("%d\n", n);
            b--;
        }

        printf("\n El valor de n es igual a: %d", n);
        printf("\n Desea continuar usando la calculadora S/N: ");
        scanf("%s", &D);
    }

    printf("\n Gracias por usar la calculadora");
    return 0;
}
