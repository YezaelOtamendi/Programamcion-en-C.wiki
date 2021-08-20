#include <stdio.h>

#include <math.h>
 
int main(void) {

	int arr [30]={15, 20, 18, 21, 17, 17, 22, 18, 21, 19, 15, 20, 18, 21, 17, 17, 22, 18, 21, 19, 15, 20, 18, 21, 17, 17, 22, 18,
 	21, 19};

	float mean;
	int i, sum;
	sum = 0;

	for (i=0; i<30; i++)
	{
		sum=sum + arr [i];
	}

	mean = sum/30;
	printf ("La media de las temperaturas del mes es: %1.2f", mean);

	return 0;
}