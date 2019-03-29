## RX Java

**BackpressureMode.NONE** 
> to apply no backpressure. If the stream can’t keep up, may throw a `MissingBackpressureException` or `IllegalStateException`.

**BackpressureMode.ERROR** 
> emits a `MissingBackpressureException` if the downstream can't keep up.

**BackpressureMode.DROP** 
> Drops the incoming onNext value if the downstream can't keep up.

**BackpressureMode.LATEST** 
> Keeps the latest onNext value and overwrites it with newer ones until the downstream can consume it.

## Reactor

- Subscribe 방식
  ![](https://tech.io/servlet/fileservlet?id=26381655039806)
  - Subscriber는 Publisher에게 `request`를 보냄
```java
ArrayList<Integer> elements = new ArrayList<Integer>();

Flux.just(1, 2, 3, 4)
	.log()
	.subscribe(new Subscriber<Integer>() {
		private Subscription s;
		int onNextAmount;

		@Override
		public void onSubscribe(Subscription s) {
			this.s = s;
			s.request(2);
		}

		@Override
		public void onNext(Integer integer) {
			elements.add(integer);
			onNextAmount++;
			if (onNextAmount % 2 == 0) {
				s.request(2);
			}
		}

		@Override
		public void onError(Throwable t) {}

		@Override
		public void onComplete() {}
	});
```
```console
23:33:37.415 [main] DEBUG reactor.util.Loggers$LoggerFactory - Using Slf4j logging framework
23:33:37.434 [main] INFO reactor.Flux.Array.1 - | onSubscribe([Synchronous Fuseable] FluxArray.ArraySubscription)
23:33:37.437 [main] INFO reactor.Flux.Array.1 - | request(2)
23:33:37.438 [main] INFO reactor.Flux.Array.1 - | onNext(1)
23:33:37.438 [main] INFO reactor.Flux.Array.1 - | onNext(2)
23:33:37.438 [main] INFO reactor.Flux.Array.1 - | request(2)
23:33:37.438 [main] INFO reactor.Flux.Array.1 - | onNext(3)
23:33:37.438 [main] INFO reactor.Flux.Array.1 - | onNext(4)
23:33:37.438 [main] INFO reactor.Flux.Array.1 - | request(2)
23:33:37.439 [main] INFO reactor.Flux.Array.1 - | onComplete()
```

Terms 정의 필요
- Demand
- Pending request
- Prefetch
- consumer에 pressure가 가해질 경우 
