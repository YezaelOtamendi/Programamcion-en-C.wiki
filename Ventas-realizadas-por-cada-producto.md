#include <stdio.h>

int main (void){

    long int vc, vn, vl;
    float pc, pn, pl;
    float tc, tn, tl;

    printf("Datos de la cola: \n");
    printf("\tVentas:");
    scanf("%1d", &vc);
    printf("\tPrecio:");
    scanf("%f", &pc);

    printf("Datos de la naranja: \n");
    printf("\tVentas:");
    scanf("%1d", &vn);
    printf("\tPrecio:");
    scanf("%f", &pn);

    printf("Datos del limon: \n");
    printf("\tVentas:");
    scanf("%1d", &vl);
    printf("\tPrecio:");
    scanf("%f", &pl);

    tc=vc*pc;
    tn=vn*pn;
    tl=vl*pl;

    printf("Producto    Ventas  Precio  Total\n");
    printf("---------------------------------\n");
    printf("Cola    %71d    %4.2f   %9.2f\n", vc, pc, tc);
    printf("Naranja %71d    %4.2f   %9.2f\n", vn, pn, tn);
    printf("Limon   %71d    %4.2f   %9.2f\n", vl, pl, tl);
}