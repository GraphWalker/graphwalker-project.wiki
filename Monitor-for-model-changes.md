# graphwalker:watch

The plugin will watch models that are placed in the folder `src/main/resources`. If a model
is changed, it will automatically run the plugin [[graphwalker:generate-sources|Maven---generate-sources]]

## Example

```console
$ mvn graphwalker:watch
[INFO] Scanning for projects...
[INFO] 
[INFO] --------------< org.graphwalker.example:java-prestashop >---------------
[INFO] Building GraphWalker PrestaShop Example 4.0.0-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- graphwalker-maven-plugin:4.0.0-SNAPSHOT:watch (default-cli) @ java-prestashop ---
[INFO] Watching: /home/krikar/dev/mbt/graphwalker/graphwalker-example/java-prestashop/src/main/resources
[INFO] Watching: /home/krikar/dev/mbt/graphwalker/graphwalker-example/java-prestashop/src/main/resources/images
[INFO] Watching: /home/krikar/dev/mbt/graphwalker/graphwalker-example/java-prestashop/src/main/resources/com
[INFO] Watching: /home/krikar/dev/mbt/graphwalker/graphwalker-example/java-prestashop/src/main/resources/com/prestashop
```
