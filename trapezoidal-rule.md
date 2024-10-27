#include <stdio.h>

int main() {
    // Define the given values from the table
    double x[] = {1.6, 1.8, 2.0, 2.2, 2.4, 2.6, 2.8, 3.0, 3.2, 3.4, 3.6, 3.8};
    double fx[] = {4.953, 6.050, 7.389, 9.025, 11.023, 13.464, 
                   16.445, 20.086, 24.533, 29.964, 36.598, 44.701};
    
    int n = 8; // Number of intervals (from x = 1.8 to x = 3.4)
    double a = 1.8, b = 3.4; // Integration limits
    double h = (b - a) / n;  // Step size

    // Apply the trapezoidal rule
    double integral = fx[1] + fx[9]; // First and last terms (f(a) and f(b))
    
    for (int i = 2; i < 9; i++) {
        integral += 2 * fx[i]; // Sum of 2 * f(x_i) for intermediate points
    }
    
    integral = (h / 2) * integral; // Final result

    printf("The integral of f(x) from %.1f to %.1f is: %.4lf\n", a, b, integral);

    return 0;
}