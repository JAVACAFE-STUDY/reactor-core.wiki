`StepVerifier`는 필요한 실제 실행 시간을 테스트하기 위해 time-based `operator`와 함께 사용

### `StepVerifier.withVirtualTime` 빌더를 이용할 경우
```java
StepVerifier.withVirtualTime(() -> Mono.delay(Duration.ofDays(1)))
//... continue expectations here
```

시간을 다룰 때 사용하는 expectation 메소드
- thenAwait(Duration)
  - 스텝의 평가를 일시 중지 (몇개의 signal이 발생하거나 지연될 수 있음)
- expectNoEvent(Duration)
  - 주어진 시간 동안 시퀀스는 play될 수는 있지만, 그 시간동안 signal이 발생하면 테스트는 실패

위 두방법 모두 classic mode에서 스레드를 일시 중지하고 가상 시간을 수행

```java
StepVerifier.withVirtualTime(() -> Mono.delay(Duration.ofDays(1)))
    .expectSubscription()
    .expectNoEvent(Duration.ofDays(1))
    .expectNext(0L)
    .verifyComplete();
```
> `expectNoEvent`는 `subscription`을 event로 판단하기 때문에 `expectSubscription().expectNoEvent(duration)`로 사용