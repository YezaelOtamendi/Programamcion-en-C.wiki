#include <stdio.h>

void CAMBIO (int x, int y, int z);

int main (void){

    int a, b, c;

    printf("Introduse el valor de 'a': ");
    scanf("%d", &a);
    printf("Introduse el valor de 'b': ");
    scanf("%d", &b);
    printf("Introduse el valor de 'c': ");
    scanf("%d", &c);

    CAMBIO(a, b, c);

    return 0;
}

void CAMBIO(int x, int y, int z){

    int h;

    h=x;
    x=y;
    y=z;
    z=h;

    printf("El resultado es: %d\t%d\t%d", x, y, z);
}