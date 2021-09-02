#include <stdio.h>

int main (void)

{

    int A, B, C, D;

    printf("Incerte el valor de A:  \n");
    scanf("%d", &A);
    printf("Incerte el valor de B:  \n");
    scanf("%d", &B);
    printf("Incerte el valor de C:  \n");
    scanf("%d", &C);
    printf("¿Que es lo que quiere revisar? \n 1. A>3 \n 2. A>C \n 3. B!=C \n 4. A==3 \n 5. A*B=15 \n 6. C/B<A \n 7. C/B=-10 \n 8. A+B+C=5 \n 9. A+B=8 y A-B=2 \n 10. A+B=8 o A-B=6 \n 11. A>3 y B>3 y C<3\n");
    scanf("%d", &D);

    switch (D){
        case 1:
            if (A>3)
                printf("El valor de A es mayor a 3 \n");
            else
                printf("El valor de A es menor a 3 \n");
            break;

        case 2:
            if (A>C)
                printf("El valor de A es mayor que el de C \n");
            else
                printf("El valor de A es menor al de C \n");
            break;

        case 3:
            if (B!=C)
                printf("El valor de B es diferente a C \n");
            else
                printf("El valor de B es igual a C \n");
            break;

        case 4:
             if (A==3)
                printf("El valor de A es igual a 3 \n");
            else
                printf("El valor de A es diferente a 3 \n");
            break;

        case 5:
            if (A*B==15)
                printf("El valor de A multiplicado por B es igual a 15 \n");
            else
                printf("El valor de A multiplicado por B es diferente a 15 \n");
            break;

        case 6:
            if (C/B < A)
                printf("El valor de C entre B es menor que A \n");
            else
                printf("El valor de C entre B es mayor que A \n");
            break;

        case 7:
            if (C/B==-10)
                printf("El valor de C entre B es igual a -10 \n");
            else
                printf("El valor de C entre B es diferente a -10 \n");
            break;

        case 8:
            if (A+B+C==5)
                printf("El resultado de la suma de A, B, C es igual a 5 \n");
            else
                printf("El resultado de la suma de A, B, C es difernte a 5 \n");
            break;

        case 9:
            if (A+B==8 && A-B==2)
        printf("El valor de A + B es igual a 8 y su resta es igual a 2 \n");
    else
        printf("El valor de A + B es diferente a 8 y su resta es diferente a 2 \n");

        case 10:
            if (A+B==8 || A-B==6)
                printf("El valor de A + B es igual a 8 o el valor a A - B es igual a 6 \n");
            else
                printf("El valor de A + B es diferente a 8 o el valor a A - B es diferente a 6 \n");
            break;

        case 11:
            if (A>3 && B>3 && C<3)
                printf("A es mayor a 3, B es mayor a 3 y C es menor que 3 \n");
            else
                printf("A es menor a 3, B es menor a 3 y C es mayor que 3 \n");
            break;
    }
    return 0;
}
