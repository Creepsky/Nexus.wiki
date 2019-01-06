Basically, there are no primitives in Nexus.

Every type is defined by the user, not the compiler. This leads to more flexibility when writing code for different platforms.

This is possible, because Nexus allows the programmer a higher level of freedom to write code. It is possible to
- inject c++ code
- overwrite every operator of a class
- specialize templates
- extend classes with functionality

There is however a standard library with pre-written, primitive-like types, which are shorty summarized in this section.

## Integer

An integer is a number with a fixed size that has no fractional part.

Signed integer

| Type | Alias | Postfix | Bits |
| - | - | - | - |
| i8 | | `_i8` | 8 |
| i16 | short | `_i16` | 16 |
| i32 | int | `_i32` | 32 |
| i64 | long | `_i64` | 64 |

Unsigned integer

| Type | Alias | Postfix | Bits |
| - | - | - | - |
| u8 | byte | `_u8` | 8 |
| u16 | ushort | `_u16` | 16 |
| u32 | uint | `_u32` | 32 |
| u64 | ulong | `_u64` | 64 |

The usage of an alias always will be translated into the usage of the aliased type.

The postfix can be used to force the compiler to use a specific integer.
For example `1` will be an `i64`, but `1_i8` will be an `i8`.

## Real

A real number is like an integer but with a fractional part.

| Type | Alias | Postfix | Bits |
| - | - | - | - |
| f32 | float | `_f32` | 32 |
| f64 | double | `_f64` | 64 |

## Boolean

A boolean has exactly two possible values, true or false, yes or no.

| Type | Alias |
| - | - |
| boolean | bool |

It is automatically created when the keywords `true` or `false` are used.

## String

tdb

## Vector

A vector is a list of elements of the same type.
It can be created by instantiating a variable of the type `vector<T>`, where `T` is the type that the elements have.

An alternative way to define a vector is by using the vector keyword `[]`.

| Type | Alias |
| - | - |
| `vector<T>` | `T []` |

Examples:

| Explicit | Alias |
| - | - |
| `vector<string>` | `string []` |
| `vector<vector<string>>` | `string [][]` |

## Map

A map is a associative array that uses a type of key to identify a type of value.

It can be created by instantiating a variable of the type `map<K, V>`, where `K` is the type of the key and `V` is the type of the value.

An alternative way to define a map is by using the map keyword `[K -> V]`.

| Type | Alias |
| - | - |
| `map<K, V>` | `[K -> V]` |

Examples

| Explicit | Alias |
| - | - |
| `map<string, int>` | `[string -> int]` |
| `map<string, vector<int>>` | `[string -> int []]` |

## Tuple

tdb