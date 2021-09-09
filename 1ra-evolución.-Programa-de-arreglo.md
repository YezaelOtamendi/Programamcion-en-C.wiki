#include <stdio.h>

int main (void){

    float X[13] = {3.3, 4.5, 5.0, 3.4, 4.2, 5.3, 3.2, 4.3, 5.2, 7.1, 3.3, 4.8, 5.2};
    int i;

    for (i=0; i<13; i++){
        if (X[i]<3.5){
            printf("Imperceptible, sin problema \n");
        }
        if ((X[i]>3.5)&&(X[i]<5.4)){
            printf("Sin problemas, avisar \n");
        }
        if ((X[i]>5.5)&&(X[i]<6)){
            printf("Emitir alerta, desalojar \n");
        }
        if ((X[i]>6.1)&&(X[i]<6.9)){
            printf("Emitir alerta, enviar equipos de apoyo \n");
        }
        if ((X[i]>7)&&(X[i]<7.9)){
            printf("Emitir alerta, enviar equipos de rescate \n");
        }
        if (X[i] > 8){
            printf("Emergencia nacional, solicitar apoyo externo \n");
        }
    }
    return 0;
}
