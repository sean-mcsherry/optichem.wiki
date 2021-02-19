## **Class model**


```
set_angle_of_incidence(angle)
```
**Arguments**
* *angle* is the incidence angle of the IR source in degrees

**Output**
* n/a

**Notes**
* Value is typically between 42 - 50 degrees, but can be found in tech sheet of instrument

***

```
set_crystal_index(index)
```
**Arguments**
* *index* is the refractive index of the ATR crystal, which is commonly reported in the low-wavelength limit (600 - 1000 nm). 

**Output**
* n/a

**Notes**
* Common values include 2.4 for diamond and ZnSe, 4 for Ge, ot 3.4 for Si. For our model, we assume a constant refractive index for the crystal. 

***
```
set_n(index)
```
**Arguments**
* *index* is the refractive index of the sample in the low-wavelength limit (600 - 1000 nm).

**Output**
* n/a

**Notes**
*  This is often reported in the SDS of the materials. If not set, the default value is 1. 

***
```
set_input_units(units)
```
**Arguments**
* *units* is the units of the x-axis of the uploaded data, which is frequency, wavelegnth, or energy. Possible options include: '1/cm', 'Hz', 'rad/s', 'um', 'nm', 'm', 'eV'.

**Output**
* n/a

**Notes**
*  Typical units for data collected from an ATR/FTIR are 1/cm. 

***
```
set_output_units(units)
```
**Arguments**
* *units* is the desired output units of the x-axis of the exported data. Possible options include: '1/cm', 'Hz', 'rad/s', 'um', 'nm', 'm', 'eV'. 

**Output**
* n/a

**Notes**
*  If not specified, the output units will be the same as the input units. 

***
```
upload(my_file)
```
**Arguments**
* *myfile* is a string, which is the name of a text file that includes the two tab-separated columns. The first column is the wavenumber/wavelength/frequency/energy and the second column in the absorbance between 0-1. Here is an example of the first five rows of the data file:<br><br>
401 &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.082727<br>
402.028&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;0.085270<br>
403.056&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;0.089266<br>
404.084&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;0.093743<br>
405.113&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;0.097865<br>
406.141&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;0.101136<br>
...&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...

**Output**
* n/a

**Notes**
* n/a 

***
```
set_range(x_min,x_max)
```
**Arguments**
* *x_min* is the desired lower limit on the x-axis range
* *x_max* is the desired upper limit on the x-axis range

**Output**
* n/a

**Notes**
*  This can be done automatically with the span selector matplotlib widget.

***
```
auto_peak_find()
```
**Arguments**
* n/a

**Output**
* n/a

**Notes**
*  This function is called upon uploading data and to automatically find absorption peaks. The scipy.signal.find_peaks() function locates the peak position and determines the height and width of the peak. A vibrational mode is generated for each peak. The inital resonance frequency of the peak is set to the peak position. The fwhm and peak height are used to set inital conditions for the mode peak intensity and the mode gamma values.

***
```
_init_plot()
```
**Arguments**
* n/a

**Output**
* A figure with 2 subplots.

**Notes**
* This function is called internally after uploading the data. A span selector is used in the first subplot to select the desired wavelength range. 

***
```
unit_conversion(value, input_units, output_units)
```
**Arguments**
* *value* is the parameter that needs a unit conversion
* *input_units* is the units of the parameter *value*
* *output_units* is the desired units of the parameter *value*

**Output**
* *value* is returned but converted from the *input_units* to the *output_units*

**Notes**
* This function is called internally several times. All units are converted to 'eV' to run the absorbance and optical property models.  

***
```
atr_absorbance(value, wL,*params)
```
**Arguments**
* *wL* is wavelength data
* **params* is either a list or tuple of 3n parameters associated with n vibrational modes. Each mode has a resonance value, intensity value, and dampening (width broadening) value. Ultimately, all of these parameters are solved for during the fitting process. 

**Output**
* model_A is the absorbance values given for the *wL* wavelength range

**Notes**
*   This function is used to calculate the model absorbance spectrum, which is used by our ```start_solver()``` function to fit the experimental data. This function uses several internal variables to determine the absorbance spectrum, such as the incidence angle, crystal index, and modeled optical properties of the sample, which are estimated used the ```auto_peak_find()```. 

***
```
start_solver()
```
**Arguments**
* n/a

**Output**
* *best_vals* is list of *params values that are used to best fit the data.

**Notes**
*   This function implements a non-linear solver ```scipy.optimize.curve_fit()``` to fit the experimental atr absorbance spectrum. The experimental absorpbance spectrum is fit with the function ```atr_absorbance()``` by changing the resonance value, intensity value, and dampening (width broadening) value of each vibrational mode in the system. The total number of fit parameters  is 3n, where n is the number of vibrational modes in the system.

***
```
get_optical_prop(wL,*params)
```
**Arguments**
* *wL* is wavelength data
* **params* is either a list or tuple of 3n parameters associated with n vibrational modes. Each mode has a resonance value, intensity value, and dampening (width broadening) value. Ultimately, all of these parameters are solved for during the fitting process. 

**Output**
* N is the complex refractive index, which is calculated using the input *params
* e_p is the complex permittivity, which is calculated using the input *params

**Notes**
*   This function is used to retrieve the optical properties of the system based on the vibrational modes. After the fitting process, this function can be used retrieve accurate optical properties of the sample (if a good fit). 

***
```
plot_fit(wL,c1='k',c2='r', lw=3)
```
**Arguments**
* *c1* is the color of the experimental data
* *c2* is the color of the fitted data
* lw is the lineiwdth of the experimental data. The linewidth of the fitted data is lw/2.

**Output**
* A figure with 3x1 subplots. The first plot includes the experimental and fitted absorbance spectrum. The second plot is the same as the first, but includes all individual contributions from the underlying vibrational modes (which manifest as absorption peaks). 

**Notes**
*   n/a
***
```
load_data(my_file)
```
**Arguments**
* *myfile* is a text file that includes the two tab-separated columns. The first column is the wavenumber/wavelength/frequency/energy and the second column in the absorbance between 0-1.

**Output**
* A figure with 3x1 subplots. The first plot includes the experimental and fitted absorbance spectrum. The second plot is the same as the first, but includes all individual contributions from the underlying vibrational modes (which manifest as absorption peaks). 

**Notes**
*   This function is different than the ```upload()``` function because it does not call on any other function to find peaks or to initate a plotting sequence. This function is followed by ```load_modes()``` in a script.
***
```
load_modes(*file_names)
```
**Arguments**
* *file_names* is one or multiple saved pandas.DataFrame that include the parameters of the vibrational modes of the systems. 

**Output**
* A figure with 3x1 subplots. The first plot includes the experimental and fitted absorbance spectrum. The second plot is the same as the first, but includes all individual contributions from the underlying vibrational modes (which manifest as absorption peaks). 

**Notes**
*  n/a
***
```
save_optical_prop(file_name)
```
**Arguments**
* *file_name* is a string, which is the desired name of the ouput .txt file containing the extracted optical properties of the sample.

**Output**
* A .txt file is saved in the open directory with 5 columns. The data will be output in 5 columns: wavelength, n, k, real(eps), imag(eps). Here, n and k represent the real and imaginary part of the refractive index. real(eps) and imag(eps) represent the real and imaginary part of the permittivity. Below is an output of the first five columns of the exported .txt file <br><br>
*24.93&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.439&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.93e-02&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.072&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.56e-02<br>24.87&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.439&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.02e-02&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.073&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.84e-02<br> 24.81&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.440&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.12e-02&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.073&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.12e-02<br>24.74&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.440&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.22e-02&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.073&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.42e-02<br>24.68&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.440&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.33e-02&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.074&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.71e-02<br> .....&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;.....&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;.....&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;.....&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;.....*<br>

**Notes**
*  n/a
***
```
save_modes(file_name)
```
**Arguments**
* *file_name* a string, which is the desired named of the output pandas.DataFrame. 

**Output**
* A pandas.DataFrame is generated to save the parameters of the vibrational modes. 

**Notes**
*  n/a
***
