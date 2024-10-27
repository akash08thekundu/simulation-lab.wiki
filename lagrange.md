#include<stdio.h>

void printLagrangePolynomial(float x[], float y[], int n) {
    int i, j;

    printf("L(x) = ");
    for (i = 0; i < n; i++) {
        // Print the coefficient y[i]
        printf("(%.2f", y[i]);

        // Print the basis polynomial L_i(x)
        for (j = 0; j < n; j++) {
            if (j != i) {
                printf(" *( (x - %.2f) / (%.2f - %.2f))", x[j], x[i], x[j]);
            }
        }

        printf(")");

        // Add '+' between terms
        if (i < n-1 ) {
            printf(" + ");
        }
    }

    printf("\n");
}



int main(){
    int n,i,j,k;
    float x[100],y[100],xn,yn=0,num,denm;
    printf("enter the max degree of the polynomial:");
    scanf("%d",&n);
    for(i=0;i<n;i++){
        printf("enter the value of x y:\n");
        scanf("%f %f",&x[i],&y[i]);


    }
    printf("enter the input xn:\n");
    scanf("%f",&xn);
    for(i=0;i<n;i++){
        num=1;
        denm=1;
        for(j=0;j<n;j++){
            if(i!=j){
                num=num*(xn-x[j]);
                denm=denm*(x[i]-x[j]);
            }
        }
        yn=yn+(num/denm)*y[i];

    }
    printf("the result is: %f\n",yn);
    printf("\n");
    printLagrangePolynomial(x,y,n);

    
    return 0;
}