Seeding your test, means that the random number generator that GraphWalker is using, will start off with a seed, thus generating the same path even if you are using a random path generator.

This is how you seed your test:

## Command line

Running GraphWalker from a terminal, you add the option `--seed` with a number, like:

```terminal
java -jar graphwalker-cli-4.2.0.jar offline --seed 123456 -g test.json
```

## Model file

In the GraphWalker json model file, add:

```json
 "seed": <NUMBER>,
```

See also  [[JSON file format|JSON-file-format]]

## Java API

In your java code, you can set the seed by calling teh code below:

```java
SingletonRandomGenerator.setSeed(1349327921);
```