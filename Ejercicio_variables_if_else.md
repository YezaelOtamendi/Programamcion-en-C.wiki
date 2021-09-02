#include <stdio.h>

int main (void)

{

    int A = 0;

    int B = 0;

    int C = 0;

    printf("Incerte el valor de A:  \n");
    scanf("%d", &A);
    printf("Incerte el valor de B:  \n");
    scanf("%d", &B);
    printf("Incerte el valor de C:  \n");
    scanf("%d", &C);

    if (A>3)
        printf("El valor de A es mayor a 3 \n");
    else
        printf("El valor de A es menor a 3 \n");
    if (A>C)
        printf("El valor de A es mayor que el de C \n");
    else
        printf("El valor de A es menor al de C \n");
    if (B!=C)
        printf("El valor de B es diferente a C \n");
    else
        printf("El valor de B es igual a C \n");
    if (A==3)
        printf("El valor de A es igual a 3 \n");
    else
        printf("El valor de A es diferente a 3 \n");
    if (A*B==15)
        printf("El valor de A multiplicado por B es igual a 15 \n");
    else
        printf("El valor de A multiplicado por B es diferente a 15 \n");
    if (C/B < A)
        printf("El valor de C entre B es menor que A \n");
    else
        printf("El valor de C entre B es mayor que A \n");
    if (C/B==-10)
        printf("El valor de C entre B es igual a -10 \n");
    else
        printf("El valor de C entre B es diferente a -10 \n");
    if (A+B+C==5)
        printf("El resultado de la suma de A, B, C es igual a 5 \n");
    else
        printf("El resultado de la suma de A, B, C es difernte a 5 \n");
    if (A+B==8 && A-B==2)
        printf("El valor de A + B es igual a 8 y su resta es igual a 2 \n");
    else
        printf("El valor de A + B es diferente a 8 y su resta es diferente a 2 \n");
    if (A+B==8 || A-B==6)
        printf("El valor de A + B es igual a 8 o el valor a A - B es igual a 6 \n");
    else
        printf("El valor de A + B es diferente a 8 o el valor a A - B es diferente a 6 \n");
    if (A>3 && B>3 && C<3)
        printf("A es mayor a 3, B es mayor a 3 y C es menor que 3 \n");
    else
        printf("A es menor a 3, B es menor a 3 y C es mayor que 3 \n");

    return 0;
}
