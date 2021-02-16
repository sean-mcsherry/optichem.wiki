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
set_upload(my_file)
```
**Arguments**
* *myfile* is a text file that includes the two tab-separated columns. The first column is the wavenumber/wavelength/frequency/energy and the second column in the absorbance between 0-1. Here is an example of the first five rows of the data file:<br><br>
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