- 명령형 프로그래밍에서는 마지막에 finally 블럭을 사용하여 리소스 정리, Java 7의 try-with-resource 구성을 이용해 마지막 정리 작업을 할 수있습니다.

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

1. doFinally에서는 종료될 때 SignalType의 타입을 소비한다.
2. finally 블록과 마찬가지로 Stats의 stopTimerAndRecordTiming() 메소드를 실행합니다. 
3. SignalType이 CANCEL일 경우에만 통계값을 증가 시킵니다.
4. take(1)은 취소 후 다음 1개의 item으 방출합니다.



#### using

On the other hand, using handles the case where a Flux is derived from a resource, and that resource must be acted upon whenever processing is done. 
- [using 마블 다이어그램](https://github.com/reactor/reactor-core/blob/master/reactor-core/src/main/java/reactor/core/publisher/doc-files/marbles/usingForFlux.svg)


"try-with-resource"에서 AutoCloseable 인터페이스를 Disposable로 변경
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

- "try-with-resource" 패턴과 비슷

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
