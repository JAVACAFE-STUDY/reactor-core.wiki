- Without modifying the final sequence, I want to:

  - get notified of / execute additional behavior [[1](https://projectreactor.io/docs/core/release/reference/index.html#_footnotedef_1)] on:

    - emissions: `doOnNext`

      ```java
      Function<Flux<String>, Flux<String>> filterAndMap =
      f -> f.filter(color -> !color.equals("orange"))
            .map(String::toUpperCase);
      
      Flux.fromIterable(Arrays.asList("blue", "green", "orange", "purple"))
      	.doOnNext(System.out::println)
      	.transform(filterAndMap)
      	.subscribe(d -> System.out.println("Subscriber to Transformed MapAndFilter: "+d));
      ```

      ![Transform Operator : encapsulate flows](https://raw.githubusercontent.com/reactor/reactor-core/v3.0.7.RELEASE/src/docs/marble/gs-transform.png)

    - completion: `Flux#doOnComplete`, `Mono#doOnSuccess` (includes the result if any)

    - error termination: `doOnError`

      ```java
      LongAdder failureStat = new LongAdder();
      Flux<String> flux =
      Flux.just("unknown")
          .flatMap(k -> callExternalService(k) 
              .doOnError(e -> {
                  failureStat.increment();
                  log("uh oh, falling back, service failed for key " + k); 
              })
              
          );
      ```

      

    - cancellation: `doOnCancel`

    - subscription: `doOnSubscribe`

      ```java
      Stats stats = new Stats();
      LongAdder statsCancel = new LongAdder();
      
      Flux<String> flux =
      Flux.just("foo", "bar")
          .doOnSubscribe(s -> stats.startTimer())
          .doFinally(type -> { 
              stats.stopTimerAndRecordTiming();
              if (type == SignalType.CANCEL) 
                statsCancel.increment();
          })
          .take(1); 
      ```

      

    - request: `doOnRequest`

      ```java
      Flux.range(1, 10)
          .doOnRequest(r -> System.out.println("request of " + r))
          .subscribe(new BaseSubscriber<Integer>() {
      
            @Override
            public void hookOnSubscribe(Subscription subscription) {
              request(1);
            }
      
            @Override
            public void hookOnNext(Integer integer) {
              System.out.println("Cancelling after having received " + integer);
              cancel();
            }
          });
      
      ------- log
      request of 1
      Cancelling after having received 1
      ```

      

    - completion or error: `doOnTerminate` (Mono version includes the result if any)

      - but **after** it has been propagated downstream: `doAfterTerminate`

    - any type of signal, represented as a `Signal`: `Flux#doOnEach`

    - any terminating condition (complete, error, cancel): `doFinally`

      ```java
      Stats stats = new Stats();
      LongAdder statsCancel = new LongAdder();
      
      Flux<String> flux =
      Flux.just("foo", "bar")
          .doOnSubscribe(s -> stats.startTimer())
          .doFinally(type -> { 
              stats.stopTimerAndRecordTiming();
              if (type == SignalType.CANCEL) 
                statsCancel.increment();
          })
          .take(1); 
      ```

      

  - log what happens internally: `log`

    ```java
    Flux<Integer> flux = Flux.range(1, 10)
                             .log()
                             .take(3);
    flux.subscribe();
    
    ------- log
    10:45:20.200 [main] INFO  reactor.Flux.Range.1 - | onSubscribe([Synchronous Fuseable] FluxRange.RangeSubscription) 
    10:45:20.205 [main] INFO  reactor.Flux.Range.1 - | request(unbounded) 
    10:45:20.205 [main] INFO  reactor.Flux.Range.1 - | onNext(1) 
    10:45:20.205 [main] INFO  reactor.Flux.Range.1 - | onNext(2)
    10:45:20.205 [main] INFO  reactor.Flux.Range.1 - | onNext(3)
    10:45:20.205 [main] INFO  reactor.Flux.Range.1 - | cancel() 
    ```

    

- I want to know of all events:

  - each represented as `Signal` object:
    - in a callback outside the sequence: `doOnEach`
    - instead of the original onNext emissions: `materialize`
      - …and get back to the onNexts: `dematerialize`
  - as a line in a log: `log`