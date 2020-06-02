The **Generate** class helps to generate waveforms for certain periodic functions. As of now, the class supports generating the following functions:
1. Sine Wave
2. Cosine Wave
3. Square Wave

All the signals generated here have a **sampling frequency** of **100Hz** and **signal frequency** of **10Hz**.

#### Sine Wave
[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/signal/generate/sine.png|alt=sine]]

###### Code
```
int Fs = 100;
Generate gp = new Generate(Fs);
int f1 = 10;
double[] out = gp.generateSineWave(f1);
```


#### Cosine Wave
[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/signal/generate/cosine.png|alt=cosine]]

###### Code
```
int Fs = 100;
Generate gp = new Generate(Fs);
int f1 = 10;
double[] out = gp.generateCosineWave(f1);
```

#### Square Wave
[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/signal/generate/square.png|alt=square]]

###### Code
```
int Fs = 100;
Generate gp = new Generate(Fs);
int f1 = 10;
double[] out = gp.generateSquareWave(f1);
```