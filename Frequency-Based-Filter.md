# Frequency-Based Filter

#### This library provides 3 kinds of frequency-based filters.
1. _Butterworth Filter_
2. _Chebyshev Filter (Type I and Type II)_
3. _Bessel Filter_

This page explains the usage of all these filters in the context of this library.

###### The examples provided here use this signal: 
![\sin(10\pi t) + \sin(30\pi t) + \sin(60\pi t)](https://render.githubusercontent.com/render/math?math=%5Csin(10%5Cpi%20t)%20%2B%20%5Csin(30%5Cpi%20t)%20%2B%20%5Csin(60%5Cpi%20t))


## Butterworth Filter

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/filters/butterworth/butter.png|alt=butterworth]]

#### Low-Pass Filter

The parameters for this filter are as follows:
* Order ⇨ 4
* Cutoff Frequency ⇨ 9Hz
* Sampling Frequency ⇨ 100Hz

###### Code
```  
int Fs = 100; //Sampling Frequency in Hz  
int order = 4; //order of the filter  
int cutOff = 9; //Cut-off Frequency  
Butterworth flt = new Butterworth(signal, Fs); //signal is of type double[]  
double[] result = flt.low_pass_filter(order, cutOff); //get the result after filtering  
```  

#### High-Pass Filter

The parameters for this filter are as follows:
* Order ⇨ 4
* Cutoff Frequency ⇨ 29Hz
* Sampling Frequency ⇨ 100Hz

###### Code
```  
int Fs = 100; //Sampling Frequency in Hz  
int order = 4; //order of the filter  
int cutOff = 29; //Cut-off Frequency  
Butterworth flt = new Butterworth(signal, Fs); //signal is of type double[]  
double[] result = flt.high_pass_filter(order, cutOff); //get the result after filtering  
```  

#### Band-Pass Filter

The parameters for this filter are as follows:
* Order ⇨ 4
* Lower Cutoff Frequency ⇨ 12Hz
* Upper Cutoff Frequency ⇨ 18Hz
* Sampling Frequency ⇨ 100Hz

###### Code
```  
int Fs = 100; //Sampling Frequency in Hz  
int order = 4; //order of the filter  
int lowCutOff = 12; //Lower Cut-off Frequency  
int highCutOff = 18; //Higher Cut-off Frequency  
Butterworth flt = new Butterworth(signal, Fs); //signal is of type double[]  
double[] result = flt.band_pass_filter(order, lowCutOff, highCutOff); //get the result after filtering  
```  

#### Band-Stop Filter

The parameters for this filter are as follows:
* Order ⇨ 4
* Lower Cutoff Frequency ⇨ 7Hz
* Upper Cutoff Frequency ⇨ 28Hz
* Sampling Frequency ⇨ 100Hz

###### Code
```  
int Fs = 100; //Sampling Frequency in Hz  
int order = 4; //order of the filter  
int lowCutOff = 7; //Lower Cut-off Frequency  
int highCutOff = 28; //Higher Cut-off Frequency  
Butterworth flt = new Butterworth(signal, Fs); //signal is of type double[]  
double[] result = flt.band_stop_filter(order, lowCutOff, highCutOff); //get the result after filtering  
``` 



## Chebyshev Filter Type I

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/filters/chebyshev1/cheby1.png|alt=cheby1]]

#### Low-Pass Filter

The parameters for this filter are as follows:
* Order ⇨ 4
* Cutoff Frequency ⇨ 9Hz
* Sampling Frequency ⇨ 100Hz

###### Code
```  
int filterType = 1; //Can be 1 (for type 1) or 2 (for type 2)
double rippleFactor = 1; //maximum ripple allowed below unity gain 
int Fs = 100; //Sampling Frequency in Hz  
int order = 4; //order of the filter  
int cutOff = 9; //Cut-off Frequency  
Chebyshev flt = new Chebyshev(signal, Fs, filterType); //signal is of type double[]  
double[] result = flt.low_pass_filter(order, cutOff, rippleFactor); //get the result after filtering  
```  

#### High-Pass Filter

The parameters for this filter are as follows:
* Order ⇨ 4
* Cutoff Frequency ⇨ 29Hz
* Sampling Frequency ⇨ 100Hz

###### Code
```  
int filterType = 1; //Can be 1 (for type 1) or 2 (for type 2)
double rippleFactor = 1; //maximum ripple allowed below unity gain 
int Fs = 100; //Sampling Frequency in Hz  
int order = 4; //order of the filter  
int cutOff = 29; //Cut-off Frequency  
Chebyshev flt = new Chebyshev(signal, Fs, filterType); //signal is of type double[]  
double[] result = flt.high_pass_filter(order, cutOff, rippleFactor); //get the result after filtering  
```    

#### Band-Pass Filter

The parameters for this filter are as follows:
* Order ⇨ 4
* Lower Cutoff Frequency ⇨ 12Hz
* Upper Cutoff Frequency ⇨ 18Hz
* Sampling Frequency ⇨ 100Hz

###### Code
```  
int filterType = 1; //Can be 1 (for type 1) or 2 (for type 2)
double rippleFactor = 1; //maximum ripple allowed below unity gain 
int Fs = 100; //Sampling Frequency in Hz  
int order = 4; //order of the filter  
int lowCutOff = 12; //Lower Cut-off Frequency  
int highCutOff = 18; //Higher Cut-off Frequency  
Chebyshev flt = new Chebyshev(signal, Fs, filterType); //signal is of type double[]  
double[] result = flt.band_pass_filter(order, lowCutOff, highCutOff, rippleFactor); //get the result after filtering
```  

#### Band-Stop Filter

The parameters for this filter are as follows:
* Order ⇨ 4
* Lower Cutoff Frequency ⇨ 7Hz
* Upper Cutoff Frequency ⇨ 28Hz
* Sampling Frequency ⇨ 100Hz

###### Code
```  
int filterType = 1; //Can be 1 (for type 1) or 2 (for type 2)
double rippleFactor = 1; //maximum ripple allowed below unity gain 
int Fs = 100; //Sampling Frequency in Hz  
int order = 4; //order of the filter  
int lowCutOff = 7; //Lower Cut-off Frequency  
int highCutOff = 28; //Higher Cut-off Frequency  
Chebyshev flt = new Chebyshev(signal, Fs, filterType); //signal is of type double[]  
double[] result = flt.band_stop_filter(order, lowCutOff, highCutOff, rippleFactor); //get the result after filtering  
```



## Chebyshev Filter Type II

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/filters/chebyshev2/cheby2.png|alt=cheby2]]

#### Low-Pass Filter

The parameters for this filter are as follows:
* Order ⇨ 4
* Cutoff Frequency ⇨ 9Hz
* Sampling Frequency ⇨ 100Hz

###### Code
```  
int filterType = 2; //Can be 1 (for type 1) or 2 (for type 2)
double rippleFactor = 1; //maximum ripple allowed below unity gain 
int Fs = 100; //Sampling Frequency in Hz  
int order = 4; //order of the filter  
int cutOff = 9; //Cut-off Frequency  
Chebyshev flt = new Chebyshev(signal, Fs, filterType); //signal is of type double[]  
double[] result = flt.low_pass_filter(order, cutOff, rippleFactor); //get the result after filtering  
```  

#### High-Pass Filter

The parameters for this filter are as follows:
* Order ⇨ 4
* Cutoff Frequency ⇨ 29Hz
* Sampling Frequency ⇨ 100Hz

###### Code
```  
int filterType = 2; //Can be 1 (for type 1) or 2 (for type 2)
double rippleFactor = 1; //maximum ripple allowed below unity gain 
int Fs = 100; //Sampling Frequency in Hz  
int order = 4; //order of the filter  
int cutOff = 29; //Cut-off Frequency  
Chebyshev flt = new Chebyshev(signal, Fs, filterType); //signal is of type double[]  
double[] result = flt.high_pass_filter(order, cutOff, rippleFactor); //get the result after filtering  
```    

#### Band-Pass Filter

The parameters for this filter are as follows:
* Order ⇨ 4
* Lower Cutoff Frequency ⇨ 12Hz
* Upper Cutoff Frequency ⇨ 18Hz
* Sampling Frequency ⇨ 100Hz

###### Code
```  
int filterType = 2; //Can be 1 (for type 1) or 2 (for type 2)
double rippleFactor = 1; //maximum ripple allowed below unity gain 
int Fs = 100; //Sampling Frequency in Hz  
int order = 4; //order of the filter  
int lowCutOff = 12; //Lower Cut-off Frequency  
int highCutOff = 18; //Higher Cut-off Frequency  
Chebyshev flt = new Chebyshev(signal, Fs, filterType); //signal is of type double[]  
double[] result = flt.band_pass_filter(order, lowCutOff, highCutOff, rippleFactor); //get the result after filtering
```  

#### Band-Stop Filter

The parameters for this filter are as follows:
* Order ⇨ 4
* Lower Cutoff Frequency ⇨ 7Hz
* Upper Cutoff Frequency ⇨ 28Hz
* Sampling Frequency ⇨ 100Hz

###### Code
```  
int filterType = 2; //Can be 1 (for type 1) or 2 (for type 2)
double rippleFactor = 1; //maximum ripple allowed below unity gain 
int Fs = 100; //Sampling Frequency in Hz  
int order = 4; //order of the filter  
int lowCutOff = 7; //Lower Cut-off Frequency  
int highCutOff = 28; //Higher Cut-off Frequency  
Chebyshev flt = new Chebyshev(signal, Fs, filterType); //signal is of type double[]  
double[] result = flt.band_stop_filter(order, lowCutOff, highCutOff, rippleFactor); //get the result after filtering  
```



## Bessel Filter

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/filters/bessel/bessel.png|alt=bessel]]

#### Low-Pass Filter

The parameters for this filter are as follows:
* Order ⇨ 4
* Cutoff Frequency ⇨ 9Hz
* Sampling Frequency ⇨ 100Hz

###### Code
```  
int Fs = 100; //Sampling Frequency in Hz  
int order = 4; //order of the filter  
int cutOff = 9; //Cut-off Frequency  
Bessel flt = new Bessel(signal, Fs); //signal is of type double[]  
double[] result = flt.low_pass_filter(order, cutOff); //get the result after filtering
```  

#### High-Pass Filter

The parameters for this filter are as follows:
* Order ⇨ 4
* Cutoff Frequency ⇨ 29Hz
* Sampling Frequency ⇨ 100Hz

###### Code
```  
int Fs = 100; //Sampling Frequency in Hz  
int order = 4; //order of the filter  
int cutOff = 29; //Cut-off Frequency  
Bessel flt = new Bessel(signal, Fs); //signal is of type double[]  
double[] result = flt.high_pass_filter(order, cutOff); //get the result after filtering  
```  

#### Band-Pass Filter

The parameters for this filter are as follows:
* Order ⇨ 4
* Lower Cutoff Frequency ⇨ 12Hz
* Upper Cutoff Frequency ⇨ 18Hz
* Sampling Frequency ⇨ 100Hz

###### Code
```  
int Fs = 100; //Sampling Frequency in Hz  
int order = 4; //order of the filter  
int lowCutOff = 12; //Lower Cut-off Frequency  
int highCutOff = 18; //Higher Cut-off Frequency  
Bessel flt = new Bessel(signal, Fs); //signal is of type double[]  
double[] result = flt.band_pass_filter(order, lowCutOff, highCutOff); //get the result after filtering  
```  

#### Band-Stop Filter

The parameters for this filter are as follows:
* Order ⇨ 4
* Lower Cutoff Frequency ⇨ 7Hz
* Upper Cutoff Frequency ⇨ 28Hz
* Sampling Frequency ⇨ 100Hz

###### Code
```  
int Fs = 100; //Sampling Frequency in Hz  
int order = 4; //order of the filter  
int lowCutOff = 7; //Lower Cut-off Frequency  
int highCutOff = 28; //Higher Cut-off Frequency  
Bessel flt = new Bessel(signal, Fs); //signal is of type double[]  
double[] result = flt.band_stop_filter(order, lowCutOff, highCutOff); //get the result after filtering  
```  