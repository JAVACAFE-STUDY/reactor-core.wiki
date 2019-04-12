
The last parallel to draw with imperative programming is the cleaning up that can be done either via a "Use of the finally block to clean up resources" or a "Java 7 try-with-resource construct", both shown below:

> Imperative use of finally
```java
Stats stats = new Stats();
stats.startTimer();
try {
  doSomethingDangerous();
}
finally {
  stats.stopTimerAndRecordTiming();
}
```
> Imperative use of try-with-resource
```java
try (SomeAutoCloseable disposableInstance = new SomeAutoCloseable()) {
  return disposableInstance.toString();
}
```

- Reactor에서는 doFinally와 using을 이용하여 위에 예제와 동일한 기능을 사용할 수 있습니다.

#### doFinally

- doFinally는 시퀀스가 끝나거나(with onComplete or onError) 취소 될 때 실행 되기 원할 경우 사용됩니다.
- [doFinally 마블 다이어그램](https://github.com/reactor/reactor-core/blob/master/reactor-core/src/main/java/reactor/core/publisher/doc-files/marbles/doFinallyForFlux.svg)
> Reactive finally: doFinally()
```java
Stats stats = new Stats();
LongAdder statsCancel = new LongAdder();

Flux<String> flux =
Flux.just("foo", "bar")
    .doOnSubscribe(s -> stats.startTimer())
    .doFinally(type -> {  // 1
        stats.stopTimerAndRecordTiming(); // 2
        if (type == SignalType.CANCEL)  // 3
          statsCancel.increment();
    })
    .take(1); // 4
``` 

1. doFinally consumes a SignalType for the type of termination.
2. Similarly to finally blocks, we always record the timing.
3. Here we also increment statistics in case of cancellation only.
4. take(1) will cancel after 1 item is emitted.


On the other hand, using handles the case where a Flux is derived from a resource, and that resource must be acted upon whenever processing is done. Let’s replace the AutoCloseable interface of "try-with-resource" with a Disposable:

> The Disposable resource
```java
AtomicBoolean isDisposed = new AtomicBoolean();
Disposable disposableInstance = new Disposable() {
    @Override
    public void dispose() {
        isDisposed.set(true); 
    }

    @Override
    public String toString() {
        return "DISPOSABLE";
    }
};
```

#### using

- "try-with-resource" 패턴과 비슷
- [using 마블 다이어그램]( https://github.com/reactor/reactor-core/blob/master/reactor-core/src/main/java/reactor/core/publisher/doc-files/marbles/usingForFlux.svg)

> Reactive try-with-resource: using()
```
Flux<String> flux =
Flux.using(
        () -> disposableInstance,  // 1
        disposable -> Flux.just(disposable.toString()),  // 2
        Disposable::dispose  // 3
);
```

1. 첫번째 람다는 리소스를 생성합니다. 여기서 mock Disposable을 리턴합니다.
2. 두번째 람다는 리소스를 처리하여 Flux<T>로 리턴합니다.
3. 세번째 람다는 2번에서 만들어진 Flux가 종료되거나 취소될때 호출하여 리소스를 정리합니다.
4. 구독과 시퀀스 실행 후, isDisposed 값은 true가 됩니다.
