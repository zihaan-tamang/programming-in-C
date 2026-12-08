# programming-in-C
practice of c program
/* #include <stdio.h>
#include <math.h>
int main () {
    float x = 30.00;
     //x = sqrt(x);
    // x = pow(x,2);
    // x = round(x);
    //x = ceil(x);
    //x = floor(x);
    //x = log(x);
    x = sin(x);
    printf("%.2f\n",x);

    return 0 ;
} */

#include <stdio.h>
#include <math.h>

int main() {
    double radius = 0.0;
    double area = 0.0;
    const double pi = 3.14159;
    double Surface_Area = 0.0;
    double Volume = 0.0;
    

    printf("Enter the radius : ");
    scanf("%lf", &radius);

    area = pi * pow(radius,2);
    Surface_Area = 4*pi*pow(radius,2);
    Volume = (4/3) *pi*pow(radius,3);

    printf("Area : %.2lf \n",area);
    printf("SurfaceArea : %.2lf\n", Surface_Area);
    printf("Volume : %.2lf", Volume);

    return 0;
}

