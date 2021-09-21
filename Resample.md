Resamples a signal to the provided number of samples. This is done in one of two ways --- using Fourier Transform or using Polyphase filtering.

###### The examples provided here use this signal: 

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/signal/resample/signal.png|alt=signal]]

This signal has 20 datapoints; the objective is to increase the number of samples of this signal to 100 datapoints.

### The Fourier Transform Method

###### CODE
```
Resample rs = new Resample(this.signal, 100);
double[] resampled = rs.resampleSignal();
```

The following plot shows the output of resampling compared to the original signal.

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/signal/resample/resample.png|alt=fft_resample]]


### The Polyphase Filtering Method


###### CODE
```
Resample rs = new Resample(this.signal, 100, 20, "constant");
double[] resampled = rs.resampleSignal();
```

The following plot shows the output of resampling compared to the original signal.

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/signal/resample/resample_poly.png|alt=poly_resample]]