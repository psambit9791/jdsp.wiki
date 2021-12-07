###### The examples provided here use a sinusoid signal mixed with Gaussian noise.


## Normalised Sign-Sign Least Mean Squares Adaptive Filter

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/filters/adaptive/NSSLMS.png|alt=nsslms]]

The parameters for this filter are as follows:
* Learning Rate (mu) ⇨ 0.25 [The learning rate to determine how fast the adaptive filter updates the filter weights]
* Length ⇨ 20 [Number of taps in the filter]

###### Code
```  
double mu = 1.0;
int length = 20;

NSSLMS filt1 = new NSSLMS(mu, length, SSLMS.WeightsFillMethod.ZEROS); // Initialising weights to zero
filt1.filter(desired, signal); // Weights are adapted so that the input signal can be modified to the desired signal
```  