## Attenuated Total Reflectance

Here, we intend to provide a explanation of attenauted total reflectance (ATR) IR spectroscopy to aid in our model description. The broader applications of ATR are not covered here, but rather can be found in paper.md along with several helful resources.  

ATR is a form of IR spectrscocpy that provides information about the absorptive characteristics of the measured sample. The sample is placed onto an ATR crystal that has a relatively high refractice index (>2). The refractive index of the crystal is intended to be larger than the refractive index of the sample, setting up conditions for total internal reflection. Common ATR crystals include diamond, Si, ZnSe, or Ge. An IR source is incident upon the sample-crystal interface with an angle of incidence ![theta_](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Ctheta_i). This angle is typically fixed for base ATR models and can be found in the technical specification sheet of the instrument. The angle of incidence is chosen to be relatively large (>45-50![degree](https://latex.codecogs.com/gif.latex?%5E%7B%5Ccirc%7D)). This ensures that the incidence angle is greater than the critical angle of the system, which is defined using Snell's Law,

<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Ctheta_c%20%3D%20%5Csin%5E%7B-1%7D%28%5Cfrac%7Bn_%7Bsample%7D%7D%7Bn_%7Bcrystal%7D%7D%29" />
</p>

If the incidence angle is greater than the critical angle, the IR beam is total reflected at the sample-crystal interface and sent back to the photodetector. The reflectance spectrum produced by an ATR is determined by measuring and comparing the intensity of the reflected and incident beams. As the sample reflects at the sample-crystal interface, an evanescent field is generated in the sample which decays exponentially on the order of the wavelength. As a result, the intensity of light returning to the sample is weaker, signifying absoprtion in the sample. The absorption ![A](https://latex.codecogs.com/gif.latex?A) can be simply modeled as ![R](https://latex.codecogs.com/gif.latex?%5Cinline%201-R), considering there is negligible or no tranmission of light. 

The reflection at the interface can be modeled as the average of s-and p-polarizied Fresnel reflection coefficients, 

<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?R%20%3D%20%5Cfrac%7B%28%5Cleft%20%7Cr_%7Bs%7D%20%5Cright%20%7C%5E2%20&plus;%20%5Cleft%20%7Cr_%7Bp%7D%20%5Cright%20%7C%5E2%29%7D%7B2%7D" />
</p>


<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?r_%7Bs%7D%20%3D%20%5Cfrac%7Bn_%7Bcrystal%7D%5Ccos%28%5Ctheta_i%29%20-n_%7Bsample%7D%5Ccos%28%5Csin%5E%7B-1%7D%5Cleft%20%5B%20%5Cfrac%7Bn_%7Bcrystal%7D%7D%7Bn_%7Bsample%7D%7D%5Csin%28%5Ctheta_i%29%20%5Cright%20%5D%29%7D%7Bn_%7Bcrystal%7D%5Ccos%28%5Ctheta_i%29%20&plus;n_%7Bsample%7D%5Ccos%28%5Csin%5E%7B-1%7D%5Cleft%20%5B%20%5Cfrac%7Bn_%7Bcrystal%7D%7D%7Bn_%7Bsample%7D%7D%5Csin%28%5Ctheta_i%29%20%5Cright%20%5D%29%7D" />
</p>


<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?r_%7Bp%7D%20%3D%20%5Cfrac%7Bn_%7Bcrystal%7D%5Ccos%28%5Csin%5E%7B-1%7D%5Cleft%20%5B%20%5Cfrac%7Bn_%7Bcrystal%7D%7D%7Bn_%7Bsample%7D%7D%5Csin%28%5Ctheta_i%29%20%5Cright%20%5D%29%20-n_%7Bsample%7D%5Ccos%28%5Ctheta_i%29%7D%7Bn_%7Bcrystal%7D%5Ccos%28%5Csin%5E%7B-1%7D%5Cleft%20%5B%20%5Cfrac%7Bn_%7Bcrystal%7D%7D%7Bn_%7Bsample%7D%7D%5Csin%28%5Ctheta_i%29%20%5Cright%20%5D%29%20&plus;n_%7Bsample%7D%5Ccos%28%5Ctheta_i%29%7D" />
</p>


For an ATR system, the only unknown vairbale is the refractive index of the sample ![ns](https://latex.codecogs.com/gif.latex?n_%7Bsample%7D). The purpose of our python program is to solve for the refractive index of the sample by fitting experimental absoprtion measurements. To do this, we apply a physical model, the Lorentz Oscillator model, to describe the optical properties of the sample.

***

## The Lorentz Oscillator Model

The Lorentz Oscillator model is used to describe the permittivity ![eps](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cepsilon) of a sample material, which is used to express the interaction of electromagnetic radiation with matter. Specifically, the LO model describes the interaction between an electric field and an electron as harmonic oscillation. This simple physical description can be used to accurately describe the permittivity, which, in turn, is used to describe optical absorption. 

Simply put, a sample's absoprtion spectrum can be described through discrete or a combination of peaks. These peaks are directly related to the permittivity of a material. The related peak in the materials permittivity is modeled as a harmonic oscillator, or in broader terms, a vibrational mode. Each vibrational mode has a set of 3 parameters (discussed later) which help to desribe its resonant frequency, along with strength (intensity), and dampening characteristics. 

A more detailed and fine-tuned description of the LO model can be found [here](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-007-electromagnetic-energy-from-motors-to-lasers-spring-2011/readings/MIT6_007S11_lorentz.pdf)


### Classical Description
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


