#include <stdio.h>

int main (void)

{

    int num1, num2;
    int resul;

    printf("Inserte el primer digito: \n");
    scanf("%d", &num1);
    printf("Inserte el segundo digito: \n");
    scanf("%d", &num2);

    if(num1>num2)
    {
        printf("El numero 1 es mayor que el numero 2 \n");
        resul=num1-num2;
        printf("La diferencia de los dos numero es de: %d", resul);
    }
    else
    {
        printf("El numero 2 es mayor al numero 1 \n");
        resul=num2-num1;
        printf("La diferencia de los numeros es de: %d", resul);
    }
    return 0;
}