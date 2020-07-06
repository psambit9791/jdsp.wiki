At present, the library supports only Line Plots. Next version aims to include Scatter plot as well.

### Initialising a Plot

This step basically creates a LinePlot object and initialises an empty chart with the parameters provided.

##### Parameters (all parameters are optional)
1. title: Title of the Plot
2. x_axis: Title on the X-axis
3. y_axis: Title on the Y-axis
4. width: Width of the plot
5. Height: Height of the plot

###### Code
```
Plotting fig = new Plotting(600, 500, "Sample Figure", "Time", "Signal");
fig.initialise_plot();
```

<br/>

### Adding Signals to the Plot

###### Parameters
1. name: Name of the Signal used in the Legend
2. x: Array to be plotted on the X-axis (optional)
3. y: Array to be plotted on the Y-axis
4. marker: Whether markers are to be plotted on the chart

###### Code
```
double[] signal1 = {2.0, 4.0, 2.0, 3.0, 1.0};
double[] signal2 = {3.4, 6.7, 2.2, 1.6, 3.6};
double[] time = {0.0, 1.0, 2.0, 3.0, 4.0};

fig.add_signal("Signal 1", time, signal1, true);
fig.add_signal("Signal 2", time, signal2, true);
```

<br/>

### Adding Points to the Plot

###### Parameters
1. name: Name of the Signal used in the Legend
2. x: Array to be plotted on the X-axis (optional)
3. y: Array to be plotted on the Y-axis
4. marker: Marker to be used. Can be 'x', 'o', '+', '#', '^'.

###### Code
```
final double[] points1 = {3.4, 6.7, 2.2, 1.6, 3.6};
final double[] points2 = {1.6, 2.0, 5.3, -1.3, 2.2};

fig.add_points("Points 1", time, points1, 'x');
fig.add_points("Points 2", time, points2);
```

<br/>

### Displaying and Saving the Plot

The image is saved as a PNG image.

###### Parameters
1. name: Filename to be saved as (extension not required)

###### Code
```
String outputFileName = "signal";
// To plot on a window
fig.plot();
// TO save as an image
fig.save_as_png(outputFileName);
```

### OUTPUT:

[[https://github.com/psambit9791/jDSP/blob/master/res/wiki/signal.png|alt=plotting]]