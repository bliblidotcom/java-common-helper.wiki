Welcome to the java-common-helper wiki!
Java Common Helper was created with readability in mind. The goal is to reduce boilerplate code which in turn also reduces time needed to read through code. It is recommended to add these classes to your favorite import settings, which you can read more about [here](#favorite-static-imports). Doing so would help even reduce repeated code length such as the library class name. You can look at the generated javadoc [here](https://bliblidotcom.github.io/java-common-helper/).

## Notes
This library was built using JDK 1.8 and these 3rd-party libraries:
* [Apache Commons Lang3](https://commons.apache.org/proper/commons-lang/)
* [Halkeye's Codacy Maven Plugin](https://github.com/halkeye/codacy-maven-plugin)
* [Joda Time](http://www.joda.org/joda-time/)
* [JUnit](https://junit.org/junit4/)

## Release Notes
[0.0.11](https://bintray.com/bliblidotcom/maven/java-common-helper/0.0.11) (5 Jul 2018) - First stable release

## List of Helpers
* [Constants & Enums](Constants-&-Enums)
* [Common Helper](Common-Helper)
* [Collection Helper](Collection-Helper)
* [Date Helper](Date-Helper)
* [Number Helper](Number-Helper)

***
## Favorite Static Imports
You can add these classes to your list of favorite static imports in Spring Tool Suite by following these steps:
> Windows - Preferences - Java - Editor - Favorites

and add the following types:
```
com.blibli.oss.common.helper.CollectionHelper
com.blibli.oss.common.helper.CommonHelper
com.blibli.oss.common.helper.DateHelper
com.blibli.oss.common.helper.NumberHelper
com.blibli.oss.common.helper.constants.CommonDateTimeParams
com.blibli.oss.common.helper.constants.Comparator
com.blibli.oss.common.helper.constants.TimeCommparator
com.blibli.oss.common.helper.constants.TimeUnit
```