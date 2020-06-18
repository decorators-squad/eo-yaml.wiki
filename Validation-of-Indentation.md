# Validation of Indentation

By default, the indentation of a read YAML is validated and ``YamlIndentationException`` is thrown if something is wrong. The rule is that YAML lines have to be indented by 2 spaces (each child node needs to be nested with +2 spaces with respect to its parent).

Take the following example:

```yaml
developers:
- mihai
- sherif
- rultor
```
and the Java code:

```java
final YamlMapping map = Yaml.createYamlInput(
    new File("developers.yml")
).readYamlMapping();
System.out.println(map);
```
Will result in:

```java
com.amihaiemil.eoyaml.exceptions.YamlIndentationException:
    Indentation of line 2 is not ok.
    It should be greater than the one of line 1 by 2 spaces.
    at com.amihaiemil.eoyaml.WellIndented.iterator(WellIndented.java:133)
    ...
```
This behaviour can be **bypassed** and eo-yaml will try to guess the correct indentation, as explained next.

# Guessing The Indentation (recommended only for simple YAMLs)

The ``developers`` YAML above can be parsed by eo-yaml if the ``guessIndentation`` flag is passed as ``true`` to the ``Yaml.createYamlInput(...)`` method. For example:

```java
final YamlMapping map = Yaml.createYamlInput(
    new File("developers.yml"),
    Boolean.TRUE //guessIndentation parameter
).readYamlMapping();
System.out.println(map);
```
will result in the following:

```yaml
developers:
  - mihai
  - sherif
  - rultor
```

(the elements in the ``developers`` sequence are now indented by 2 spaces relative to the ``developers`` key).

**However**, bypassing the validation and letting eo-yaml guess the indentation is not always recommented, because the reading logic is based on indentation and there are cases where multiple indentation choices all form a correct YAML. Take the following (badly indented) YAML for example:

```yaml
contributors:
developers:
- amihaiemil
- sherif
- rultor
devops: travis
```

If you bypass the validation, eo-yaml will treat the above YAML as follows:

```yaml
contributors:
  developers:
    - amihaiemil
    - sherif
    - rultor
  devops: travis
devops: travis
```

notice the ``devlops: travis`` pair is part of the ``contributors`` mapping, as well as the root mapping. This is because both the following YAMLs are correct and eo-yaml cannot know which one is actually desired:

```yaml
# correct YAML
contributors:
  developers:
    - amihaiemil
    - sherif
    - rultor
  devops: travis
```

```yaml
# also correct YAML
contributors:
  developers:
    - amihaiemil
    - sherif
    - rultor
devops: travis
```

Thus, if you bypass validation and let eo-yaml decide the indentation, make sure to cover your code with unit tests properly and make sure the resulted YAML is actually what you expect it to be.