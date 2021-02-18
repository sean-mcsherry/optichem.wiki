## The Lorentz Oscillator Model
The classical Lorentz Oscillator (LO) model describes the permittivity ![eps](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cepsilon) of a material:

<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Cepsilon%20%3D%20%5Cepsilon_%7B%5Cinfty%7D%20&plus;%20%5Comega%7B_%7Bp%7D%7D%5E%7B2%7D%5Csum_%7B1%7D%5E%7Bn%7D%5Cfrac%7Bf_%7Bs%2Cn%7D%7D%7B%28%5Comega%7B_%7B0%2Cn%7D%7D%5E%7B2%7D%20-%20%5Comega%5E%7B2%7D%29%20-%20i%5Cgamma_%7Bn%7D%5Comega%7D" />
</p>

Here, ![w_p](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Comega%7B_%7Bp%7D%7D%5E%7B2%7D) is the plasma frequency, ![f_s,n](https://latex.codecogs.com/gif.latex?%5Cinline%20f_%7Bs%7D) is the oscillator strength, ![ω_0](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Comega_%7B0%7D) is the oscillator resonant frequency, and ![gamma](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cgamma) is the oscillator dampening coefficient. In classical dispersion, the high-frequency permittivity ![e_infty](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cepsilon_%7B%5Cinfty%7D) is set to the value of 1, which helps satisfy Kramers-Kronig relations. However, since our model is used to describe the infrared spectrum, we are not capturing high-energy electronic transitions. To compensate, the value of ![e_infty](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cepsilon_%7B%5Cinfty%7D) can be greater than 1. 

In classical dispersion, the sum of oscillator strengths must equal 1. 

<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Csum_%7B1%7D%5E%7Bn%7D%20f_%7Bs%2Cn%7D%20%3D%201" />
</p>

Since our model is based on capturing the infrared and not the total EM spectrum, we relax this constraint. Alternatively, we define an effective oscillator strength ![f](https://latex.codecogs.com/gif.latex?%5Cinline%20f),  

<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?f%3D%5Cfrac%7B%5Comega%7B_%7Bp%7D%7D%5E%7B2%7Df_%7Bs%7D%7D%7B%5Comega%7B_%7B0%7D%7D%5E%7B2%7D%7D" />
</p>

that is substitued into the original LO model to give us our model formula,
<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Cepsilon%20%3D%20%5Cepsilon_%7B%5Cinfty%7D%20&plus;%20%5Csum_%7B1%7D%5E%7Bn%7D%20%5Cfrac%7Bf_%7Bn%7D%5Comega%7B_%7B0%2Cn%7D%7D%5E%7B2%7D%7D%7B%28%5Comega%7B_%7B0%2Cn%7D%7D%5E%7B2%7D%20-%5Comega%5E%7B2%7D%29-i%5Cgamma_%7Bn%7D%5Comega%7D" />
</p>

This final form highlights the three important fitting parameters for each vibrational mode ![n](https://latex.codecogs.com/gif.latex?%5Cinline%20n), namely, the resonant frequency ![w0](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cboldsymbol%7B%5Comega_%7B0%7D%7D), the effective strength ![f](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cboldsymbol%7Bf%7D), and the dampening coefficient ![gamma](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cboldsymbol%7B%5Cgamma%7D).

### Estimating the resonant frequency
In our code, the total number of vibrational modes in a spectrum is automatically set to the number of absorption peaks in the ATR spectrum. As an initial guess, the resonant frequency ![w0](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cboldsymbol%7B%5Comega_%7B0%7D%7D) of each vibrational mode is set to the position of the peak. As demonstrated in the tutorials, vibrational modes can be added, removed, or dragged to a new location.  

### Estimating the effective strength
The effective strength ![f](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cboldsymbol%7Bf%7D) of a vibrational mode can be determined by substituting ![w0](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cboldsymbol%7B%5Comega_%7B0%7D%7D) in for ![w](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Comega) in our model formula and solving for ![f](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cboldsymbol%7Bf%7D),

<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?f%20%3D%20%5Cfrac%7B%5Cepsilon%22%20%5Cgamma%7D%7B%5Comega_%7B0%7D%7D" />
</p>

Here, the value of the imaginary part of the pemittivity ![eps_imag](https://latex.codecogs.com/gif.latex?%5Cepsilon%22) is unknown. In our model, as an intitial guess, we use the height of the related absoprtion peak to esitmate ![eps_imag](https://latex.codecogs.com/gif.latex?%5Cepsilon%22) in our inital estimation of ![f](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cboldsymbol%7Bf%7D).

### Estimating the dampening coefficient
The dampening coefficient ![gamma](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cboldsymbol%7B%5Cgamma%7D) of each vibrational modes is related to the width of the lorentzian peak in the imaginary part of the permittivity, which is closely related to the absoprtion spectrum. As an initial guess, we set ![gamma](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cboldsymbol%7B%5Cgamma%7D) to the fwhm of the absoprtion peak in the spectrum.

### Estimating the high-frequency permittivity or refractive index
Finally, in our model, we use the ```set_n(value)``` function to fix the value of of ![n_inf](https://latex.codecogs.com/gif.latex?%5Cinline%20n_%7B%5Cinfty%7D), which is approximately ![sqrt_e_inf](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Csqrt%7B%5Cepsilon_%7B%5Cinfty%7D%7D). This value is the reported refractive index of the investigated material, which is commonly reported in the materials material and safety data sheet. In practice, it is standard to report ![n_inf](https://latex.codecogs.com/gif.latex?%5Cinline%20n_%7B%5Cinfty%7D) at wavelengths between 600 - 1000nm.




