#include <stdio.h>

int main (void)

{

    int n, M, m;
    float x;

    printf("Incerte el numero: \n");
    scanf("%d", &n);

    x=n%2;
    M=n+2;
    m=n-2;

    if (x==0)

    {
        printf("El numero que ingreso es un entero \n");
        printf("El numero par siguiente es: %d \n", M);
        printf("El numero par anterior es: %d \n", m);
    }
    else
    {
        printf("El numero que ingreso es inpar \n");
        printf("El numero inpar siguiente es: %d \n", M);
        printf("El numero inpar anterior es: %d \n", m);
    }
}
