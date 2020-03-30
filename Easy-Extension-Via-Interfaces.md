# Easy Extension Via Interfaces

Since the library is encapsulated and you only work with Java Interfaces, you can implement these interfaces yourself in order to create new functionality. 

We also offer a few extensions ourselves: 

## Complain If Node Is Missing
* [StrictYamlMapping](https://github.com/decorators-squad/eo-yaml/blob/master/src/main/java/com/amihaiemil/eoyaml/StrictYamlMapping.java#L44) and [StrictYamlSequence](https://github.com/decorators-squad/eo-yaml/blob/master/src/main/java/com/amihaiemil/eoyaml/StrictYamlSequence.java#L42)
    - By default, ``YamlMapping`` and ``YamlSequence`` will return ``null`` if the required node does not exist or is of a different type. You can change this by simply wrapping it inside the "strict" implementation:
        ```java
        final YamlMapping original = new StrictYamlMapping(
            Yaml.createYamlInput(...).readYamlMapping()
        );
        original.string("missing");// now it will throw YamlNodeNotFoundException
        //if "missing" is not a plain Scalar or if there is no key mapping it.
        ```