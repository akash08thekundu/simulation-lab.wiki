#include <stdio.h>
#include <stdlib.h>

// Function to perform Gaussian elimination
void gaussianElimination(int n, double A[n][n+1], double x[n]) {
    for (int i = 0; i < n; i++) {
        // Partial pivoting
        for (int k = i + 1; k < n; k++) {
            if (abs(A[i][i]) < abs(A[k][i])) {
                for (int j = 0; j <= n; j++) {
                    double temp = A[i][j];
                    A[i][j] = A[k][j];
                    A[k][j] = temp;
                }
            }
        }

        // Eliminate below the current row
        for (int k = i + 1; k < n; k++) {
            double t = A[k][i] / A[i][i];
            for (int j = i; j <= n; j++) {
                A[k][j] = A[k][j] - t * A[i][j];
            }
        }
    }

    // Back substitution
    for (int i = n - 1; i >= 0; i--) {
        x[i] = A[i][n];
        for (int j = i + 1; j < n; j++) {
            x[i] = x[i] - A[i][j] * x[j];
        }
        x[i] = x[i] / A[i][i];
    }
}

// Function to generate Vandermonde matrix and solve for coefficients
void vandermondeInterpolation(int n, double x[], double y[], double coeffs[]) {
    double V[n][n+1];

    // Construct the Vandermonde matrix
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            V[i][j] = 1.0;
            for (int k = 0; k < j; k++) {
                V[i][j] *= x[i];
            }
        }
        V[i][n] = y[i];
    }

    // Solve using Gaussian elimination
    gaussianElimination(n, V, coeffs);
}

// Function to print the polynomial
void printPolynomial(int n, double coeffs[]) {
    printf("The interpolating polynomial is:\n");
    for (int i = 0; i < n; i++) {
        printf("%+lf * x^%d ", coeffs[i], i);
    }
    printf("\n");
}

int main() {
    int n;

    // Input the number of data points
    printf("Enter the number of data points: ");
    scanf("%d", &n);

    double x[n], y[n], coeffs[n];

    // Input x and y values
    printf("Enter the x values:\n");
    for (int i = 0; i < n; i++) {
        scanf("%lf", &x[i]);
    }

    printf("Enter the y values:\n");
    for (int i = 0; i < n; i++) {
        scanf("%lf", &y[i]);
    }

    // Perform Vandermonde interpolation
    vandermondeInterpolation(n, x, y, coeffs);

    // Print the resulting polynomial
    printPolynomial(n, coeffs);

    return 0;
}