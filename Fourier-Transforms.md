## Discrete Fourier Transform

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
DiscreteFourier fft = new DiscreteFourier(signal);
fft.dft();
```

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/transforms/dft/dft.png|alt=dft]]

###### CODE
```
boolean onlyPositive = true;
double[] out = fft.returnAbsolute(onlyPositive); //Positive Absolute
```

```
boolean onlyPositive = true;
double[] out = fft.returnFull(onlyPositive); //Positive Complex
```

```
boolean onlyPositive = false;
double[] out = fft.returnAbsolute(onlyPositive); //Full Absolute
```


```
boolean onlyPositive = false;
double[] out = fft.returnFull(onlyPositive); //Full Complex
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
InverseDiscreteFourier transformer = new InverseDiscreteFourier(complexSequence); 
transformer.idft();
```

###### CODE
```
double[] outReal = transformer.get_real_signal(); //To get only the real component
double[] outAbsolute = transformer.get_absolute_signal(); //To get the absolute value of the complex signal
double[][] out = transformer.get_complex_signal(); // To get the complex signal
```

The image shows the plot of the complex output. As you can see, the real component represents the original signal: ![\sin(40\pi t) + \frac{1}{2}\sin(400\pi t)](https://render.githubusercontent.com/render/math?math=%5Csin(40%5Cpi%20t)%20%2B%20%5Cfrac%7B1%7D%7B2%7D%5Csin(400%5Cpi%20t))

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/transforms/idft/idft.png|alt=idft]]
