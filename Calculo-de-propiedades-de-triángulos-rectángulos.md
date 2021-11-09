#include <stdio.h>

#include <math.h>

int main (void){

    float ca, co, h, a, p;

    printf("Cuanto mide el cateto adyacente? ");
    scanf("%f", &ca);
    printf("Cuanto mide el cateto opuesto? ");
    scanf("%f", &co);

    h=sqrt(ca*ca + co*co);
    a=(ca*co)/2.0;
    p=ca+co+h;

    printf("La hipotenusa es de: %.2f\n", h);
    printf("La area es de: %.2f\n", a);
    printf("El perimetro es de: %.2f\n", p);
}