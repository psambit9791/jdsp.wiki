![Logo](https://github.com/psambit9791/jdsp/blob/master/res/img/JDSP-Logo-Inverted.png#gh-dark-mode-only)

This Wiki provides a guideline on using the different tools available in the library and also, focuses on specific use cases where such tools might be required. This library was created because of the challenges faced while working on Android apps. I realised that, receiving data from external devices on the phone was not enough and it was often important (specially devices which are not always guaranteed to be connected to the internet) to process the incoming signals on the phone itself. This library makes signal processing on edge devices easier.

<br/><br/>

#### The Wiki has five primary sections:
1. **Filter** ⇨ Expands on frequency-based filters and kernel-based  filters
2. **Transform** ⇨ Expands on transforms like Fourier and Hilbert
3. **Signal** ⇨ Expands on different processes on the signal like smoothing, detrending etc.
3. **Peak Detection** ⇨ Functions to detect peaks and spikes and filter them using properties
3. **Windowing** ⇨ Provides different kinds of window functions like Hamming, Hanning etc.

#### Five other sections are also included which are miscellaneous utilities:
1. **Utility** ⇨ Provides methods like *arange()*, *linspace()*, *concatenate()*, *split()* etc
2. **Polynomial** ⇨ Provides methods like *polyfit()*, *polyval()* etc for operating on polynomail functions
3. **Random** ⇨ Provides methods to generate random numbers via a seed as 1D, 2D and 3D matrices
4. **Plotting** ⇨ Provides a tool to plot signals against time using a line plot
5. **IO** ⇨ Expands on input and output of different types of files


<br/><br/>

### Table of Contents

- Filters
  + IIR Filters
    + [Butterworth Filter](https://github.com/psambit9791/jdsp/wiki/Butterworth-Filter)
    + [Chebyshev Filter](https://github.com/psambit9791/jdsp/wiki/Chebyshev-Filter)
    + [Bessel Filter](https://github.com/psambit9791/jdsp/wiki/Bessel-Filter)
  + FIR Filters
    + [Windowed FIR Filter](https://github.com/psambit9791/jdsp/wiki/Windowed-FIR-Filter)
    + [Windowed FIR Filter with Gain](https://github.com/psambit9791/jdsp/wiki/Windowed-FIR-Filter-with-Gain)
    + [Least-Squares Optimised FIR Filter](https://github.com/psambit9791/jdsp/wiki/Least-Squares-Optimised-FIR-Filter)
  + Kernel-Based Filter
    + [Median Filter](https://github.com/psambit9791/jdsp/wiki/Median-Filter)
    + [Savitzky-Golay Filter](https://github.com/psambit9791/jdsp/wiki/Savitzky-Golay-Filter)
    + [Wiener Filter](https://github.com/psambit9791/jdsp/wiki/Wiener-Filter)
  + Adaptive Filters
    + [Affine Projection](https://github.com/psambit9791/jdsp/wiki/Affine-Projection-Adaptive-Filter)
    + [Generalised Normalised Gradient Descent](https://github.com/psambit9791/jdsp/wiki/Generalised-Normalised-Gradient-Descent-Adaptive-Filter)
    + [Least Mean Squares](https://github.com/psambit9791/jdsp/wiki/Least-Mean-Squares-Adaptive-Filter)
    + [Normalised Least Mean Squares](https://github.com/psambit9791/jdsp/wiki/Normalised-Least-Mean-Squares-Adaptive-Filter)
    + [Reduced Least Squares](https://github.com/psambit9791/jdsp/wiki/Reduced-Least-Squares-Adaptive-Filter)
    + [Sign-Sign Least Mean Squares](https://github.com/psambit9791/jdsp/wiki/Sign-Sign-Least-Mean-Squares-Adaptive-Filter)
    + [Normalised Sign-Sign Least Mean Squares](https://github.com/psambit9791/jdsp/wiki/Normalised-Sign-Sign-Least-Mean-Squares-Adaptive-Filter)
- Signals
  + [Detrend](https://github.com/psambit9791/jdsp/wiki/Detrend)  
  + [Smooth](https://github.com/psambit9791/jdsp/wiki/Smooth)
  + [Decimate](https://github.com/psambit9791/jdsp/wiki/Decimate)
  + [Resample](https://github.com/psambit9791/jdsp/wiki/Resample)
  + [Convolution/Cross-Correlation](https://github.com/psambit9791/jdsp/wiki/Convolution-&-Cross-Correlation)
  + [Deconvolution](https://github.com/psambit9791/jdsp/wiki/Deconvolution)
  + [Generate](https://github.com/psambit9791/jdsp/wiki/Generate)
- Peak Detection
  + [Peak & Trough Detection and Filtering](https://github.com/psambit9791/jdsp/wiki/Peak-&-Trough-Detection-and-Filtering)
  + [Spike Detection and Filtering](https://github.com/psambit9791/jdsp/wiki/Spike-Detection-and-Filtering)
- Transformations
  - [Fourier Transforms](https://github.com/psambit9791/jdsp/wiki/Fourier-Transforms)
  - [Sine Transforms](https://github.com/psambit9791/jdsp/wiki/Sine-Transforms)
  - [Cosine Transforms](https://github.com/psambit9791/jdsp/wiki/Cosine-Transforms)
  - [Short-Time Fourier Transforms](https://github.com/psambit9791/jdsp/wiki/Short-Time-Fourier-Transforms)
  - [Continuous Wavelet Transforms](https://github.com/psambit9791/jdsp/wiki/Continuous-Wavelet-Transforms)
  - [Hilbert Transform](https://github.com/psambit9791/jdsp/wiki/Hilbert-Transform)
  - [Principal Component Analysis](https://github.com/psambit9791/jdsp/wiki/Principal-Component-Analysis)
  - [Independent Component Analysis](https://github.com/psambit9791/jdsp/wiki/Independent-Component-Analysis)
- Speech
  - [Silence](https://github.com/psambit9791/jdsp/wiki/Silence)
- Windowing
  + [Boxcar](https://github.com/psambit9791/jdsp/wiki/Boxcar-Window)
  + [General Cosine](https://github.com/psambit9791/jdsp/wiki/General-Cosine-Window)
  + [Hamming](https://github.com/psambit9791/jdsp/wiki/Hamming-Window)
  + [Hanning](https://github.com/psambit9791/jdsp/wiki/Hanning-Window)
  + [Blackman](https://github.com/psambit9791/jdsp/wiki/Blackman-Window)
  + [Blackman-Harris](https://github.com/psambit9791/jdsp/wiki/Blackman-Harris-Window)
  + [Poisson](https://github.com/psambit9791/jdsp/wiki/Poisson-Window)
  + [Gaussian](https://github.com/psambit9791/jdsp/wiki/Gaussian-Window)
  + [Flat Top](https://github.com/psambit9791/jdsp/wiki/Flat-Top-Window)
  + [Nuttall](https://github.com/psambit9791/jdsp/wiki/Nuttall-Window)
  + [Triangular](https://github.com/psambit9791/jdsp/wiki/Triangular-Window)
  + [Tukey](https://github.com/psambit9791/jdsp/wiki/Tukey-Window)
  + [Bartlett](https://github.com/psambit9791/jdsp/wiki/Bartlett-Window)
  + [Bartlett-Hann](https://github.com/psambit9791/jdsp/wiki/Bartlett-Hann-Window)
  + [Bohman](https://github.com/psambit9791/jdsp/wiki/Bohman-Window)
  + [Kaiser](https://github.com/psambit9791/jdsp/wiki/Kaiser-Window)
- Splines
  + [Akima Spline](https://github.com/psambit9791/jdsp/wiki/Akima-Spline)
  + [B Spline](https://github.com/psambit9791/jdsp/wiki/B-Spline)
  + [Quadratic Spline](https://github.com/psambit9791/jdsp/wiki/Quadratic-Spline)
  + [Cubic Spline](https://github.com/psambit9791/jdsp/wiki/Cubic-Spline)
- IO
  + [WAV File](https://github.com/psambit9791/jdsp/wiki/WAV-File-IO)
  + [CSV File](https://github.com/psambit9791/jdsp/wiki/CSV-File-IO)
- [Utilities](https://github.com/psambit9791/jdsp/wiki/Utilities)
- [Polynomial](https://github.com/psambit9791/jdsp/wiki/Polynomial)
- [Random](https://github.com/psambit9791/jdsp/wiki/Random)
- [Plotting](https://github.com/psambit9791/jdsp/wiki/Plotting)