# Include Graphwalker in your maven project

In your Maven project, add this to your pom.xml file:

```xml
<dependency>
   <groupId>org.graphwalker</groupId>
   <artifactId>graphwalker-core</artifactId>
   <version>4.0.0-SNAPSHOT</version>
</dependency>
```

Also, add this to the pom.xml file:

```xml
<repositories> 
    <repository> 
        <releases> 
            <enabled>false</enabled> 
            <updatePolicy>always</updatePolicy> 
            <checksumPolicy>warn</checksumPolicy> 
        </releases> 
        <snapshots> 
            <enabled>true</enabled> 
            <updatePolicy>never</updatePolicy> 
            <checksumPolicy>fail</checksumPolicy> 
        </snapshots> 
        <id>sonatype-nexus-snapshots</id> 
        <name>Sonatype Nexus Snapshots</name> 
        <url>https://oss.sonatype.org/content/repositories/snapshots</url> 
        <layout>default</layout> 
    </repository> 
</repositories> 
<pluginRepositories> 
    <pluginRepository> 
        <id>sonatype-nexus-snapshots</id> 
        <name>Sonatype Nexus Snapshots</name> 
        <url>https://oss.sonatype.org/content/repositories/snapshots</url> 
        <releases> 
            <enabled>false</enabled> 
        </releases> 
        <snapshots> 
            <enabled>true</enabled> 
        </snapshots> 
    </pluginRepository> 
</pluginRepositories>
```
