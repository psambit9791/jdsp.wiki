[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/windows/flattop.png|alt=flattop]]

Symmetricity parameter is a boolean with the following effect:
  - ***TRUE*** : generates a symmetric window, for use in filter design
  - ***FALSE*** : generates a periodic window, for use in spectral analysis

The parameters for this window are as follows:
* Window Length ⇨ 51

###### Code
```  
int len = 51;

FlatTop w1 = new FlatTop(len); // For symmetric
double[] out = w1.getWindow();

FlatTop w2 = new FlatTop(len, false); // For asymmetric
double[] out = w2.getWindow();
```  