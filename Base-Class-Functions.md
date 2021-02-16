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