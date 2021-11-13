## Discrete & Fast Fourier Transform

We apply the Discrete Fourier Transform to decompose the signal and represent it as a sum of periodic components. On decomposition we get a real component and an imaginary component. For DFT on real signals, the frequencies are mirrored around the centre.

In this library, we are able to get all 4 variations:
* Positive Absolute Values
* Positive Complex Values
* Full Absolute Values
* Full Complex Values

###### The examples provided here use this signal: 
![\sin(40\pi t) + \frac{1}{2}\sin(400\pi t)](https://render.githubusercontent.com/render/math?math=%5Csin(40%5Cpi%20t)%20%2B%20%5Cfrac%7B1%7D%7B2%7D%5Csin(400%5Cpi%20t))

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/transforms/dft/signal.png|alt=signal]]

###### CODE
```
Fourier dft = new DiscreteFourier(signal); //Works well for short signals (<200 points)
OR
Fourier dft = new FaseFourier(signal); //Works well for longer signals (>200 points)
dft.transform();
```

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/transforms/dft/dft.png|alt=dft]]

###### CODE
```
boolean onlyPositive = true;
double[] out = dft.returnAbsolute(onlyPositive); //Positive Absolute
```

```
boolean onlyPositive = true;
double[] out = dft.returnFull(onlyPositive); //Positive Complex
```

```
boolean onlyPositive = false;
double[] out = dft.returnAbsolute(onlyPositive); //Full Absolute
```

```
boolean onlyPositive = false;
double[] out = dft.returnFull(onlyPositive); //Full Complex
```

<br/>

## Inverse Discrete Fourier Transform

We apply the Inverse Discrete Fourier Transform to a complex sequence to reconstruct the original signal. This process also generate a signal with a real and an imaginary component.

In this library, the IDFT works in 2 modes:
* For a real sequence
* For a complex sequence

###### In the examples provided here the source signal is: 
![\sin(40\pi t) + \frac{1}{2}\sin(400\pi t)](https://render.githubusercontent.com/render/math?math=%5Csin(40%5Cpi%20t)%20%2B%20%5Cfrac%7B1%7D%7B2%7D%5Csin(400%5Cpi%20t))

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/transforms/idft/sequence.png|alt=sequence]]

###### CODE
```
// Automatically detects real and complex sequence and performs IDFT accordingly
InverseFourier idft = new InverseDiscreteFourier(complexSequence); //When DFT is performed using DiscreteFourier
OR
InverseFourier idft = new InverseFastFourier(complexSequence); //When DFT is performed using FasrFourier
idft.transform();
```

###### CODE
```
double[] outReal = idft.getRealSignal(); //To get only the real component
double[] outAbsolute = idft.getAbsoluteSignal(); //To get the absolute value of the complex signal
double[][] out = idft.getComplexSignal(); // To get the complex signal
```

The image shows the plot of the complex output. As you can see, the real component represents the original signal: ![\sin(40\pi t) + \frac{1}{2}\sin(400\pi t)](https://render.githubusercontent.com/render/math?math=%5Csin(40%5Cpi%20t)%20%2B%20%5Cfrac%7B1%7D%7B2%7D%5Csin(400%5Cpi%20t))

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/transforms/idft/idft.png|alt=idft]]
