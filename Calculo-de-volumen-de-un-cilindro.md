#include <stdio.h>

#include <math.h>

int main (void)

{

    int R, H;
    float V;

    printf("CALCULO DE VOLUMEN DE AREA DE UN CILINDRO \n");
    printf("Igrese el valor de radio de su base: \n");
    scanf("%d", &R);

    printf("Ingrese el valor de altura del cilindro: \n");
    scanf("%d", &H);

    V=(pow(R,2)*3.1416)*H;
    printf("El volumen del cilindro es: %1.2f", V);

    return 0;
}