#include <stdio.h>

int main(void)

{

    int pes, x;
    float conv=0;

    printf("Inserte el valor de pesos mexicanos: \n");
    scanf("%d", &pes);
    printf("A que valor lo desea convertir \n 1) Dolares estadunidense\n 2) Dolares canadienses\n 3) Bitcoin\n 4) Euro\n 5) Rublo ruso\n");
    scanf("%d", &x);

    switch(x)
    {
        case 1:
            printf("Sus %d pesos se convertiran a dolares estadunidense \n", pes);
            conv=pes*0.049;
            printf("La conversion de %d a dolares estadunidenses es: %1.2f", pes, conv);
        break;

        case 2:
            printf("Sus %d pesos se convertiran a dolares canadienses \n", pes);
            conv=pes*0.062;
            printf("La conversion de %d a dolares canadienses es: %1.2f", pes, conv);
        break;

        case 3:
            printf("Sus %d pesos se convertiran a Bitcoin \n", pes);
            conv=pes*0.0000010;
            printf("La conversion de %d a bitcoins es: %1.2f", pes, conv);
        break;

        case 4:
            printf("Sus %d pesos se convertiran a euro \n", pes);
            conv=pes*0.042;
            printf("La conversion de %d a euro es: %1.2f", pes, conv);
        break;

        case 5:
            printf("Sus %d pesos se convertiran a rublo ruso \n", pes);
            conv=pes*3.65;
            printf("La conversion de %d a rublo ruso es: %1.2f", pes, conv);
        break;

        default:
            printf("El valor introducido es erroneo");
    }
    return 0;
}
