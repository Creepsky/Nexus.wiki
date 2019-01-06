Every operator of a class can be overwritten. This is done by simply creating a function for a class with a special name, that starts with `operator` and ends with the operator name (for example `operator+`).

Available operator are

```c++
arithmetic
----------
operator+    // Add rhs to lhs and return the result in a new object
operator-    // Remove rhs from lhs and return the result in a new object
operator*    // Multiply rhs to lhs and return the result in a new object
operator/    // Divide rhs from lhs and return the result in a new object
operator=    // Assign rhs to lhs
operator-=   // Remove rhs from lhs and assign the result to lhs
operator+=   // Add rhs to lhs and assign the result to lhs
operator/=   // Multiply lhs with rhs and assign the result to lhs
operator*=   // Multiply lhs with rhs and assign the result to lhs
operator//   // Divide rhs from lhs, throw away the fractional part and return the result in a new object

comparison
----------
operator&    // Bitwise and lhs and rhs and return the result
operator|    // Bitwise or lhs and rhs and return the result
operator&&   // Test if lhs and rhs both are true and then return the result
operator||   // Test if either lhs or rhs is true and then return the result
operator<    // Test if lhs is smaller than rhs and return the result
operator<=   // Test if lhs is smaller or equals to rhs and return the result
operator>    // Test if lhs is bigger than rhs and return the result
operator>=   // Test if lhs is bigger or equals to rhs and return the result
```

The syntax is always `lhs <operator> rhs`, where `lhs` is the left hand side and `rhs` is right hand side of the binary operation.

## How are the operator for primitives written

Every operator is returning the type of `lhs`.
`operator+`, `operator-` and `operator*` are performing over/-underflow checks and throwing exceptions, if they occur.

`operator/` and `operator/=` are both returning an object of type `f64`, which is not the same behaviour as in C/C++. Instead, `operator//` is used.