###### The examples provided here use this signal: 
![cos(2\pi\times0.5t) + 0.2sin(2\pi\times2.5t+0.1) + 0.2sin(2\pi\times15.3t) + 0.1sin(2\pi\times16.7t + 0.1) + 0.1sin(2\pi\times23.45t+0.8)](https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+cos%282%5Cpi%5Ctimes0.5t%29+%2B+0.2sin%282%5Cpi%5Ctimes2.5t%2B0.1%29+%2B+0.2sin%282%5Cpi%5Ctimes15.3t%29+%2B+0.1sin%282%5Cpi%5Ctimes16.7t+%2B+0.1%29+%2B+0.1sin%282%5Cpi%5Ctimes23.45t%2B0.8%29)

## FIRWin2

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/filters/firwin2/firwin2.png|alt=firwin2]]

#### Type 1 Filter

The parameters for this filter are as follows:
* Taps ⇨ 15
* Cutoff Frequency ⇨ [0Hz, 25Hz, 50Hz]
* Gains ⇨ [0.0, 1.0, 1.0]
* Sampling Frequency ⇨ 100Hz

###### Code
```  
double samplingRate = 100;
double[] freqs = {0.0, 25, 50};
double[] gains = {0.0, 1.0, 1.0};
int taps = 15;

FIRWin2 fw2 = new FIRWin2(taps, samplingRate);
double[] outCoeffs = fw2.computeCoefficients(freqs, gains);
double[] filteredX = fw2.firfilter(outCoeffs, signal);
```  


#### Type 2 Filter

The parameters for this filter are as follows:
* Taps ⇨ 10
* Cutoff Frequency ⇨ [0Hz, 25Hz, 50Hz]
* Gains ⇨ [1.0, 1.0, 0.0]
* Sampling Frequency ⇨ 100Hz

###### Code
```  
double samplingRate = 100;
double[] freqs = {0.0, 25, 50};
double[] gains = {1.0, 1.0, 0.0};
int taps = 10;

FIRWin2 fw2 = new FIRWin2(taps, samplingRate);
double[] outCoeffs = fw2.computeCoefficients(freqs, gains);
double[] filteredX = fw2.firfilter(outCoeffs, signal);
```  


#### Type 3 Filter

The parameters for this filter are as follows:
* Taps ⇨ 15
* Cutoff Frequency ⇨ [0Hz, 25Hz, 50Hz]
* Gains ⇨ [0.0, 1.0, 0.0]
* Sampling Frequency ⇨ 100Hz

###### Code
```  
double samplingRate = 100;
double[] freqs = {0.0, 25, 50};
double[] gains = {0.0, 1.0, 0.0};
int taps = 15;

FIRWin2 fw2 = new FIRWin2(taps, samplingRate, true);
double[] outCoeffs = fw2.computeCoefficients(freqs, gains);
double[] filteredX = fw2.firfilter(outCoeffs, signal);
```  


#### Type 4 Filter

The parameters for this filter are as follows:
* Taps ⇨ 10
* Cutoff Frequency ⇨ [0Hz, 25Hz, 50Hz]
* Gains ⇨ [0.0, 1.0, 1.0]
* Sampling Frequency ⇨ 100Hz

###### Code
```  
double samplingRate = 100;
double[] freqs = {0.0, 25, 50};
double[] gains = {0.0, 1.0, 1.0};
int taps = 10;

FIRWin2 fw2 = new FIRWin2(taps, samplingRate, true);
double[] outCoeffs = fw2.computeCoefficients(freqs, gains);
double[] filteredX = fw2.firfilter(outCoeffs, signal);
```  