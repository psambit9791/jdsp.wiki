Decimate downsamples the input signal after applying an anti-aliasing filter.


###### The examples provided here use this signal: 
![\sin(4\pi t) + \sin(60\pi t)](https://render.githubusercontent.com/render/math?math=%5Csin(4%5Cpi%20t)%20%2B%20%5Csin(60%5Cpi%20t))


#### Non-Zero Phase Shift
[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/signal/decimate/decimate_nzp.png|alt=decimate_nzp]]


The parameters for this filter are as follows:
* Down Sampling Factor ⇨ 5
* Sampling Frequency ⇨ 100

###### Code
```
int Fs = 100;
int factor = 5;
boolean zero = false;
Decimate d = new Decimate(signal, Fs, zero);
double[] out = d.decimate(factor);
```  

#### Zero Phase Shift
[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/signal/decimate/decimate_zp.png|alt=decimate_zp]]


The parameters for this filter are as follows:
* Down Sampling Factor ⇨ 5
* Sampling Frequency ⇨ 100

###### Code
```
int Fs = 100;
int factor = 5;
boolean zero = true;
Decimate d = new Decimate(signal, Fs, zero);
double[] out = d.decimate(factor);
```  