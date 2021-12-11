# Welcome to the JDSP wiki!

[[https://github.com/psambit9791/jDSP/blob/master/res/img/jDSP-Logo.png|alt=jdsp]]

This Wiki provides a guideline on using the different tools available in the library and also, focuses on specific use cases where such tools might be required. This library was created because while working on many Android apps, I realised that, receiving data from external devices on the phone was not enough and it was often important (specially devices which are not always guaranteed to be connected to the internet) to process the incoming signals on the phone itself.

<br/><br/>

#### The Wiki has five primary sections:
1. **Filter** ⇨ Expands on frequency-based filters and kernel-based  filters
2. **Transform** ⇨ Expands on transforms like Fourier and Hilbert
3. **Signal** ⇨ Expands on different processes on the signal like smoothing, detrending etc.
3. **Peak Detection** ⇨ Functions to detect peaks and spikes and filter them using properties
3. **Windowing** ⇨ Provides different kinds of window functions like Hamming, Hanning etc.

#### Three other sections are also included which are miscellaneous utilities:
1. **Utility** ⇨ Provides methods like *arange()*, *linspace()*, *concatenate()*, *split()* etc
2. **Plotting** ⇨ Provides a tool to plot signals against time using a line plot
3. **IO** ⇨ Expands on input and output of different types of files


<br/><br/>

### Table of Contents

- Filters
  + IIR Filters
    + [Butterworth Filter](https://github.com/psambit9791/jDSP/wiki/Butterworth-Filter)
    + [Chebyshev Filter](https://github.com/psambit9791/jDSP/wiki/Chebyshev-Filter)
    + [Bessel Filter](https://github.com/psambit9791/jDSP/wiki/Bessel-Filter)
  + FIR Filters
    + [Windowed FIR Filter](https://github.com/psambit9791/jDSP/wiki/Windowed-FIR-Filter)
    + [Windowed FIR Filter with Gain](https://github.com/psambit9791/jDSP/wiki/Windowed-FIR-Filter-with-Gain)
    + [Least-Squares Optimised FIR Filter](https://github.com/psambit9791/jDSP/wiki/Least-Squares-Optimised-FIR-Filter)
  + Kernel-Based Filter
    + [Median Filter](https://github.com/psambit9791/jDSP/wiki/Median-Filter)
    + [Savitzky-Golay Filter](https://github.com/psambit9791/jDSP/wiki/Savitzky-Golay-Filter)
    + [Wiener Filter](https://github.com/psambit9791/jDSP/wiki/Wiener-Filter)
  + Adaptive Filters
    + [Affine Projection](https://github.com/psambit9791/jDSP/wiki/Affine-Projection-Adaptive-Filter)
    + [Generalised Normalised Gradient Descent](https://github.com/psambit9791/jDSP/wiki/Generalised-Normalised-Gradient-Descent-Adaptive-Filter)
    + [Least Mean Squares](https://github.com/psambit9791/jDSP/wiki/Least-Mean-Squares-Adaptive-Filter)
    + [Normalised Least Mean Squares](https://github.com/psambit9791/jDSP/wiki/Normalised-Least-Mean-Squares-Adaptive-Filter)
    + [Reduced Least Squares](https://github.com/psambit9791/jDSP/wiki/Reduced-Least-Squares-Adaptive-Filter)
    + [Sign-Sign Least Mean Squares](https://github.com/psambit9791/jDSP/wiki/Sign-Sign-Least-Mean-Squares-Adaptive-Filter)
    + [Normalised Sign-Sign Least Mean Squares](https://github.com/psambit9791/jDSP/wiki/Normalised-Sign-Sign-Least-Mean-Squares-Adaptive-Filter)
- Signals
  + [Detrend](https://github.com/psambit9791/jDSP/wiki/Detrend)  
  + [Smooth](https://github.com/psambit9791/jDSP/wiki/Smooth)
  + [Decimate](https://github.com/psambit9791/jDSP/wiki/Decimate)
  + [Resample](https://github.com/psambit9791/jDSP/wiki/Resample)
  + [Convolution/Cross-Correlation](https://github.com/psambit9791/jDSP/wiki/Convolution-&-Cross-Correlation)
  + [Deconvolution](https://github.com/psambit9791/jDSP/wiki/Deconvolution)
  + [Generate](https://github.com/psambit9791/jDSP/wiki/Generate)
- Transformations
  + [Fourier Transforms](https://github.com/psambit9791/jDSP/wiki/Fourier-Transforms) 
  + [Short-Time Fourier Transforms](https://github.com/psambit9791/jDSP/wiki/Short-Time-Fourier-Transforms)
  + [Continuous Wavelet Transforms](https://github.com/psambit9791/jDSP/wiki/Continuous-Wavelet-Transforms) 
  + [Hilbert Transform](https://github.com/psambit9791/jDSP/wiki/Hilbert-Transform)
  + [Principal Component Analysis](https://github.com/psambit9791/jDSP/wiki/Principal-Component-Analysis)
- Peak Detection
  + [Peak & Trough Detection and Filtering](https://github.com/psambit9791/jDSP/wiki/Peak-&-Trough-Detection-and-Filtering)
  + [Spike Detection and Filtering](https://github.com/psambit9791/jDSP/wiki/Spike-Detection-and-Filtering)
- Windowing
  + [Boxcar](https://github.com/psambit9791/jDSP/wiki/Boxcar-Window)
  + [General Cosine](https://github.com/psambit9791/jDSP/wiki/General-Cosine-Window)
  + [Hamming](https://github.com/psambit9791/jDSP/wiki/Hamming-Window)
  + [Hanning](https://github.com/psambit9791/jDSP/wiki/Hanning-Window)
  + [Blackman](https://github.com/psambit9791/jDSP/wiki/Blackman-Window)
  + [Blackman-Harris](https://github.com/psambit9791/jDSP/wiki/Blackman-Harris-Window)
  + [Poisson](https://github.com/psambit9791/jDSP/wiki/Poisson-Window)
  + [Gaussian](https://github.com/psambit9791/jDSP/wiki/Gaussian-Window)
  + [Flat Top](https://github.com/psambit9791/jDSP/wiki/Flat-Top-Window)
  + [Nuttall](https://github.com/psambit9791/jDSP/wiki/Nuttall-Window)
  + [Triangular](https://github.com/psambit9791/jDSP/wiki/Triangular-Window)
  + [Tukey](https://github.com/psambit9791/jDSP/wiki/Tukey-Window)
  + [Bartlett](https://github.com/psambit9791/jDSP/wiki/Bartlett-Window)
  + [Bartlett-Hann](https://github.com/psambit9791/jDSP/wiki/Bartlett-Hann-Window)
  + [Bohman](https://github.com/psambit9791/jDSP/wiki/Bohman-Window)
  + [Kaiser](https://github.com/psambit9791/jDSP/wiki/Kaiser-Window)
- Splines
  + [Akima Spline](https://github.com/psambit9791/jDSP/wiki/Akima-Spline)
  + [B Spline](https://github.com/psambit9791/jDSP/wiki/B-Spline)
  + [Quadratic Spline](https://github.com/psambit9791/jDSP/wiki/Quadratic-Spline)
  + [Cubic Spline](https://github.com/psambit9791/jDSP/wiki/Cubic-Spline)
- IO
  + [WAV File](https://github.com/psambit9791/jDSP/wiki/WAV-File-IO)
  + [CSV File](https://github.com/psambit9791/jDSP/wiki/CSV-File-IO)
- [Utilities](https://github.com/psambit9791/jDSP/wiki/Utilities)
- [Plotting](https://github.com/psambit9791/jDSP/wiki/Plotting)