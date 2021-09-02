#include <stdio.h>
#include <stdlib.h>

int main (void){

    int A,B;

    float C;

    div_t D1, D2;

    printf("Incerte el valor de A: ");
    scanf("%d", &A);
    printf("\n Incerte el valor de B: ");
    scanf("%d", &B);
    printf("\n Incerte el valor de C: ");
    scanf("%f", &C);

    D1= div (C, A);
    D2= div (C, B);

    if (D1.rem == 0)
        printf("\n El valor de C es divisible entre A");
    else
        printf("\n El valor de C no es divisible entre A");

    if (D2.rem == 0)
        printf("\n El valor de C es divisible entre B");
    else
        printf("\n El valor de C no es divisible entre B");

    return 0;
}