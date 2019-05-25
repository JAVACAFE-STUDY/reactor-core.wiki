Reactor 연산자는 데코레이터 패턴을 사용

>  소스 시퀀스를 랩핑하고 동작을 추가하는 다른 인스턴스를 반환

**연산자를 호출하는 가장 좋은 방법은 호출을 연결 (chaining) 것**



### wihout chaining (incorrect)

```java
Flux<String> flux = Flux.just("foo", "chain");
flux.map(secret -> secret.replaceAll(".", "*")); // The result isn't attatched to the flux variable.
flux.subscribe(next -> System.out.println("Received: " + next));
```

```console
Received: foo
Received: chain
```

### without chaining (correct)

```java
Flux<String> flux = Flux.just("foo", "chain");
flux = flux.map(secret -> secret.replaceAll(".", "*"));
flux.subscribe(next -> System.out.println("Received: " + next));
```

### with chaining(best)

```java
Flux<String> secrets = Flux
	.just("foo", "chain")
  .map(secret -> secret.replaceAll(".", "*"))
  .subscribe(next -> System.out.println("Received " + next));
```

```console
Received: ***
Received: *****
```

