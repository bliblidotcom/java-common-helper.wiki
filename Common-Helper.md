This page provides brief explanation and common usages of the methods in `CommonHelper` which mostly consists of null-safe methods for common operations. You can directly see java documentation of each method by clicking on each hyperlinked method name.

# Table of Contents
* [`denullify`](#denullify)
* [`doIfNotNull`](#doIfNotNull)
* [`generateUUID`](#generateuuid)
* [`getIfNotNull`](#getifnotnull)
* [`toLowerCase`](#tolowercase)
* [`toUpperCase`](#touppercase)
* [`valueOf`](#valueof)

***
## [`denullify`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#denullify-java.lang.Boolean-)
The term _denullify_ is derived from three parts: _de-_, _null_, and _-ify_, which means to make not null, in other words, either to return the non-null parameter itself as its value or to provide a default value of the respective data type if the parameter is null (e.g. `denullify(Double)` returns `0d`).
This concept was made to replace this:
```
String str = order.getPurchaseNo();
if (str != null) {
  str = str.substring(0, 3);
}
```
with this:
```
String str = denullify(order.getPurchaseNo()).substring(0, 3);
```

These are the supported data types for this operation:

* [`Boolean`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#denullify-java.lang.Boolean-) defaults to `false`
* [`Double`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#denullify-java.lang.Double-) defaults to `0d`
* [`Integer`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#denullify-java.lang.Integer-) defaults to `0`
* [`Long`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#denullify-java.lang.Long-) defaults to `0L`
* [`String`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#denullify-java.lang.String-) defaults to `""` (Empty String)
* [`java.util.Date`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#denullify-java.util.Date-) defaults to `new java.util.Date()`
* [`java.util.List`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#denullify-java.util.List-) defaults to `new java.util.ArrayList<T>()`
* [`java.util.Map`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#denullify-java.util.Map-) defaults to `new HashMap<K,V>()`
* [`java.util.Set`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#denullify-java.util.Set-) defaults to `new HashSet<T>()`
* [Custom type](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#denullify-T-java.lang.Class-)
Replaces object (if null) with a newly instantiated object of the given type. Instantiation is done by calling `Class.newInstance()` which may throw `InstantiationException` or `IllegalAccessException`.
* [With substitutes](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#denullify-T-S-S...-)
Replaces object (if null) with the first non-null given substitute(s).

***
## [`doIfNotNull`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#doIfNotNull-T-java.util.function.Consumer-)
Executes function if the given object is not null.
Example usage:
```
if (order != null) {
  order.setLastUpdatedTimestamp(vo.getUpdatedTimestamp());
}
```
can be replaced with:
```
doIfNotNull(order, e -> e.setLastUpdatedTimestamp(vo.getUpdatedTimestamp()));
```

***
## [`generateUUID`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#generateUUID--)
Simply generates a type 4 UUID

***
## [`getIfNotNull`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#getIfNotNull-T-java.util.function.Function-)
Returns the desired value if the object which the value resides in is not null.
```
if (response != null && response.getContent()) {
  ...
}
```
vs
```
if (getIfNotNull(response, Response::getContent)) {
  ...
}
```

***
## [`toLowerCase`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#toLowerCase-java.lang.String-)
Returns the lower-cased version of the given String.
```
// this may throw NPE
String lowerCasedStr = someString.toLowerCase();
```
vs
```
// returns null if someString is null
String lowerCasedStr = toLowerCase(someString);
```

***
## [`toUpperCase`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#toUpperCase-java.lang.String-)
Returns the upper-cased version of the given String.
```
// this may throw NPE
String upperCasedStr = someString.toUpperCase();
```
vs
```
// returns null if someString is null
String upperCasedStr = toUpperCase(someString);
```

***
## [`valueOf`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/CommonHelper.html#valueOf-java.lang.String-java.lang.Class-)
Returns the Enum object of a String. Same as `Enum.valueOf(someString)` in Java, but returns null instead of throwing NPE if `someString` is null. **This method may throw IllegalArgumentException if no enum with the same String representation is found.** Sample usage:
```
enum OrderType {
  RETAIL,
  FLIGHT,
  ...
}

order.setOrderType("RETAIL");
OrderType orderType = OrderType.valueOf(order.getOrderType()); // returns OrderType.FLIGHT

order.setOrderType("");
OrderType orderType = OrderType.valueOf(order.getOrderType()); // throws NPE
```
vs
```
order.setOrderType("RETAIL");
OrderType orderType = valueOf(order.getOrderType(), OrderType.class); // returns OrderType.FLIGHT

order.setOrderType("");
OrderType orderType = valueOf(order.getOrderType(), OrderType.class); // returns null
```