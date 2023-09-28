Nexus does perform some form of logging, but this is rarely used, although due to using logging, we needed some form of flexible logging configuration. As such, we support using custom logging adapters for developers to use to handle the logging of Nexus.

By default, Nexus will use a default implementation of [`NexusConsoleLoggingAdapter`](https://github.com/ShindouMihou/Nexus/blob/1.0.0-beta/src/main/java/pw/mihou/nexus/core/logger/adapters/defaults/NexusConsoleLoggingAdapter.java) when there are no available SLF4J bindings.

## Creating your logging adapter

To create your own logging adapter, you have to implement the [`NexusLoggingAdapter`](https://github.com/ShindouMihou/Nexus/blob/1.0.0-beta/src/main/java/pw/mihou/nexus/core/logger/adapters/NexusLoggingAdapter.java) which sports 4 methods (`info`, `error`, `warn` and `debug`). Originally, Nexus uses SLF4J as a default (although, we use Kotlin to interpolate data, so don't worry about placeholders!).

Once you've created your own logging adapter, you can then set the logging adapter to Nexus:
```kotlin
Nexus.configure {
  global.logger = <your logging adapter>
}
```

You can refer to the existing, built-in logging adapters for more information about different logging adapters:
- [`NexusDefaultLoggingAdapter`](https://github.com/ShindouMihou/Nexus/blob/1.0.0-beta/src/main/java/pw/mihou/nexus/core/logger/adapters/defaults/NexusDefaultLoggingAdapter.java): used when there is an available SLF4J-binding.
- [`NexusConsoleLoggingAdapter`](https://github.com/ShindouMihou/Nexus/blob/1.0.0-beta/src/main/java/pw/mihou/nexus/core/logger/adapters/defaults/NexusConsoleLoggingAdapter.java): a default implementation is used when there are no available SLF4J-binding.

## Console Logging Adapter
Nexus comes with a built-in logging adapter that uses `System.out` and comes with level support. The console logging adapter is customizable enough for one's liking and can therefore be used, but we provide default configurations that follows Javacord's logging style with an example of the logging message being:
```java
2022-03-09 15:57:20.493+0800 INFO Nexus You have received the message: Hello World
```

You can configure Nexus to use this logging adapter with a single line of code:
```java
Nexus.setLogger(new NexusConsoleLoggingAdapter(new NexusConsoleLoggingConfiguration()));
```

The default configuration follows the specific configuration:
- [x] `$_DATE $_LEVEL Nexus $_MESSAGE` format
- [x] A default date-time format of `yyyy-MM-dd HH:mm:ss.SSSZ`.

#

### Customizing Formats

You can customize the format but keep the default date-time format by creating a new instance with this:
```java
new NexusConsoleLoggingConfiguration(
       "$_DATE $_LEVEL Nexus is Potato! $_MESSAGE"
)
```

This will create a configuration that has the following:
- [x] `$_DATE $_LEVEL Nexus is Potato! $_MESSAGE` format which translates into `2022-03-09 15:57:20.493+0800 INFO Nexus is Potato! You have received the message: Hello World`.
- [x] A default date-time format of `yyyy-MM-dd HH:mm:ss.SSSZ`.

You can customize the date-time format but keep the default logging format by creating a new instance with this:
```java
new NexusConsoleLoggingConfiguration(
       DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss.SSSZ")
)
```

You can also customize both of them at the same time if you wish by creating a new instance like this:
```java
new NexusConsoleLoggingConfiguration(
       "$_DATE $_LEVEL Nexus is Potato! $_MESSAGE",
       DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss.SSSZ")
)
```

You can disable date-time formatting by either not including `$_DATE` in the format or by setting the date-time format as `null`.

#

### Customizing Logging Levels

If you want to enable DEBUG logging level then you can use the method:
```java
new NexusConsoleLoggingConfiguration().allow(NexusConsoleLoggingLevel.DEBUG);
```

If you want to prevent the logging of a specific level, for instance, INFO then you can use the method:
```java
new NexusConsoleLoggingConfiguration().disallow(NexusConsoleLoggingLevel.INFO);
```

If you want to set specific logging levels without using `disallow` everytime then you can use this method:
```java
new NexusConsoleLoggingConfiguration().set(NexusConsoleLoggingLevel.ERROR, NexusConsoleLoggingLevel.WARN);
```