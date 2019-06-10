- I want to connect multiple **Subscriber** to a **Flux**:

and decide when to trigger the source with **connect()**: **publish()** (returns a **ConnectableFlux**)
```java
Flux<Integer> source = Flux.range(1, 3)
                           .doOnSubscribe(s -> System.out.println("subscribed to source"));

ConnectableFlux<Integer> co = source.publish();

co.subscribe(System.out::println, e -> {}, () -> {});
co.subscribe(System.out::println, e -> {}, () -> {});

System.out.println("done subscribing");
Thread.sleep(500);
System.out.println("will now connect");

co.connect();
```

and trigger the source immediately (late subscribers see later data): **share()**

```java
share() == publish.refCount();
```

and permanently connect the source when enough subscribers have registered: **.publish().autoConnect(n)**

```java
Flux<Integer> source = Flux.range(1, 3)
                           .doOnSubscribe(s -> System.out.println("subscribed to source"));

Flux<Integer> autoCo = source.publish().autoConnect(2);

autoCo.subscribe(System.out::println, e -> {}, () -> {});
System.out.println("subscribed first");
Thread.sleep(500);
System.out.println("subscribing second");
autoCo.subscribe(System.out::println, e -> {}, () -> {});
```

and automatically connect and cancel the source when subscribers go above/below the threshold: **.publish().refCount(n)**

```

```

…​but giving a chance for new subscribers to come in before cancelling: **.publish().refCountGrace(n, Duration)**

```
```

- I want to cache data from a Publisher and replay it to later subscribers:

up to n elements: **cache(int)**

caching latest elements seen within a Duration (Time-To-Live): **cache(Duration)**

…​but retain no more than n elements: **cache(int, Duration)**

but without immediately triggering the source: **Flux#replay** (returns a ConnectableFlux)