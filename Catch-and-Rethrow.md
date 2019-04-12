#### 에러가 발생할 때 다른 Exception으로 다시 던지고 싶은경우에 사용
- 자바에서 에러를 캐치해 다른 Exception으로 감싸 다시 던지는 방식은 다음과 같습니다.

```java
try {
  return callExternalService(k);
}
catch (Throwable error) {
  throw new BusinessException("oops, SLA exceeded", error);
}
```

#### reactor에서 onErrorResume을 이용한 예제
- [onErrorResume 마블 다이어그램](https://github.com/reactor/reactor-core/blob/master/reactor-core/src/main/java/reactor/core/publisher/doc-files/marbles/onErrorResumeForFlux.svg)

> onErrorResume 함수 원형
```java
public final Flux<T> onErrorResume(Function<? super Throwable, ? extends Publisher<? extends T>> fallback) {
    return onAssembly(new FluxOnErrorResume<>(this, fallback));
}
```

> 예제
```java
Flux.just("timeout1")
    .flatMap(k -> callExternalService(k))
    .onErrorResume(original -> Flux.error(
            new BusinessException("oops, SLA exceeded", original))
    );
```

- onErrorMap을 이용해 좀더 쉽고 간결하게 사용 가능합니다.
- [onErrorMap 마블 다이어그램](https://github.com/reactor/reactor-core/blob/master/reactor-core/src/main/java/reactor/core/publisher/doc-files/marbles/onErrorMapForFlux.svg)
```java
Flux.just("timeout1")
    .flatMap(k -> callExternalService(k))
    .onErrorMap(original -> new BusinessException("oops, SLA exceeded", original));
```


