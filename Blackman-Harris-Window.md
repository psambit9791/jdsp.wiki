[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/windows/blackmanharris.png|alt=blackmanharris]]

Symmetricity parameter is a boolean with the following effect:
  - ***TRUE*** : generates a symmetric window, for use in filter design
  - ***FALSE*** : generates a periodic window, for use in spectral analysis

The parameters for this window are as follows:
* Window Length ⇨ 51

###### Code
```  
int len = 51;

BlackmanHarris w1 = new BlackmanHarris(len); // For symmetric
double[] out = w1.getWindow();

BlackmanHarris w2 = new BlackmanHarris(len, false); // For asymmetric
double[] out = w2.getWindow();
```  