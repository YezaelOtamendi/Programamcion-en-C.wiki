#include <stdio.h>

#include <math.h>

int main(void) {
	
	int arr [10]={5, 6, 5, 6, 8, 7, 9, 7, 6, 10};

	float med, a, desv;
	float var=0;
	int i,sum;
	sum=0;

	for (i=0; i<10; i++)
	{
		sum=sum + arr[i];
		a=(arr[i]-med);
		var=pow(a,2)/10;
		desv=sqrt(var);
	}
	med=sum/10;
	printf ("La varianza de este conjunto de números es: %1.2f", var);
	printf ("\nLa desviación estándar del conjunto de números es: %1.2f", desv);
	
	return 0;
}