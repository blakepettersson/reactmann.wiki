reactmann
========

reactmann is the reactive way to monitor your apps. Built on top of [rxjava] and the [Riemann] protocol to make monitoring suck less.

Usage
--------------

The simplest way to get started, assuming you're using Maven, is to use the java archetype.

```sh
mvn archetype:generate                                  \
  -DarchetypeGroupId=com.github.blakepettersson         \
  -DarchetypeArtifactId=reactmann-java-archetype        \
  -DarchetypeVersion=0.5-preview                        \
  -DgroupId={your group id}                             \
  -Dversion={your version}                              \
  -DartifactId={your artifact id}
```

This will generate a Maven project with a basic verticle, and a main class to run it from an IDE if desired.

In BasicVerticle.java, the generated file looks like this:

```java
public class BasicVerticle extends RiemannVerticle {
    private final Logger log = LoggerFactory.getLogger(BasicVerticle.class);

    @Override
    public void observeStream(Observable<Event> events) {
        events.subscribe(e -> {
            log.info(e);
        });
    }
}
```

To try this out, cd into the project directory and compile it.

```sh
mvn package
java -jar target/{your artifact id}-{your version}-fat.jar
```

This will start up the Reactmann service. A simple way to see if this actually works would be to start up riemann-health.
This tool requires Ruby and Rubygems to be installed first. Open up another terminal and try it out.

```sh
gem install riemann-tools
```

After this step, riemann-health will be available on your PATH. Running it is as simple as

```sh
riemann-health
```

This tool will post to localhost:5555 by default, and you should see incoming events being posted on stdout where the jar is running.

What now?
--------------

In order to truly understand what can be done in reactmann you will need to understand what can be done in [rxjava]. The example below shows how reactmann can react on state changes for any host that pushes events to the reactmann server.

```java
public class BasicVerticle extends RiemannVerticle {
    private final Logger log = LoggerFactory.getLogger(BasicVerticle.class);

    @Override
    public void observeStream(Observable<Event> events) {
        events
            .doOnNext(e -> index(e))
            .groupBy(Event::getHost)
            .flatMap(o -> o.startWith(Event.builder().withState("ok").build()).distinctUntilChanged(Event::getState).skip(1))
            .subscribe(e -> {
                // Do stuff here
            });
    }
}
```

The `doOnNext` part will add an Event to the index, which basically is a Map, keyed by host and service, that will emit an expired Event after a given TTL. This is how reactmann determines whether a host is down or otherwise unresponsive.

`groupBy` breaks down the event stream per host, and `flatMap` will merge each stream back into a single stream. 

In order to not get notified when a host starts pushing events (unless something bad actually has happened), we will start each observable off with a single event that has an "ok" state (the `o.startWith` part) and then skip that entry.


[Riemann]:http://riemann.io
[rxjava]:https://github.com/ReactiveX/RxJava/wiki