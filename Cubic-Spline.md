## FIRWin1

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/splines/b3.png|alt=cubic]]

The cubic spline is a B-spline of degree 3. JDSP provides the CubicSpline class as a child class of BSpline.
The output for a spline with 201 points for a signal with 41 points is shown in the image.

**computeFunction()** accepts two arguments - a monotonoically increasing interval (*x*) and their values (*y*).

**getValue()** accepts one argument - a monotonically increasing interval with the same extremes as *x* but with different samples.

###### Code
```
CubicSpline cbs = new CubicSpline();
cbs.computeFunction(this.x, this.y);
double[] xnew = UtilMethods.linspace(0.0, 10.0, 201, true);
double[] result = cbs.getValue(xnew);
```  