#include <stdio.h>

int main (void){

    int i, x=0, s, r, a[10] = {0, 0, 0, 0, 0, 0, 0, 0, 0, 0};

    for (i=0; i<10; i++){
        printf("Inserta el valor para la posicion %d: ", i+1);
        scanf("%d", &a[i]);

        if (a[i] < 0){
            a[i]=0;
            break;
        }
    }
    for (i=0; i<10; i++){
        if (a[i]!= 0){
            x=x+1;
        }
        s=s+a[i];
    }
    r=s/x;
    printf("La media de los numeros insertados es de: %d", r);
}
