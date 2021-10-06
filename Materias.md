#include <stdio.h>

#include <conio.h>

int main (void){

    int a = 5;
    int b = 20;
    float matriz[5][20];
    float vector[5], vector2[20];
    int i, j, g, h, x;

    printf("Escriba las cantidades con dos numeros decimales\n");

    for (i=0; i<a; i++){
        g=i+1;
        for (j=0; j<b; j++){
            h=j+1;
            printf("Indica la calificacion de la %d materia del %d alumno: ", g, h);
            scanf("%d", &matriz[i][j]);
            vector[i]=vector[i]+matriz[i][j];
            vector2[j]=vector2[j]+matriz[i][j];
        }
    }
    printf("Los valores registrados son: \n\n");
    for (i=0; i<a; i++){
        for (j=0; j<b; j++){
            printf("%d  ", matriz[i][j]);
        }
        printf("\n");
    }
    printf("\n\nEl promedio por alumno es de: \n");
    for (j=0; j<b; j++){
        vector2[j]=vector2[j]/5;
        printf("%.2f\n", vector2[j]);
    }
    printf ("\n\nEl promedio por materia es de: \n");
    for (i=0; i<a; i++){
        vector[i]=vector[i]/20;
        printf("%.2f\n", vector[i]);
    }
    for (j=0; j<b; j++){
        if (vector2[j]<7){
            x=x+1;
        }
    }
    printf("\nHay un total de %d alumnos reprobados", x);

    getch();
    return 0;
}
