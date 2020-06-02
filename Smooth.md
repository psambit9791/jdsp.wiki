Smooth uses convolution with a specified kernel to smooth the input signal. It works in 2 modes:
1. _Rectangular_: This is a uniform kernel. Eg: For size 5, kernel = ![$\frac{\[1, 1, 1, 1, 1\]}{size}$](https://render.githubusercontent.com/render/math?math=%24%5Cfrac%7B%5B1%2C%201%2C%201%2C%201%2C%201%5D%7D%7Bsize%7D%24)
2. _Triangular_: This is a weighted kernel. Eg: For size 5, kernel = ![$\frac{\[1, 2, 3, 2, 1\]}{size}$](https://render.githubusercontent.com/render/math?math=%24%5Cfrac%7B%5B1%2C%202%2C%203%2C%202%2C%201%5D%7D%7Bsize%7D%24)

<br/>

###### The examples provided here use this signal: 
![\sin(4\pi t) + \sin(60\pi t)](https://render.githubusercontent.com/render/math?math=%5Csin(4%5Cpi%20t)%20%2B%20%5Csin(60%5Cpi%20t))

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/signal/smooth/smooth.png|alt=smooth]]


#### Rectangular

The parameters for this filter are as follows:
* Mode of Operation ⇨ "rectangular"
* Kernel Size ⇨ 11

###### Code
```
String mode = "rectangular";
int wsize = 11;
Smooth s1 = new Smooth(this.signal, 11, mode);
double[] out = s1.smoothSignal();
```  

#### Triangular

The parameters for this filter are as follows:
* Mode of Operation ⇨ "triangular"
* Kernel Size ⇨ 11

###### Code
```
String mode = "triangular";
int wsize = 11;
Smooth s1 = new Smooth(this.signal, 11, mode);
double[] out = s1.smoothSignal();
```  