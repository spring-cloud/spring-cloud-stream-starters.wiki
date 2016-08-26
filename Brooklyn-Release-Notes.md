This page contains release notes for the Brooklyn release train of Spring Cloud Stream.

## Upgrading from Spring Cloud Stream 1.0

This section contains information about the steps necessary to take 

### Use the release Train BOM

The most important aspect of upgrading from Spring Cloud Stream 1.0 is the switch from a monolithic release to a release train.

The following components are part of the release train:

* Spring Cloud Stream 1.1.0.M1 - includes the core components and Binder SPI
* Spring Cloud Stream Kafka Binder 1.1.0.M1
* Spring Cloud Stream Rabbit Binder 1.1.0.M1

The preferred usage for the release train is by adding `spring-cloud-stream-dependencies` as part of the `dependencyManagement` section of your POM (or by using the dependency management gradle plugin).

```
<dependencyManagement>
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-stream-dependencies</artifactId>
    <version>Brooklyn.M1</version>                                 
    <scope>import</scope>                                 
    <type>pom</type>
  </dependency>
</dependencyManagement>
```

Spring Cloud Stream is also part of the Camden release train of Spring Cloud, so you can use the Camden BOM as well.

```
<dependencyManagement>
  <dependencies>
     <dependency>
       <groupId>org.springframework.cloud</groupId>
       <artifactId>spring-cloud-dependencies</artifactId>
       <version>Camden.BUILD-SNAPSHOT</version>
       <type>pom</type>
       <scope>import</scope>
     </dependency>
  </dependencies>
</dependencyManagement>
```

### New and changed behaviour

#### Auto-startup

Spring Cloud Stream applications will not start up contexts automatically anymore.
Should you need to do so, you can always start the context returned by `SpringApplication.run()` or use `SmartLifecycle` beans for auto-startup.
