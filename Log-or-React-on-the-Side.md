- 오류가 계속 전달되길 원하지만 시퀀스를 수정하지 않고 계속 반응하려면 (예를 들어 로깅) doOnError 연산자가 있습니다.
> 이것은 캐치 후 에러 메시지를 로깅후 다시 던지는 패턴과 같습니다.

```java
try {
  return callExternalService(k);
}
catch (RuntimeException error) {
  //make a record of the error
  log("uh oh, falling back, service failed for key " + k);
  throw error;
}
```

[doOnError 마블 다이어그램](https://github.com/reactor/reactor-core/blob/master/reactor-core/src/main/java/reactor/core/publisher/doc-files/marbles/doOnErrorForFlux.svg)

- doOnError 연산자와 doOn 접두어가 붙은 모든 연산자는 때로는 "side-effect"를 부릅니다.
- 시퀀스 이벤트를 수정하지 않고 내부를 들여다 볼 수 있습니다.

> 예제
```java
LongAdder failureStat = new LongAdder();
Flux<String> flux =
Flux.just("unknown")
    .flatMap(k -> callExternalService(k) // 1
        .doOnError(e -> {
            failureStat.increment(); 
            log("uh oh, falling back, service failed for key " + k); // 2
        }) // 3
        
    );
```
1. callExternalService 호출시 에러 발생
2. doOnError에서 로깅과 오류 통계값을 증가시키고 
3. 여기서 오류 복구 연산자(onErrorResume 등등)를 사용하지 않으면 오류가 발생하여 종료됩니다.
