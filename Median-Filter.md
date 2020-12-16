###### The examples provided here use a randomly generated signal.


## Median Filter

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/filters/median/median.png|alt=median]]

The parameters for this filter are as follows:
* Window Size ⇨ 7

###### Code
```  
int windowSize = 7; //can be anything less than length of signal  
MedianFilter mf = new MedianFilter(signal, windowSize); //signal is of type double[]  
double[] out = mf.filter(); //get the result after filtering  
```  