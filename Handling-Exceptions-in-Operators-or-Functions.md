## Checked Exception VS Unchecked Exception

![](http://cfile23.uf.tistory.com/image/25074D4F528AEAA33ABD9D)

### 1. Checked Exception

* `RuntimeException`을 상속하지 않는 `Exception`
* **checked Exception**이 발생할 수 있는 메소드를 사용할 경우, 복구가 가능한(이상없이 프로세스가 흘러가게) `Exception`이기 때문에 **반드시 예외를 처리하는 코드를 작성**해야 함
*  `catch`문으로 `Exception`를 잡든, `throws`를 이용해 자신을 호출한 클래스(메소드)로 `Exception`을 던지는 방법으로 해결해야 하는데, 이를 해결하지 않으면 컴파일 에러가 발생
* 대표적으로는 `IOException`이나 `SQLException` 등이 존재

### 2. Unchecked Exception

* `RuntimeException`을 상속한 `Exception`
* 명시적으로 예외처리를 강제하지 않음
* `catch`문으로 잡거나, `throws`로 선언하지 않아도 되고, **unchecked exception**은 프로그램에 오류가 있을 때 발생하도록 의도된 것들
* 대표적으로는 `NullPointerException`이나 `IllegalArgumentException` 등이 존재

## Reactor의 Error handling

* Operator는 잠재적으로 **Exception**를 발생시킬 수 있음
* Operator는 사용자가 정의한 **Fail**을 발생 시킬 수 있음

따라서, 모든 Operator는 Error handling 하기위한 방식을 제공

### Error Handling 방법

1. `Exception`을 catch하고 복구하여 자연스럽게 다음으로 넘어간다.
2. `Exception`을 catch하고 unchecked exception으로 wrapping한 후, throw으로 던진다.
3. `Flux`로 리턴해야 할 경우, `Exception`을 wrappring하여 error-producing한다.
  
  ```Flux: return Flux.error(checkedException)```
  
### Reactor에는 checked exception을 wrapping 할 수 있는 Exceptions utility를 제공
* Exceptions.propagate
  * `RuntimeException`은 wrapping 할 수 없음
* Exceptions.unwrap
  * wrapping한 `Exception`의 원래 값을 확인

#### 예제
```java
public String convert(int i) throws IOException {
    if (i > 3) {
        throw new IOException("boom " + i);
    }
    return "OK " + i;
}
```
위 메소드를 `map` operator에서 사용하고자 하는 경우
* `map` function은 re-throw 할수 없기 때문에 `RuntimeException`으로 map의 onError 메소드에 전달

```java
Flux<String> converted = Flux
    .range(1, 10)
    .map(i -> {
        try { return convert(i); }
        catch (IOException e) { throw Exceptions.propagate(e); }
    });
```

subsribe할 때 전달받은 exception을 다시 원래의 exception으로 되돌려 상황에 맞게 에러 처리

```java
converted.subscribe(
    v -> System.out.println("RECEIVED: " + v),
    e -> {
        if (Exceptions.unwrap(e) instanceof IOException) {
            System.out.println("Something bad happened with I/O");
        } else {
            System.out.println("Something bad happened");
        }
    }
);
```

#### Unchecked Exception 발생시 Operator 중단

```java
Flux.just("foo", "bar")
    .map(s -> { throw new IllegalArgumentException(s); })
    .subscribe(v -> System.out.println("GOT VALUE"),
               e -> System.out.println("ERROR: " + e));
```

```console
ERROR: java.lang.IllegalArgumentException: foo
```

> Internally, there are also cases where an unchecked exception still cannot be propagated (most notably during the subscribe and request phases), due to concurrency races that could lead to double onError or onComplete conditions. When these races happen, the error that cannot be propagated is "dropped". These cases can still be managed to some extent via customizable hooks, see Dropping Hooks.