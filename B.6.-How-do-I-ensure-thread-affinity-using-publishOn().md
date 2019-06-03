# B.6. How do I ensure thread affinity using `publishOn()`?

Schedulers에 설명 된대로 publishOn()을 사용하여 실행 컨텍스트를 전환 할 수 있습니다. publishOn 연산자는 아래 체인의 나머지 연산자가 실행되는 실행 컨텍스트에 영향을 주며, publishOn의 새로운 항목까지 영향을줍니다. 따라서 publishOn의 배치가 중요합니다.



예를 들어, 아래 예제에서 map()의 transform 메서드는 scheduler1의 작업자에서 실행되고 doOnNext()의 processNext 메서드는 scheduler2의 작업자에서 실행됩니다. 각 subscription은 자체 worker를 가지므로 해당 subscriber에게 푸시 된 모든 요소는 동일한 스레드에 의해 통지됩니다.



단일 스레드 스케줄러는 체인의 다른 단계 또는 다른 subscriber 대한 스레드 선호도를 보장하는 데 사용될 수 있습니다.

```java
EmitterProcessor<Integer> processor = EmitterProcessor.create();
processor.publishOn(scheduler1)
         .map(i -> transform(i))
         .publishOn(scheduler2)
         .doOnNext(i -> processNext(i))
         .subscribe();
```



> Note. 스레드 선호도란?
>
> 지정한 스레드에만 특정 작업이 동작하는 것을 보장하는 것을 말한다.