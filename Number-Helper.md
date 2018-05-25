This page provides brief explanation and sample usages of `NumberHelper`. You can see more details on each method by clicking on each hyperlinked method name.

# Table of Contents
* [`ParseMode`](#parsemode)
* [`is`](#is)
* [`parse`](#parse)

***
## [`ParseMode`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/NumberHelper.ParseMode.html)
This is used to for parsing to determine whether to propagate exception thrown during the operation or suppress it. This is used by [`parseDouble()`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/NumberHelper.html#parseDouble-java.lang.String-com.blibli.oss.common.helper.NumberHelper.ParseMode-), [`parseInt()`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/NumberHelper.html#parseInt-java.lang.String-com.blibli.oss.common.helper.NumberHelper.ParseMode-), [`parseLong()`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/NumberHelper.html#parseLong-java.lang.String-com.blibli.oss.common.helper.NumberHelper.ParseMode-).
* [`STRICT`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/NumberHelper.ParseMode.html#STRICT)
* [`SUPPRESS_EXCEPTION`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/NumberHelper.ParseMode.html#SUPPRESS_EXCEPTION)

***
## [`is`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/NumberHelper.html#is-java.math.BigDecimal-com.blibli.oss.common.helper.constants.Comparator-java.math.BigDecimal-)
See javadoc for conditions based on which this method may return false. This operation supports the following data types:
* [BigDecimal](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/NumberHelper.html#is-java.math.BigDecimal-com.blibli.oss.common.helper.constants.Comparator-java.math.BigDecimal-)
* [Double](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/NumberHelper.html#is-java.lang.Double-com.blibli.oss.common.helper.constants.Comparator-java.lang.Double-)
* [Long](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/NumberHelper.html#is-java.lang.Long-com.blibli.oss.common.helper.constants.Comparator-java.lang.Long-)

Given:
```
Double amount1 = 500;
Double amount2 = 750;
Double amount3 = null;
```
Comparing two numbers would look like this:
```
amount1.compareTo(amount2) == 0
amount3.compareTo(amount2) >= 0 // throws NPE
```
instead, we can do it like this:
```
is(amount1, Comparator.EQ, amount2); // or
is(amount1, EQ, amount2);

is(amount3, Comparator.GTE, amount2); // or
is(amount3, GTE, amount2);
```

***
## [`parse`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/NumberHelper.html#parseDouble-java.lang.String-com.blibli.oss.common.helper.NumberHelper.ParseMode-)
Parses the given string as number. May throw `NumberFormatException` if `ParseMode` is `STRICT`. **Never returns null. Always returns default value of the data type or the value itself.**
This operation supports the following data types:
* [`Double`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/NumberHelper.html#parseDouble-java.lang.String-com.blibli.oss.common.helper.NumberHelper.ParseMode-)
* [`Integer`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/NumberHelper.html#parseInt-java.lang.String-com.blibli.oss.common.helper.NumberHelper.ParseMode-)
* [`Long`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/NumberHelper.html#parseLong-java.lang.String-com.blibli.oss.common.helper.NumberHelper.ParseMode-)
Parsing String to number in Java looks as follows:
```
try {
  Double dbl = Double.parseDouble(someString);
} catch (NumberFormatException e) {
  // do something
}
```
We can instead do it like this:
```
parseDouble(someString, ParseMode.SUPPRESS_EXCEPTION); // or
parseDouble(someString, SUPPRESS_EXCEPTION);
```
If custom handling is needed upon exception is caught, you can use `ParseMode.STRICT` to propagate the exception and handle it any way you want.