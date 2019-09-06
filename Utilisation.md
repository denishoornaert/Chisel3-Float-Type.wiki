## Import
One can import the library easily as follows.
```scala
import float._
```

## Instantiation
One as the choice of either instantiating a ```Wire``` or a ```Reg``` similarly to what is possible with built-in Chisel3 data-types.
```scala
val temp = Wire(new Float)
val result = Reg(new Float)
```
Note that, alongside the ```Float``` type, the ```Double``` type and the ```FloatingPoint``` type are available. The both can be instantiate as follows:
```scala
val temp = Wire(new Double)
val result = Reg(new Double)
val temp = Wire(new FloatingPoint(x, y))
val result = Reg(new FloatingPoint(x, y))
```

## Initialisation
**Note:** One might want to read ["casting and conversion"](https://github.com/denishoornaert/Chisel3-Float-Type/wiki/Utilisation#reinterpretation-and-conversion) chapter before.

The initialisation of a float type can be done in numerous ways.
First, one can simply instantiate a wire or a register and then set each field to the desired values.
```scala
val myFloat = Wire(new Float)
myFloat.sign := input(31)         // or directly a UInt(e.g. 1.U)
myFloat.exponent := input(30, 23) // or directly a UInt(e.g. 156.U)
myFloat.mantissa := input(22, 0)  // or directly a UInt(e.g. 2831.U)
```
Secondly, one can either reinterpret or cast any unsigned numbers.
```scala
val f1 = Wire(new Float)
f1 := (564.U).toFloat

val f2 = Wire(new Float)
f2 := ("h40800000".U).asTypeOf(new Float)
```

## Reinterpretation and conversion
The present project makes a difference between _reinterpreting_ and _converting_ a sequence of bits. Typically, we consider that the former keeps the value of each member of the sequence and simply indicates to the elaborator that he must from this point consider the sequence **as** a new type, whereas, the latter denotes that the representation of the data itself is changed and thus the state of each bit of the sequence. For instance, applying a complement to 2 on a unsigned integer (active modification of the representation) is a conversion whereas taking the same unsigned integer and consider it as a signed integer is a reinterpretation of the data.

Reinterpretation methods will be denoted by a **as** prefix while the conversion methods will be denoted with a **to** prefix.

### Reinterpretation methods
Thank to the tool made available by the Chisel3 language, one can reinterpret any data using the ```.asTypeOf()``` method. Consequently, in our case the following methods are available:
```scala
res := data.asTypeOf(new Float)
res := data.asTypeOf(new Double)
res := data.asTypeOf(new FloatingPoint(x, y))
```

### Conversion methods
The project includes for each the provided data types a way to convert a sequence of bits into the designated data type. In consequence, the following methods are available:
```scala
res := data.toFloat
res := data.toDouble
res := data.toFloatingPoint(x, y)
```

## Built-in operators
The current set of operators available is pretty restrained for the moment but sufficient to design complex digital circuit such as _Neural network_. The available operators are the following:
```scala
result := myFloat1+myFloat2
result := myFloat1*myFloat2
```
**Note:** There is no overflow whatsoever and the two operands must be of the same type (e.g. no Float+Double is allowed).