This page provides brief explanation and sample usages of `DateHelper`. You can see more details on each method by clicking on each hyperlinked method name.

# Table of Contents
* [`TimeUnit`](#timeunit)
* [`TimeComparator`](#timecomparator)
* [`CommonDateTimePatterns`](#commondatetimepatterns)
* [`add`](#add)
* [`is`](#is)
* [`minus`](#minus)
* [`now`](#now)
* [`now(String)`](#now-1)
* [`toDate`](#todate)
* [`toMilliseconds`](#tomilliseconds)
* [`toString`](#tostring)

***
## `TimeUnit`
is an enum to determine time unit which is used in [`add()`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/DateHelper.html#add-java.util.Date-int-com.blibli.oss.common.helper.DateHelper.TimeUnit-), [`minus()`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/DateHelper.html#minus-java.util.Date-int-com.blibli.oss.common.helper.DateHelper.TimeUnit-), and [`toMilliseconds()`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/DateHelper.html#toMilliseconds-long-com.blibli.oss.common.helper.DateHelper.TimeUnit-).
It consists of these values:
* `MILLISECONDS`
* `SECONDS`
* `MINUTES`
* `HOURS`
* `DAYS`

***
## `TimeComparator`
is an enum which can be used to compare time, as used in [`is()`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/DateHelper.html#is-java.util.Date-com.blibli.oss.common.helper.DateHelper.TimeComparator-java.util.Date-).
It consists of these values:
* `BEFORE`
* `BEFORE_OR_EQUAL_TO`
* `EQUAL_TO`
* `NOT_EQUAL_TO`
* `AFTER`
* `AFTER_OR_EQUAL_TO`

***
## `CommonDateTimePatterns`

***
## [`add`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/DateHelper.html#add-java.util.Date-int-com.blibli.oss.common.helper.DateHelper.TimeUnit-)
Adds the specified amount of time to the given date.
```
Date expirationDate = add(paymentDeadline, 2, TimeUnit.DAYS); // or
Date expirationDate = add(paymentDeadline, 2, DAYS);
```

***
## [`is`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/DateHelper.html#is-java.util.Date-com.blibli.oss.common.helper.DateHelper.TimeComparator-java.util.Date-)
Compares the given dates. See javadoc for more details on the conditions based on which this method may return `false`.
```
is(date1, EQUAL_TO, date2);
is(date1, BEFORE, date2);
```

***
## [`minus`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/DateHelper.html#minus-java.util.Date-int-com.blibli.oss.common.helper.DateHelper.TimeUnit-)
Subtracts the specified amount of time from the given date.
```
Date expirationDate = minus(paymentDeadline, 2, TimeUnit.DAYS); // or
Date expirationDate = minus(paymentDeadline, 2, DAYS);
```

***
## [`now`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/DateHelper.html#now--)
Simply returns `new Date()`

***
## [`now`](http://docs.oracle.com/javase/7/docs/api/java/lang/String.html?is-external=true)
Returns the string representation of the current time according to the given pattern. May throw `IllegalArgumentException` if pattern is invalid. Pattern must conform to the specifications of [`org.joda.time.format.DateTimeFormat`](https://www.joda.org/joda-time/apidocs/org/joda/time/format/DateTimeFormat.html)
```
now("dd MMM yyyy"); // returns 25 May 2018
now("someInvalidPattern"); // throws IllegalArgumentException
```

***
## [`toDate`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/DateHelper.html#toDate-java.lang.String-java.lang.String-)
Parses the given String according to the specified pattern to a new instance of Date. Uses joda's [`DateTimeFormat.forPattern()`](https://www.joda.org/joda-time/apidocs/org/joda/time/format/DateTimeFormat.html#forPattern-java.lang.String-)[`.parseDateTime()`](http://www.joda.org/joda-time/apidocs/org/joda/time/format/DateTimeFormatter.html#parseDateTime-java.lang.String-)
```
toDate("25 May 2018", "dd MMM yyyy");
```

***
## [`toMilliseconds`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/DateHelper.html#toMilliseconds-long-com.blibli.oss.common.helper.DateHelper.TimeUnit-)
Converts the input to milliseconds
```
toMilliseconds(8, TimeUnit.HOURS); // returns 28800000, or
toMilliseconds(8, HOURS); // returns 28800000
```

***
## [`toString`](https://bliblidotcom.github.io/java-common-helper/com/blibli/oss/common/helper/DateHelper.html#toString-java.util.Date-java.lang.String-)
Converts date to String according to the given pattern. Uses joda's [`DateTimeFormat.forPattern()`](https://www.joda.org/joda-time/apidocs/org/joda/time/format/DateTimeFormat.html#forPattern-java.lang.String-)
```
toString(date, "dd MMM yyyy");
```