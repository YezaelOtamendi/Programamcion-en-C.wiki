#include <stdio.h>

int main (void){

    char minus, mayus;

    printf("Introduse un caracter en minuscula: ");
    scanf("%c", &minus);

    mayus=minus-32;

    printf("El caracter '%c' en mayuscula es '%c'\n", minus, mayus);
}