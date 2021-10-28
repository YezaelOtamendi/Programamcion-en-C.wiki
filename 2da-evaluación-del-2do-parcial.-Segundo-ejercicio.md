#include <stdio.h>

void tabla (float *p, int n);

int main (void){

    int i;
    float a[5]={0, 0, 0, 0, 0};

    for (i=0; i<5; i++){
        printf("Inserte el valor para la posicion %d: ", i+1);
        scanf("%f", &a[i]);
    }
    printf("\nC1\t");
    printf("C2\t");
    printf("C3\n");

    tabla (a, 5);

    return 0;
}

void tabla (float *p, int n){

    int i;

    for (i=0; i<5; i++){
        printf("a\t");
        printf("%.2f\t", p[i]);
        printf("%p\n", &p[i]);
    }
}