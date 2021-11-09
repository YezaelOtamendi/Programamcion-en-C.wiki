#include <stdio.h>

int main (void){

    int a, p, x, y;

    printf("Cual es la altura del rectangulo? ");
    scanf("%d", &x);
    printf("Cual es el ancho del rectangulo? ");
    scanf("%d", &y);

    a=x*y;
    p=(2*x)+(2*y);

    printf("El area del rectangulo es: %d\n", a);
    printf("El perimetro del rectangulo es: %d", p);

    return 0;
}