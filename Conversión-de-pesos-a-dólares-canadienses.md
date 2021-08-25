#include <stdio.h>

int main (void)
{
    int pes, dol;

    printf("CONVERSION DE PESOS MEXICANOS A DOLARES CANADIENSES \n");
    printf("Ingrese la cantidad de pesos mexicanos: \n");
    scanf("%d", &pes);

    dol = pes * 0.063;

    printf("El resultado de la conversion es: %d", dol);

    return 0;
}