The GraphWalker player, will visualize your tests progress on a single web page.

![](https://github.com/GraphWalker/graphwalker-player/blob/master/gifs/gw-player-petclinic.gif)

## What you need to do in your test

Add the GraphWalker Websocket Server to your test. There is an example in [PetClinic](https://github.com/GraphWalker/graphwalker-example/blob/6817b6d3c6c6314cba7d1a5a6aa38033acbe068e/java-petclinic/src/main/java/com/company/runners/WebSocketApplication.java#L24-L25)

But in short, add the GraphWalker Websocket maven dependency to your test project:

```xml
<dependency>
   <groupId>org.graphwalker</groupId>
   <artifactId>graphwalker-websocket</artifactId>
   <version>4.1.0</version>
</dependency>
```

Create the Websocket server and start it. See code below:

```java
public static void main(String[] args) throws IOException, InterruptedException {
    Executor executor = new TestExecutor(PetClinic.class,
            FindOwners.class,
            NewOwner.class,
            OwnerInformation.class,
            Veterinariens.class);

    WebSocketServer server = new WebSocketServer(8887, executor.getMachine());
    server.start();

    Result result = executor.execute(true);
    if (result.hasErrors()) {
        for (String error : result.getErrors()) {
            System.out.println(error);
        }
    }
    System.out.println("Done: [" + result.getResults().toString(2) + "]");
}
```

The Websocket Sever will be started using the port `8887` in the example above.

## The Player

* Download the [index.html](https://raw.githubusercontent.com/GraphWalker/graphwalker-player/master/index.html) file to your computer.
* Add to the url where your test runs, and the port used by your tests Websocket server: <br>
  * `wsURI=localhost:8887`<br>
 If your test runs on the same machine as your player, use `localhost`, otherwise, use the IP address to the machine where your tests is running.<br>
 Complete URL could look like :<br>
  * `file://<YOUR DOWNLOAD PATH ON YOUR COMPUTER>index.html?wsURI=<IP ADDRESS OF MACHINE RUNNING THE TEST>:<PORT USED BY WEBSOCKET SERVER IN YOUR TEST>`
* Use that complete url in a web browser<br>
  ![](pics/url.png)
* The player will automatically connect to your test when the test starts.

## The visualization

* Vertices and edges in light blue colors, are not yet visited (or executed by the test).
* When a vertex or edge is visited, it vill be colored light gray..
* An edge or vertex currently being executed by the test  will be highlighted with a black border.
* When many models are used, the will be placed next to each other by the Player. In random order, and using a grid layout for the individual model.

Below is a video of the GraphWalker Player rendering the [[PetClinic test|PetClinic]] in real time.

[![Video of the Player](https://img.youtube.com/vi/pljprwRlKbI/0.jpg)](https://www.youtube.com/watch?v=pljprwRlKbI)


## Troubleshooting, Problems and 'Gotchas'

* The Player does not connect to the test.<br>
  Make sure that you have given the right address and port number.<br>
  Your url must end with the `wsURI`parameter and data, for example:<br>
  `file:///tmp//index.html?wsURI=localhost:8887`<br>
  where `?wsURI=localhost:8887` is added to the url, if the test is running on `localhost` and the WebSocket server is using `8887` as the port number.
* The Player does not connect to the test.<br>
  Make sure that your test could bind to the port when launching. Look out for the<br>
  `java.net.BindException: Address already in use`<br>
  Reload the Player in the browser, and wait a little while until the operating system releases the port, and then re-run your test.
