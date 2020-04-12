# YAML Printer

We offer a ``YamlPrinter`` which you can create and use like this:

```java
final YamlMapping map = ...;
final YamlPrinter printer = Yaml.createYamlPrinter(/* any java.io.Writer */);
printer.print(map);
```

It works with any implementation of ``java.io.Writer``. For instance, to print the YAML to a file, all you have to do is:


```java
final YamlMapping map = ...;
final YamlPrinter printer = Yaml.createYamlPrinter(
    new FileWriter("/path/to/map.yml")
);
printer.print(map); //file map.yml will be created and written.
```

# Print As String

All the ``toString()`` methods are already implemented using a ``YamlPrinter`` that works with a ``StringWriter``.
This means, the following code snippets are equivalent:

```java
final YamlMapping map = ...;
System.out.println(map.toString());
```

```java
final YamlMapping map = ...;
final StringWriter stgw = new StringWriter();
final YamlPrinter printer = Yaml.createYamlPrinter(stgw);
printer.print(map);
System.out.println(stgw.toString());
```