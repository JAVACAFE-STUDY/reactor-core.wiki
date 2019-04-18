일반적으로 Flux 또는 Mono를 이용하여 React 시퀀스를 정의하고 이를 subscribe 했을 때 어떻게 동작하나 테스트

예를들면,
 - 예상되는 다음 이벤트?
 - Flux에서 발행하는 특정 값?
 - 300ms 동안 아무것도 하지 않는지?

이러한 모든 것들을 `StepVerifier` API를 이용하여 테스트 할 수 있음

```java
public <T> Flux<T> appendBoomError(Flux<T> source) {
    return source.concatWith(Mono.error(new IllegalArgumentException("boom")));
}

@Test
public void verify() {
    Flux<String> source = Flux.just("foo", "bar"); // 1

    StepVerifier.create( // 2
            appendBoomError(source)) // 3 
            .expectNext("foo") // 4
            .expectNext("bar")
            .expectErrorMessage("boom") // 5
            .verify(); // 6
}
```
1. Since our method needs a source Flux, define a simple one for testing purposes.
2. Create a StepVerifier builder that wraps and verifies a Flux.
3. Pass the Flux to be tested (the result of calling our utility method).
4. The first signal we expect to happen upon subscription is an onNext, with a value of foo.
5. The last signal we expect to happen is a termination of the sequence with an onError. The exception should have boom as a message.
6. It is important to trigger the test by calling verify().


### Better identifying test failures

StepVerifier는 fail이 발생하였을 때, 어느 expecation 단계에서 fail이 발생하였는지 더 정확히 파악하기 위한 방법을 제공

* **as(String)**: 예측(expectation) 실패시, error messages에 설명을 작성(expect* 메소드 다음에 사용)

* **StepVerifierOptions.create().scenarioName(String)**: 예측(expectation) 실패시, 실패한 예측에 대한 시나리오 이름을 작성