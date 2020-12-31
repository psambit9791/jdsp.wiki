Resamples a signal to the provided number of samples using Fourier method.

###### The examples provided here use this signal: 

[[https://github.com/psambit9791/jDSP/blob/release06/res/wiki/signal/resample/signal.png|alt=signal]]

This signal has 20 datapoints; the objective is to increase the number of samples of this signal to 100 datapoints.

###### CODE
```
Resample rs = new Resample(this.signal, 100);
double[] resampled = rs.resampleSignal();
```

The following plot shows the output of resampling compared to the original signal.

[[https://github.com/psambit9791/jDSP/blob/release06/res/wiki/signal/resample/resample.png|alt=signal]]