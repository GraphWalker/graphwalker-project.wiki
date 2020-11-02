Seeding your test, means that the random number generator that GraphWalker is using, will start off with a seed, thus generating the same path even if you are using a random path generator.

This is how you seed your test:

## Command line

Running GraphWalker from a terminal, you add the option `--seed` with a number, like:

```terminal
java -jar graphwalker-cli-4.3.0.jar offline --seed 123456 -g test.json
```

## Model file

In the GraphWalker json model file, add:

```json
 "seed": <NUMBER>,
```

See also  [[JSON file format|JSON-file-format]]

## Java API

In your java code, you can set the seed:

```java
SingletonRandomGenerator.setSeed(1349327921);
```

See also: [MultipleContextTest.java#54](https://github.com/GraphWalker/graphwalker-project/blob/ce503ef09653ab43f9ce9b20931294b209d91858/graphwalker-core/src/test/java/org/graphwalker/core/machine/MultipleContextTest.java#L54) for an example.