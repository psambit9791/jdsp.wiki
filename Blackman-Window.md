[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/windows/blackman.png|alt=blackman]]

Symmetricity parameter is a boolean with the following effect:
  - ***TRUE*** : generates a symmetric window, for use in filter design
  - ***FALSE*** : generates a periodic window, for use in spectral analysis

The parameters for this window are as follows:
* Window Length ⇨ 51

###### Code
```  
int len = 51;

Blackman w1 = new Blackman(len); // For symmetric
double[] out = w1.getWindow();

Blackman w2 = new Blackman(len, false); // For asymmetric
double[] out = w2.getWindow();
```  