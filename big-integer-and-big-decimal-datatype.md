# Abstract

`Red` support `integer!` and `float!` datatype for basic numerical calculation. 

The `integer!`'s precision range is [- 2^31 ~ 2^31 - 1] or [-2147483648 ~ 2147483647], so it has 9-10 digits precision.
 
The `float!` like other language's `double` datatype, it has 52 bit length for precision, 2^52 = 4503599627370496, so it has 15-16 digits precision. The `float!`'s precision is high, however, it has restrictions. For example, if we translate 0.1 to `float!`, the actual value in memory is 0x3FB999999999999A, it mast accurate represents 1.00000000000000005551115123126E-1. 

In some cases, this situation is not allowed, for example, in money apps. So if we want a high precision and not lost digits, we should support base10 datatype. 

Most languages provide big integer and big decimal datatypes (or libs). For example, in `java`, there are `Biginteger` and `Bigdecimal` to support large precision integer and float. In `python`, the default integer is biginteger type, and there also exists `Decimal` to support bigdecimal.

# 
