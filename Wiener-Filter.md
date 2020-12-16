###### The examples provided here use a randomly generated signal.


## Wiener Filter

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/filters/wiener/wiener.png|alt=wiener]]

The parameters for this filter are as follows:
* Window Size ⇨ 7

###### Code
```  
int windowSize = 7; //can be anything less than length of signal  
Wiener wf = new Wiener(signal, windowSize); //signal is of type double[]  
double[] out = wf.filter(); //get the result after filtering  
```  