I want to transform existing data:

on a 1-to-1 basis (eg. strings to their length): map
```java
Flux.just(1, 2, 3, 4)
    .map((i) -> i.toString())
    .subscribe();
```

…​by just casting it: cast

```java
  Flux.just(1, 2, 3, 4)
      .cast(Number.class)
      .subscribe();
```

…​in order to materialize each source value’s index: Flux#index
```java
  Flux.range(0, 1000)
      .index((i, v) -> Tuples.of("#" + (i + 1), v));
      .subscribe(System.out::println);
```

on a 1-to-n basis (eg. strings to their characters): flatMap + use a factory method
```java
Flux.range(1, 1000)
    .flatMap(v -> Flux.range(v, 2))
    .subscribe(System.out::println);
```

on a 1-to-n basis with programmatic behavior for each source element and/or state: handle
```java
Flux.range(1, 5)
    .handle((v, s) -> s.next(v * 2))
    .subscribe(System.out::println);

```
running an asynchronous task for each source item (eg. urls to http request): flatMap + an async Publisher-returning method

…​ignoring some data: conditionally return a Mono.empty() in the flatMap lambda

…​retaining the original sequence order: Flux#flatMapSequential (this triggers the async processes immediately but reorders the results)


…​where the async task can return multiple values, from a Mono source: Mono#flatMapMany
```java 
Mono.just(1)
    .flatMapMany(f -> Mono.fromCallable(() -> 2))
```
I want to add pre-set elements to an existing sequence:

at the start: Flux#startWith(T...)
```java
Flux.just(1, 2).concatMap(Flux::just).startWith(Flux.just(3))
                .subscribe(System.out::println);
```
at the end: Flux#concatWith(T...)
```java
Flux.just(1, 2).concatMap(Flux::just).concatWith(Flux.just(3))
                .subscribe(System.out::println);
```

I want to aggregate a Flux: (the Flux# prefix is assumed below)

into a List: collectList, collectSortedList
```java
Flux.range(1, 10).collectList().subscribe(System.out::println);
Flux.range(1, 10).collectSortedList(Comparator.reverseOrder()).subscribe(System.out::println);
```
into a Map: collectMap, collectMultiMap
```java
Flux.just(new Pojo("test", 1L),
                new Pojo("test", 2L),
                new Pojo("test2", 3L))
                .collectMap(p -> p.id)
                .subscribe(System.out::println);

Flux.just(new Pojo("test", 1L),
                new Pojo("test", 2L),
                new Pojo("test2", 3L))
                .collectMultimap(p -> p.id)
                .subscribe(System.out::println);
```

into an arbitrary container: collect

into the size of the sequence: count

by applying a function between each element (eg. running sum): reduce

…​but emitting each intermediary value: scan

into a boolean value from a predicate:

applied to all values (AND): all

applied to at least one value (OR): any

testing the presence of any value: hasElements

testing the presence of a specific value: hasElement

I want to combine publishers…​

in sequential order: Flux#concat or .concatWith(other)

…​but delaying any error until remaining publishers have been emitted: Flux#concatDelayError

…​but eagerly subscribing to subsequent publishers: Flux#mergeSequential

in emission order (combined items emitted as they come): Flux#merge / .mergeWith(other)

…​with different types (transforming merge): Flux#zip / Flux#zipWith

by pairing values:

from 2 Monos into a Tuple2: Mono#zipWith

from n Monos when they all completed: Mono#zip

by coordinating their termination:

from 1 Mono and any source into a Mono<Void>: Mono#and

from n sources when they all completed: Mono#when

into an arbitrary container type:

each time all sides have emitted: Flux#zip (up to the smallest cardinality)

each time a new value arrives at either side: Flux#combineLatest

only considering the sequence that emits first: Flux#first, Mono#first, mono.or (otherMono).or(thirdMono), flux.or(otherFlux).or(thirdFlux)

triggered by the elements in a source sequence: switchMap (each source element is mapped to a Publisher)

triggered by the start of the next publisher in a sequence of publishers: switchOnNext

I want to repeat an existing sequence: repeat

…​but at time intervals: Flux.interval(duration).flatMap(tick -> myExistingPublisher)

I have an empty sequence but…​

I want a value instead: defaultIfEmpty

I want another sequence instead: switchIfEmpty

I have a sequence but I am not interested in values: ignoreElements

…​and I want the completion represented as a Mono: then

…​and I want to wait for another task to complete at the end: thenEmpty

…​and I want to switch to another Mono at the end: Mono#then(mono)

…​and I want to emit a single value at the end: Mono#thenReturn(T)

…​and I want to switch to a Flux at the end: thenMany

I have a Mono for which I want to defer completion…​

…​until another publisher, which is derived from this value, has completed: Mono#delayUntil(Function)

I want to expand elements recursively into a graph of sequences and emit the combination…​

…​expanding the graph breadth first: expand(Function)

…​expanding the graph depth first: expandDeep(Function)