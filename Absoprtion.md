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

