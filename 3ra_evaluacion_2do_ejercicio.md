#include <stdio.h>

int main (void){

    int PRO[5][12];
    int PRE[5];
    int x[5] = {0, 0, 0, 0, 0}, y[5] = {0, 0, 0, 0, 0};
    int i, j, a, b;

    printf("0.Laptops\n1.Celulares\n2.Computadoras\n3.Televisiones\n4.Auriculares\n");

    for(i=0; i<5; i++){
        for(j=0; j<12; j++){
            printf("Cuantos productos del articulo %d se vendieron en el mes de %d?\n", i, j);
            scanf("%d", &PRO[i][j]);
        }
        printf("Cual es su precio?\n");
        scanf("%d", &PRE[i]);
    }
    for(i=0; i<5; i++){
        for(j=0; j<12; j++){
            x[i]=x[i]+PRO[i][j];
        }
        y[i]=x[i]*PRE[i];
    }
    printf("El monto total anual de cada producto es de:\n");
    for(i=0; i<5; i++){
        printf("%d. $ %d\n", i, y[i]);
    }
    printf("Las ventas anuales de cada producto es de:\n");
    for(i=0; i<5; i++){
        printf("%d. %d pzas\n", i, x[i]);
    }
    for(i=0; i<5; i++){
        for(j=0; j<5; j++){
            if(x[i]>x[j]){
                a=x[i];
            }
            if(x[i]<x[j]){
                b=x[i];
            }
        }
    }
    printf("El producto con un total de ventas %d\n", a);
    printf("El producto con menos ventas es de %d", b);

    return 0;
}
