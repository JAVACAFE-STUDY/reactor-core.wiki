
### Reactor stack trace

```console
java.lang.IndexOutOfBoundsException: Source emitted more than one item
	at reactor.core.publisher.MonoSingle$SingleSubscriber.onNext(MonoSingle.java:129)
	at reactor.core.publisher.FluxFlatMap$FlatMapMain.tryEmitScalar(FluxFlatMap.java:445)
	at reactor.core.publisher.FluxFlatMap$FlatMapMain.onNext(FluxFlatMap.java:379)
	at reactor.core.publisher.FluxMapFuseable$MapFuseableSubscriber.onNext(FluxMapFuseable.java:121)
	at reactor.core.publisher.FluxRange$RangeSubscription.slowPath(FluxRange.java:154)
	at reactor.core.publisher.FluxRange$RangeSubscription.request(FluxRange.java:109)
	at reactor.core.publisher.FluxMapFuseable$MapFuseableSubscriber.request(FluxMapFuseable.java:162)
	at reactor.core.publisher.FluxFlatMap$FlatMapMain.onSubscribe(FluxFlatMap.java:332)
	at reactor.core.publisher.FluxMapFuseable$MapFuseableSubscriber.onSubscribe(FluxMapFuseable.java:90)
	at reactor.core.publisher.FluxRange.subscribe(FluxRange.java:68)
	at reactor.core.publisher.FluxMapFuseable.subscribe(FluxMapFuseable.java:63)
	at reactor.core.publisher.FluxFlatMap.subscribe(FluxFlatMap.java:97)
	at reactor.core.publisher.MonoSingle.subscribe(MonoSingle.java:58)
	at reactor.core.publisher.Mono.subscribe(Mono.java:3096)
	at reactor.core.publisher.Mono.subscribeWith(Mono.java:3204)
	at reactor.core.publisher.Mono.subscribe(Mono.java:3090)
	at reactor.core.publisher.Mono.subscribe(Mono.java:3057)
	at reactor.core.publisher.Mono.subscribe(Mono.java:3029)
	at reactor.guide.GuideTests.debuggingCommonStacktrace(GuideTests.java:995)
```

1. `IndexOutOfBoundsException` 예외 발생: "source emitted more than one item"
2. 스택에 `MonoSingle` 있으니 source는 Flux/Mono로 추측 가능
   - `Mono#single` operator의 Javadoc을 보게되면 오직 하나의 element만 발행하게 되어있지만, 규악을 위반
3. 별로 도움이 되지 않음
4. MonoSingle, FluxFlatMap, FluxRange가 포함되어 있음.
    - range().flatmap().single() chain?
5. 마지막 line을 보게되면 사용자의 code 부분을 확인
    - 소스 파일로 이동 
6. ```java
    toDebug.subscribe(System.out::println, Throwable::printStackTrace);
    ```
    - subscription 시점에는 Flux가 선언되지 않았기에 소스 파일의 변수 선언부로 이동
7.  ```java
    public Mono<String> toDebug; //please overlook the public class attribute
    ```
    - 변수가 선언된 위치에서 인스턴스화 되지 않음
8. 인스턴스 생성 위치를 찾아 이동...

**어디에서 특정 연산자가 추가가 되었나 확인이 어려움**