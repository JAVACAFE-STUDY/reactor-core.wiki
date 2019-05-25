- Exponential backoff는 각 시도 사이에 증가하는 지연으로 재 시도를 생성하므로 소스 시스템에 과부하가 걸리지 않고 모든 충돌이 발생할 위험이 없습니다.    
소스가 오류를 생성하면 이미 불안정한 상태에 있으며 즉시 복구 할 가능성이 없다는 것입니다. 그래서 즉시 맹목적으로 다시 시도하면 또 다른 오류가 생겨 불안정성이 증가 할 것입니다.

- Since 3.2.0.RELEASE, Reactor comes with such a retry baked in: Flux.retryBackoff.

- For the curious, here is how to implement an exponential backoff with retryWhen that delays retries and increase the delay between each attempt (pseudocode: delay = attempt number * 100 milliseconds):

```java
Flux<String> flux =
Flux.<String>error(new IllegalArgumentException())
    .retryWhen(companion -> companion
        .doOnNext(s -> System.out.println(s + " at " + LocalTime.now())) // 1
        .zipWith(Flux.range(1, 4), (error, index) -> { // 2
          if (index < 4) return index;
          else throw Exceptions.propagate(error);
        })
        .flatMap(index -> Mono.delay(Duration.ofMillis(index * 100))) // 3
        .doOnNext(s -> System.out.println("retried at " + LocalTime.now())) // 4
    );
```

1. We log the time of errors.
2. We use the retryWhen + zipWith trick to propagate the error after 3 retries.
3. Through flatMap, we cause a delay that depends on the attempt’s index.
4. We also log the time at which the retry happens.

When subscribed to, this fails and terminates after printing out:

```
java.lang.IllegalArgumentException at 18:02:29.338
retried at 18:02:29.459 // 1
java.lang.IllegalArgumentException at 18:02:29.460
retried at 18:02:29.663 // 2
java.lang.IllegalArgumentException at 18:02:29.663
retried at 18:02:29.964 // 3
java.lang.IllegalArgumentException at 18:02:29.964
```

1. first retry after about 100ms
2. second retry after about 200ms
3. third retry after about 300ms