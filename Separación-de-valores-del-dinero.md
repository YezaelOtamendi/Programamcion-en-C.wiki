#include <stdio.h>

int main (void){

    float ed;
    int fed;
    int m50c, m20c, m10c, m5c;

    printf("Euros a devolver: ");
    scanf("%f", &ed);

    fed=ed*100.0;
    m50c=fed/50;

    fed=fed-50*m50c;
    m20c=fed/20;

    fed=fed-20*m20c;
    m10c=fed/10;

    fed=fed-10*m10c;
    m5c=fed/5;

    printf("La cantidad de %f euros se devolvera de la siguiente forma:\n", ed);
    printf("- %d monedas de 50 centimos\n", m50c);
    printf("- %d monedas de 20 centimos\n", m20c);
    printf("- %d monedas de 10 centimos\n", m10c);
    printf("- %d monedas de 5 centimos\n", m5c);
}