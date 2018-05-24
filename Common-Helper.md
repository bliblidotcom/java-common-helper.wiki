Common Helper mostly consists of null-safe methods for common operations.

#`denullify`
The term _denullify_ is derived from three parts: _de_, _null_, and _ify_, which means to make not null, in other words, either to return the non-null parameter itself as its value or to provide a default value of the respective data type if the parameter is null (e.g. `denullify(Double)` returns `0d`). These are the supported data types for this operation:

asd
***
sdf

* `Boolean`
* `Double`
* `Integer`
* `Long`
* `String`
* `java.util.Date`
* `java.util.List`
* `java.util.Map`
* `java.util.Set`
* Custom type
* With substitutes