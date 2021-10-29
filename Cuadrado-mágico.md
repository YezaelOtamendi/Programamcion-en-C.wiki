#include <stdio.h>

#include <math.h>

int main (void){

	int n, m, i, j, x = 0;
	int y[81];
	
	for (i=0; i<81; i++){
		y[i]=0;
	}
	
	printf("Inserte el numero a sacar su cuadrado magico: ");
	scanf("%d", &n);
	
	if (3<n){
		if (n<10){
			m = pow(n, 2);
			
			for (i=0; i<m; i++){
				y[i]=i+1;
			}
			
			printf("\nEl cuadrado del numero es: %d", m);
			printf("\nEl cuadrado magico es:\n");
			
			for (i=0; i<m; i++){
				if (x==n){
					printf("\n");
					
					for (j=i+n; j>i; j--){
						printf("%d\t", y[j]);
					}
					
					printf ("\n");
						
					x = 0;
					i=j+n;
					
				}
				
				if (x!=n){
					printf("%d\t", y[i]);
					
					x=x+1;	
				}
			}
		}
	}
	return 0;
}