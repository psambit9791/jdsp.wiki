###### The examples provided here use this signal: 
![cos(2\pi\times0.5t) + 0.2sin(2\pi\times2.5t+0.1) + 0.2sin(2\pi\times15.3t) + 0.1sin(2\pi\times16.7t + 0.1) + 0.1sin(2\pi\times23.45t+0.8)](https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+cos%282%5Cpi%5Ctimes0.5t%29+%2B+0.2sin%282%5Cpi%5Ctimes2.5t%2B0.1%29+%2B+0.2sin%282%5Cpi%5Ctimes15.3t%29+%2B+0.1sin%282%5Cpi%5Ctimes16.7t+%2B+0.1%29+%2B+0.1sin%282%5Cpi%5Ctimes23.45t%2B0.8%29)

## FIRWin2

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/filters/firls/firls.png|alt=firls]]


The parameters for this filter are as follows:
* Taps ⇨ 7
* Bands ⇨ [0Hz, 1Hz, 2Hz, 4Hz, 4.5Hz, 5Hz]
* Gains ⇨ [0.0, 0.0, 1.0, 1.0, 0.0, 0.0]
* Sampling Frequency ⇨ 100Hz

###### Code
```  
double samplingRate = 100;
double[] freqs = {0.0, 1.0, 2.0, 4.0, 4.5, 5.0};
double[] gains = {0.0, 0.0, 1.0, 1.0, 0.0, 0.0};
int taps = 7;

FIRLS fwls = new FIRLS(taps, samplingRate);
double[] coefficients = fwls.computeCoefficients(freqs, gains);
double[] out = fwls.firfilter(coefficients, signal);
```  