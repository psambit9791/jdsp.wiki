[[https://github.com/psambit9791/jdsp/blob/master/res/wiki/windows/bartlett.png|alt=bartlett]]

Symmetricity parameter is a boolean with the following effect:
  - ***TRUE*** : generates a symmetric window, for use in filter design
  - ***FALSE*** : generates a periodic window, for use in spectral analysis

The parameters for this window are as follows:
* Window Length ⇨ 51

###### Code
```  
int len = 51;

Bartlett w1 = new Bartlett(len); // For symmetric
double[] out = w1.getWindow();

Bartlett w2 = new Bartlett(len, false); // For asymmetric
double[] out = w2.getWindow();
```  