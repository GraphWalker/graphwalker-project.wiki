# GraphWalker 

GraphWalker is an [Model-Based testing](https://en.wikipedia.org/wiki/Model-based_testing) tool. It reads models in the shape of [directed graphs](https://en.wikipedia.org/wiki/Directed_graph), and generates [test] paths from these graphs.

A model can look like the one in the following image. The model is collection of arrows and nodes and together they create a graph.

[[img/Login.png|alt=Login model]]

<img src="https://github.com/GraphWalker/graphwalker.github.io/blob/master/images/Login.png" alt="Model">  

* An arrow represents an action.
* A node represents a verification.

## What GraphWalker does

Given a model and a generator rule, GraphWalker by mathematical algorithms generates a path which corresponds to your test idea. This image illustrates such a result.
  
<img src="https://github.com/GraphWalker/graphwalker.github.io/blob/master/images/LoginWithPath.png" alt="LoginWithPath">  

Then this path would be provided to the tool of your choice to execute the test.  
In other words, GraphWalker is a test generation tool.  

Have a look at what features [[GraphWalker offers|Features-of-GraphWalker]].

## Download it

Either [download the standalone jar file](http://graphwalker.github.io#download), or include GraphWalker in your Java project. 
Use the latest version **4.2.0**.

In your Maven project, add this to your pom.xml file:

```xml
<dependency>
   <groupId>org.graphwalker</groupId>
   <artifactId>graphwalker-core</artifactId>
   <version>4.2.0</version>
</dependency>
```

See more in [[Include Graphwalker in your maven project|Maven]]