## Forward Sine Transform

The DiscreteSine and FastSine classes decomposes a finite sequence of data points in terms of a sum of sine functions of different frequencies. This is different from the Fourier transform which decomposes the input signal into both sine and cosine functions.

This class incorporates 4 of the 8 types of transforms - Type I - IV. Refer to this [link](https://en.wikipedia.org/wiki/Discrete_sine_transform#Definition) for more details about each type - and their utlities.


###### The examples provided here use this signal: 
$\sin(40\pi t) + \frac{1}{2}\sin(400\pi t)$

[[https://github.com/psambit9791/jdsp/blob/master/res/wiki/transforms/dst/signal.png|alt=signal]]

###### CODE

***STANDARD NORMALIZATION***

If using DCT, we can use all types 1 to 4, while performing the transformation:

```
DiscreteSine dst = new DiscreteSine(signal); //signal is a double[]

// Type 1 
dst.transform(1);
double[] outputType1 = dst.getMagintude()

// Type 2 
dst.transform(2);
double[] outputType2 = dst.getMagintude()

// Type 3
dst.transform(3);
double[] outputType3 = dst.getMagintude()

// Type 4
dst.transform(4);
double[] outputType4 = dct.getMagintude()
```

Fast Cosine Transform is a more efficient implementation but only exists for Type 1 Transform. *This acts as a wrapper on top of Apache Math 3's implementation of FastCosineTransformer*

```
FastSine f1 = new FastSine(signal); //signal is a double[]
f1.transform();
double[] out = f1.getMagnitude();
```

[[https://github.com/psambit9791/jdsp/blob/master/res/wiki/transforms/dst/dst_standard.png|alt=dft]]

***ORTHOGONAL NORMALIZATION***

```
DiscreteSine dst = new DiscreteSine(signal, DiscreteSine.Normalization.ORTHOGONAL); //signal is a double[]
dst.transform(1); // Type can be 1, 2, 3 or 4
double[] outputType1 = dst.getMagintude()
```

Fast Sine Transform is again limited to Type 1.

```
FastSine f1 = new FastSine(signal, FastSine.Normalization.ORTHOGONAL); //signal is a double[]
f1.transform();
double[] out = f1.getMagnitude();
```

[[https://github.com/psambit9791/jdsp/blob/master/res/wiki/transforms/dst/dst_ortho.png|alt=dft]]

<br/>