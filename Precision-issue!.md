# Precision issue!

One must note that some precision issues have been observed when comparing the output (addition and multiplication) of the ```Chisel``` implementation with the output of the ```C``` version.

More accurately, the rounding error occurs whenever the mantissa overflows. According to the **iee754** logic, when it happens, the exponent is incremented and the mantissa must be shifted one step on the right. Doing so implies that a rounding error can occur in the case where the *Least Significant Bit* (LSB) is set to 1. For instance, take the following case:
```
0.103171*0.126075 = 0.013007
0x3dd34b6a * 0x3e0119e5 =  0x3c551cc0
```
The answer is ```0x3c551cc0```. However, ```0x3c551cbf``` is found. Luckily, in ```C``` it will still be printed ```0.013007```.

The current precision issue will only be fix provided that the rounding logic can be understood and emulated. Fortunately, this issue has minor consequences as it only impacts the value of the LSBs, meaning that rounding errors are small.