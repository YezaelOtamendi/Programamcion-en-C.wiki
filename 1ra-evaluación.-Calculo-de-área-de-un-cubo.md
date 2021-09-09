#include <stdio.h>

int main (void){

    float X, resul;
    printf("Calculo de area de un cubo \n");

    printf("Iserte la medida de uno de sus lados: ");
    scanf("%f", &X);

    resul=X*X*X;
    printf("\nEl volumen del cubo es de: %1.4f", resul);
    return 0;
}