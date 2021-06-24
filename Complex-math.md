The Mandelbrot set is defined as the points C in the complex number plane where |Z| stays below 2 when the function Z = Z² + C is repeated with the starting value of Z = 0.

For practical reasons the function is only repeated a certain number of times to determine if the absolute value stays below 2, rather than an infinite number of times.

If we draw just the actual Mandelbrot set, we get a shape with a single color. To get the nice colors that we see, we give different colors to the pixels close to the set depending on how many iterations were needed before the absolute value of Z gets larger than 2. Therefore we want the number of iterations, not just whether a pixels is inside or outside the Mandelbrot set.

Using a complex number type, code for this would look like this:

```
int Calculate(complex C) {
  int maxIterations = 1000;
  int iterations = 0;
  complex Z = 0;
  while (iterations < maxIterations && Math.Abs(Z) < 2) {
    Z = Z * Z + C;
    iterations++;
  }
  return iterations;
}
```

For performace reasons the calculations are done using two floating point variables for each complex number. For the Z value we use the variables Zr and Zi for the real and imaginary components.

The first iteration of the function can be precalculated, as we see that `0 * 0 + C` is just C.

The absolute value of a complex number is the distance to origio, i.e. Sqrt(Zr² + Zi²). We can remove the square root of that by squaring the 2 that we compare it to.

Using real and imaginary compnents in the calcuation, Z = Z² + C becomes:

`Zr + Zi = (Zr + Zi)² + Cr + Ci`

Expanding the square of Zr + Zi, we get:

`Zr + Zi = Zr * Zr - Zi * Zi + 2 * Zr * Zi + Cr + Ci`

Note that the square of Zi becomes a negative real number, as the imaginary value i is the sqare root of -1.

Separating the real and imaginary parts of the numbers, we get these two functions:

`Zr = Zr * Zr - Zi * Zi + Cr`

`Zi = 2 * Zr * Zi + Ci`

This two functions should be calculated in parallel, so that you get a new set of Zr and Zi values from the previous set.

From this we can write code that uses regular floating point variables:

```
int Calculate(double Cr, double Ci) {
  int maxIterations = 1000;
  int iterations = 0;
  double Zr = Cr;
  double Zi = Ci;
  while (iterations < maxIterations && (Zr * Zr + Zi * Zi) < 4) {
    double newZr = Zr * Zr - Zi * Zi + Cr;
    double newZi = 2 * Zr * Zi + Ci;
    Zr = newZr;
    Zi = newZi;
    iterations++;
  }
  return iterations;
}
```

This can be optimized a bit by only squaring Zr and Zi once, and rearraning the calculations a bit:

```
int Calculate(double Cr, double Ci) {
  int maxIterations = 1000;
  int iterations = 0;
  double Zr = Cr;
  double Zi = Ci;
  while (iterations < maxIterations) {
    double Zr2 = Zr * Zr;
    double Zi2 = Zi * Zi;
    if (Zr2 + Zi2 >= 4) {
      break;
    }
    Zi = 2 * Zr * Zi + Ci;
    Zr = Zr2 - Zi2 + Cr;
    iterations++;
  }
  return iterations;
}
```

The actual code used follows this principe, but it also has loops for calculating an area of pixels instead of just one pixel, and putting the result in an array.
