#include <stdio.h>

#include <conio.h>

void Ordenar (int v[], int N);

int main (void){

    int v[6]={23, 78, 45, 8, 32, 56};
    int i;

    Ordenar (v, 6);
    for (i=0; i<6; i++){
        printf("%d\t", v[i]);
    }
    return 0;
}

void Ordenar (int v[], int N){

    int i, j, pos_min;
    int tmp;

    for (i=0; i<N-1; i++) {
        pos_min = i;
        for (j=i+1; j<N; j++){
            if (v[j]<v[pos_min]){
                pos_min = j;
                tmp = v[i];
                v[i] = v[pos_min];
                v[pos_min] = tmp;
            }
        }
    }
}