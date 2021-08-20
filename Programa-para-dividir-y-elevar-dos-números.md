#include <stdio.h>
 
int main(void) {

	int a,b,div,p;

	printf("Indique el valor del primer número: \n");
	scanf ("%d", &a);

	printf("Indique el valor del segundo número: \n ");
	scanf ("%d", &b);

	div=a/b;
	printf("\n La división de los dos números es: %d", div);

	p=pow(a,b);
	printf("\n La potencia de los dos números es: %d", p);
	
	return 0;
}