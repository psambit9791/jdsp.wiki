### Linspace

###### Code
```
int start = 2;
int stop = 3;
int samples = 5;
boolean includeEnd = true;
double[] out1 = UtilMethods.linspace(start, stop, samples, includeEnd);
```

###### Output: [2.0, 2.25, 2.50, 2.75, 3.0]
<br/>

### Linspace with Repeated Elements

###### Code
```
int start = 2;
int stop = 3;
int samples = 5;
int repeats = 2;
double[] out = UtilMethods.linspace(start, stop, samples, repeats);
```

###### Output: [2.0, 2.25, 2.50, 2.75, 3.0, 2.0, 2.25, 2.50, 2.75, 3.0]
<br/>

### Arange

###### Code
```
double start = 3.0; //Can be int
double stop = 9.0; //Can be int
double step = 0.5; //Can be int
double[] out = UtilMethods.arange(start, stop, step);
```

###### Output: [3.0, 3.5, 4.0, 4.5, 5.0, 5.5, 6.0, 6.5, 7.0, 7.5, 8.0, 8.5]
<br/>

### Reverse Array

###### Code
```
double[] arr = {1.0, 2.0, 3.0, 4.0, 5.0, 6.0}; //Can be int[]
double[] out = UtilMethods.reverse(arr);
```

###### Output: [6.0, 5.0, 4.0, 3.0, 2.0, 1.0]
<br/>

### Concatenate Arrays

###### Code
```
double[] arr1 = {1.0, 2.0}; //Can be int[]
double[] arr2 = {3.0, 4.0, 5.0, 6.0}; //Can be int[]

double[] out = UtilMethods.concatenateArray(arr1, arr2);
```

###### Output: [1.0, 2.0, 3.0, 4.0, 5.0, 6.0]
<br/>

### Split Arrays By Index

###### Code
```
double[] signal = {1.0, 2.0, 3.0, 4.0, 5.0, 6.0}; //Can be int[]
int start = 2;
int stop = 4;
double[] out = UtilMethods.splitByIndex(signal, start, stop);
```

###### Output: [3.0, 4.0]
<br/>

### Pseudo-Inverse of 2-D Matrix

###### Code
```
double[][] matrix = {{1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, {7.0, 8.0, 9.0}};
double[][] out = UtilMethods.pseudoInverse(matrix);
```

###### Output: 
![\begin{bmatrix} -0.639 & -0.167 & 0.306\\ -0.056 & 0.000 & 0.056\\ 0.528 & 0.167 & -0.194 \end{bmatrix}](https://render.githubusercontent.com/render/math?math=%5Cbegin%7Bbmatrix%7D%20-0.639%20%26%20-0.167%20%26%200.306%5C%5C%20-0.056%20%26%200.000%20%26%200.056%5C%5C%200.528%20%26%200.167%20%26%20-0.194%20%5Cend%7Bbmatrix%7D)

<br/>

### Padding Array

Works in 5 modes:
1. Reflect
2. Constant
3. Nearest
4. Mirror
5. Wrap

###### Code
```
double[] signal = {2, 8, 0, 4, 1, 9, 9, 0};
double[] reflect = UtilMethods.padSignal(signal, "reflect");
double[] constant = UtilMethods.padSignal(signal, "constant");
double[] nearest = UtilMethods.padSignal(signal, "nearest");
double[] mirror = UtilMethods.padSignal(signal, "mirror");
double[] wrap = UtilMethods.padSignal(signal, "wrap");
```

###### Output:
###### reflect: [0, 9, 9, 1, 4, 0, 8, 2, 2, 8, 0, 4, 1, 9, 9, 0, 0, 9, 9, 1, 4, 0, 8, 2]
###### constant: [0, 0, 0, 0, 0, 0, 0, 0, 2, 8, 0, 4, 1, 9, 9, 0, 0, 0, 0, 0, 0, 0, 0, 0]
###### nearest: [2, 2, 2, 2, 2, 2, 2, 2, 2, 8, 0, 4, 1, 9, 9, 0, 0, 0, 0, 0, 0, 0, 0, 0]
###### mirror: [9, 0, 9, 9, 1, 4, 0, 8, 2, 8, 0, 4, 1, 9, 9, 0, 9, 9, 1, 4, 0, 8, 2, 8]
###### wrap: [2, 8, 0, 4, 1, 9, 9, 0, 2, 8, 0, 4, 1, 9, 9, 0, 2, 8, 0, 4, 1, 9, 9, 0]
<br/>

### Diff 
_Calculates the deltas between elements in an array._

###### Code
```
double[] seq = {1, 2, 3, 4, 6, -4};
double[] out = UtilMethods.diff(seq);
```

###### Output: [1, 1, 1, 2, -10]
<br/>

### Unwrap 
_(by changing deltas between values to 2*pi complement)_

###### Code
```
double[] seq = {0.0 , 0.78539816, 1.57079633, 5.49778714, 6.28318531};
double[] out = UtilMethods.unwrap(seq);
```

###### Output: [0.0,  0.785,  1.571, -0.785,  0.0]
<br/>

### Round 
Helps in rounding a number to n<sup>th</sup> decimal place.

###### Code
```
double val = 123.45667;
double out = UtilMethods.round(val, 1);
```

###### Output: 123.5
<br/>


### Python version of modulo

###### Code
```
double divisor = -2;
double dividend = 4;
double out = UtilMethods.modulo(divisor, dividend);
```

###### Output: 2
<br/>


### Rescale
Scales the input array between the new limits provided in the arguments

###### Code
```
double[] arr1 = {12, 14, 15, 15, 16};
double[] out1 = UtilMethods.rescale(arr1, 10, 20);
```

###### Output: [10, 15, 17.5, 17.5, 20]
<br/>


### Standardize
Standardizes the input array between the range 0 and 1

###### Code
```
double[] arr1 = {12, 14, 15, 15, 16};
double[] out1 = UtilMethods.standardize(arr1);
```

###### Output: [0, 0.5, 0.75, 0.75, 1]
<br/>


### Normalize
Normalizes the input array with the mean and standard deviation

###### Code
```
double[] arr1 = {12, 14, 15, 15, 16};
double[] out1 = UtilMethods.normalize(arr1);
```

###### Output: [-1.583, -0.264, 0.396, 0.396, 1.055]
<br/>


### Zero-Center
Zero-Centres the input array

###### Code
```
double[] arr1 = {12, 14, 15, 15, 16};
double[] out1 = UtilMethods.zeroCenter(arr1);
```

###### Output: [-2.4, -0.4, 0.6, 0.6, 1.6]
<br/>


### Almost Equals
Check if 2 double[] arrays are almost equals

###### Code
```
double[] test1 = {1.23320, 1.23321};
double[] test2 = {1.23310, 1.23320};
boolean test = UtilMethods.almostEquals(test1[0], test1[1], 0.0001);
```

###### Output: True
<br/>


### Convert To Primitive
Converts ArrayList in <Double> or <Integer> to double[] or int[] respectively

###### Code
```
ArrayList<Integer> integers = new ArrayList<Integer>(Arrays.asList(1, 2, 3, 4, 5));double[] test2 = {1.23310, 1.23320};
ArrayList<Double> numbers = new ArrayList<Double>(Arrays.asList(1.1, 2.22, 3.3, 4.4, 5.55));

int[] out1 = UtilMethods.convertToPrimitiveInt(integers);
double[] out2 = UtilMethods.convertToPrimitiveDouble(numbers);
```

###### Output: 
[1, 2, 3, 4, 5]
[1.1, 2.22, 3.3, 4.4, 5.55]
<br/>


### Convert To Primitive
Converts ArrayList in <Double> or <Integer> to double[] or int[] respectively

###### Code
```
ArrayList<Integer> integers = new ArrayList<Integer>(Arrays.asList(1, 2, 3, 4, 5));double[] test2 = {1.23310, 1.23320};
ArrayList<Double> numbers = new ArrayList<Double>(Arrays.asList(1.1, 2.22, 3.3, 4.4, 5.55));

int[] out1 = UtilMethods.convertToPrimitiveInt(integers);
double[] out2 = UtilMethods.convertToPrimitiveDouble(numbers);
```

###### Output: 
[1, 2, 3, 4, 5]
[1.1, 2.22, 3.3, 4.4, 5.55]
<br/>


### Argument Operations
Provides functions like argmin(), argmax() and argsort().

###### Code
```
double[] arr = {1, 2, 5, 3, 4, 6, 1, 6};
int min1 = UtilMethods.argmin(arr, false); //Returns the last occurrence index if more than 1 min value
int min2 = UtilMethods.argmin(arr, true); //Returns the first occurrence index if more than 1 min value
int max1 = UtilMethods.argmin(arr, false); //Returns the last occurrence index if more than 1 max value
int max2 = UtilMethods.argmin(arr, true); //Returns the first occurrence index if more than 1 max value

double[] test1 = {1.23, 4.55, -1.33, 2.45, 6.78, 1.29};
int[] sortedIndices = UtilMethods.argsort(test1, true)
```

###### Output: 
Min Indices: 0, 6
Max Indices: 5, 7
sortedIndices: [2, 0, 5, 3, 1, 4]
<br/>


### ECG Signal
Returns an electrocardiogram as an example for a 1-D signal.

###### Code
```
double[] data = UtilMethods.electrocardiogram();
```