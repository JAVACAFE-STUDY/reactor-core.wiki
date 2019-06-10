- I want to create an erroring sequence: `error`…

  - …to replace the completion of a successful `Flux`: `.concat(Flux.error(e))`
    ![](https://github.com/reactor/projectreactor.io/blob/master/src/main/static/assets/img/marble/concat.png)
  - …to replace the **emission** of a successful `Mono`: `.then(Mono.error(e))`
    ![then](https://github.com/reactor/projectreactor.io/blob/master/src/main/static/assets/img/marble/then.png)
  - …if too much time elapses between onNexts: `timeout`
    ![sampletimeout](https://github.com/reactor/projectreactor.io/blob/master/src/main/static/assets/img/marble/sampletimeout.png)
  - …lazily: `error(Supplier<Throwable>)`
    ![fromsupplier](https://github.com/reactor/projectreactor.io/blob/master/src/main/static/assets/img/marble/fromsupplier.png)

- I want the try/catch equivalent of:

  - throwing: `error`

  - catching an exception:

    - and falling back to a default value: `onErrorReturn`

      ```java
      Flux.just(1, 2, 0)
          .map(i -> "100 / " + i + " = " + (100 / i)) //this triggers an error with 0
          .onErrorReturn("Divided by zero :("); // error handling example
      ```

      

    - and falling back to another `Flux` or `Mono`: `onErrorResume`

      ```java
      String v1;
      try {
        v1 = callExternalService("key1");
      }
      catch (Throwable error) {
        v1 = getFromCache("key1");
      }
      
      String v2;
      try {
        v2 = callExternalService("key2");
      }
      catch (Throwable error) {
        v2 = getFromCache("key2");
      }
      ```

      ```java
      Flux.just("key1", "key2")
          .flatMap(k -> callExternalService(k) 
              .onErrorResume(e -> getFromCache(k)) 
          );
      ```

      

    - and wrapping and re-throwing: `.onErrorMap(t -> new RuntimeException(t))`

      ```java
      Flux.just("timeout1")
          .flatMap(k -> callExternalService(k))
          .onErrorMap(original -> new BusinessException("oops, SLA exceeded", original));
      ```

      

  - the finally block: `doFinally`

    ```java
    Stats stats = new Stats();
    LongAdder statsCancel = new LongAdder();
    
    Flux<String> flux =
    Flux.just("foo", "bar")
        .doOnSubscribe(s -> stats.startTimer())
        .doFinally(type -> { // doFinally consumes a SignalType for the type of termination.
            stats.stopTimerAndRecordTiming(); // Similarly to finally blocks, we always record the timing.
            if (type == SignalType.CANCEL) // Here we also increment statistics in case of cancellation only.
              statsCancel.increment();
        })
        .take(1); // take(1) will cancel after 1 item is emitted.
    ```

    

  - the using pattern from Java 7: `using` factory method

    ```java
    Flux<String> flux =
    Flux.using(
            () -> disposableInstance, // The first lambda generates the resource. Here we return our mock Disposable.
            disposable -> Flux.just(disposable.toString()), // The second lambda processes the resource, returning a Flux<T>.
            Disposable::dispose // The third lambda is called when the Flux from 2) terminates or is cancelled, to clean up resources.
    );
    // After subscription and execution of the sequence, the isDisposed atomic boolean would become true.
    ```

    

- I want to recover from errors…

  - by falling back:

    - to a value: `onErrorReturn`

      ```java
      try {
        return doSomethingDangerous(10);
      }
      catch (Throwable error) {
        return "RECOVERED";
      }
      ```

      ```java
      Flux.just(10)
          .map(this::doSomethingDangerous)
          .onErrorReturn("RECOVERED");
      ```

    - to a `Publisher` or `Mono`, possibly different ones depending on the error: `Flux#onErrorResume` and `Mono#onErrorResume`

      ```java
      Flux.just("timeout1", "unknown", "key2")
          .flatMap(k -> callExternalService(k)
              .onErrorResume(error -> { 
                  if (error instanceof TimeoutException) 
                      return getFromCache(k);
                  else if (error instanceof UnknownKeyException)  
                      return registerNewEntry(k, "DEFAULT");
                  else
                      return Flux.error(error); 
              })
          );
      ```

      

  - by retrying: `retry`

    - …triggered by a companion control Flux: `retryWhen`

      ```java
      Flux<String> flux = Flux
          .<String>error(new IllegalArgumentException()) // This continuously produces errors, calling for retry attempts.
          .doOnError(System.out::println) // doOnError before the retry will let us log and see all failures.
          .retryWhen(companion -> companion.take(3)); // Here, we consider the first 3 errors as retry-able (take(3)) and then give up.
      ```

      

    - … using a standard backoff strategy (exponential backoff with jitter): `retryBackoff`

      ```
      retry attempts with a growing delay between each of the attempts
      Since 3.2.0.RELEASE, Reactor comes with such a retry baked in: Flux.retryBackoff.
      ```

      

- I want to deal with backpressure "errors"[[2](https://projectreactor.io/docs/core/release/reference/index.html#_footnotedef_2)]…

  - by throwing a special `IllegalStateException`: `Flux#onBackpressureError`
    ![onbackpressureerror](https://github.com/reactor/projectreactor.io/blob/master/src/main/static/assets/img/marble/onbackpressureerror.png)
  - by dropping excess values: `Flux#onBackpressureDrop`
    ![onbackpressuredrop](https://github.com/reactor/projectreactor.io/blob/master/src/main/static/assets/img/marble/onbackpressuredrop.png)
    - …except the last one seen: `Flux#onBackpressureLatest`
      ![onbackpressurelatest](https://github.com/reactor/projectreactor.io/blob/master/src/main/static/assets/img/marble/onbackpressurelatest.png)
  - by buffering excess values (bounded or unbounded): `Flux#onBackpressureBuffer`
    ![onbackpressurebuffer](https://github.com/reactor/projectreactor.io/blob/master/src/main/static/assets/img/marble/onbackpressurebuffer.png)
    - …and applying a strategy when bounded buffer also overflows: `Flux#onBackpressureBuffer` with a `BufferOverflowStrategy`