### I want to connect multiple **Subscriber** to a **Flux**:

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
```java
Flux<Integer> p = Flux.range(1, 5).publish().refCount(2);

System.out.println("Subscribe 1");
p.subscribe(System.out::println);
Thread.sleep(2000);

System.out.println("Subscribe 2");
p.subscribe(System.out::println);

Thread.sleep(2000);

System.out.println("Subscribe 3");
p.subscribe(System.out::println);
Thread.sleep(2000);

System.out.println("Subscribe 4");
p.subscribe(System.out::println);
```

…​but giving a chance for new subscribers to come in before cancelling: **.publish().refCountGrace(n, Duration)**


### I want to cache data from a Publisher and replay it to later subscribers:

up to n elements: **cache(int)**
```java
Flux<Integer> flux =
        Flux.create(emitter -> {
            for(int i = 0; i < 100; i++) 
                emitter.next(i);
            emitter.complete();

        }, FluxSink.OverflowStrategy.LATEST);

Flux connectable = flux.cache(3);

connectable.subscribe(x -> System.out.println("1st " + x));

Thread.sleep(1000);
connectable.subscribe(x -> System.out.println("2nd " + x));
```

caching latest elements seen within a Duration (Time-To-Live): **cache(Duration)**
```java
Flux<Integer> flux =
        Flux.create(emitter -> {
            for(int i = 0; i < 100; i++) {
                emitter.next(i);
                try {
                    Thread.sleep(100);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
            emitter.complete();

        }, FluxSink.OverflowStrategy.LATEST);

Flux connectable = flux.cache(Duration.ofMillis(1000));

connectable.subscribe(x -> System.out.println("1st " + x));
connectable.subscribe(x -> System.out.println("2nd " + x));
```

…​but retain no more than n elements: **cache(int, Duration)**
```java
Flux<Integer> flux =
        Flux.create(emitter -> {
            for(int i = 0; i < 100; i++) {
                emitter.next(i);
                try {
                    Thread.sleep(100);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
            emitter.complete();

        }, FluxSink.OverflowStrategy.LATEST);

Flux connectable = flux.cache(5, Duration.ofMillis(2000));

connectable.subscribe(x -> System.out.println("1st " + x));
connectable.subscribe(x -> System.out.println("2nd " + x));
```
but without immediately triggering the source: **Flux#replay** (returns a ConnectableFlux)
```java
Flux<Integer> flux =
                Flux.create(emitter -> {
                    for(int i = 0; i < 100; i++)
                        emitter.next(i);
                    emitter.complete();

                }, FluxSink.OverflowStrategy.LATEST);
        ConnectableFlux connectable = flux.replay();

        connectable.subscribe(x -> System.out.println("1st " + x));
        connectable.connect();

        Thread.sleep(1000);
        connectable.subscribe(x -> System.out.println("2nd " + x));
```