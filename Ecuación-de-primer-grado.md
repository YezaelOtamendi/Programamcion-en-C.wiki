#include <stdio.h>

int main (void){

    int a, b, c;
    float x;

    printf("Introduse el valor de 'a': ");
    scanf("%d", &a);
    printf("Introduse el valor de 'b': ");
    scanf("%d", &b);
    printf("Introduse el valor de 'c': ");
    scanf("%d", &c);

    x = (c - b) / a;
    printf("El valor de 'x' en la ecuacion 'ax + b = c' es de:\n%.2f", x);

    return 0;
}