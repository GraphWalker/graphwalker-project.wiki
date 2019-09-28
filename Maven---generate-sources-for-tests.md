# graphwalker:generate-test-sources

The plugin generates interfaces from models that are placed in the folder `src/test/resources`.
The models are placed in sub directories to mimic package name structure.

An example of a model that would generate an `interface SmallTest` in the package `com.company`:

```console
src/test/resources/com/company/SmallTest.graphml
```

The interface will be generated into:

```console
target/generated-test-sources/graphwalker/com/company/SmallTest.java
```

## Example

```console
$ mvn graphwalker:generate-test-sources
[INFO] Scanning for projects...
[INFO] 
[INFO] --------------< org.graphwalker.example:java-prestashop >---------------
[INFO] Building GraphWalker PrestaShop Example 4.0.0-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- graphwalker-maven-plugin:4.0.0-SNAPSHOT:generate-test-sources (default-cli) @ java-prestashop ---
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  0.741 s
[INFO] Finished at: 2019-09-28T11:38:48+02:00
[INFO] ------------------------------------------------------------------------
```