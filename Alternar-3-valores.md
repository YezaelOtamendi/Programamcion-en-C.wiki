#include <stdio.h>

int main (void){

    int a, b, c;

    printf("Introduce tres numeros: ");
    scanf("%d%d%d", &a, &b, &c);

    a=b;
    b=c;
    c=a;
    printf("El resultado es: %d %d %d\n", a, b, c);

    return 0;
}