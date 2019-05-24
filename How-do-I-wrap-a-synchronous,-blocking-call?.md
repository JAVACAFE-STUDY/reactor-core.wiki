애플리케이션에서 사용하는 Source는 동기 방식(synchronous and blocking)일 수 있음

이럴때 Reactor에서는 다음과 같은 패턴을 적용:

```java
Mono blockingWrapper = Mono.fromCallable(() -> {
  return /* make a remote synchronous call */
})
blockingWrapper = blockingWrapper.subscribeOn(Schedulers.elastic());
```

1. `fromCallable` 을 이용하여 `Mono`를 생성
2. 동기 방식의 resource를 리턴
3. Schedulers.elastic()을 이용하여 subscription 할때 (dedicated) 싱글 스레드를 할당



> Source는 하나의 값을 리턴하기 때문에 Mono를 사용
>
> 다른 resource를 사용하지 않고,  blocking resource를 기다리는 전용 스레드를 만들기 위해 `Scheulder.elastic`을 사용