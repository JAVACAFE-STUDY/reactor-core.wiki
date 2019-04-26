stacktrace가 경험이 어느정도 있는 사람에게는 정보를 전달할 수 있지만 이상적이지 않음

따라서, Reactor는 debugging 지향적인 assembly-time 수단을 제공
- 애플리케이션 시작시 (또는 Flux/Mono가 인스턴스화되기 전에) Hooks.onOperator 후크를 사용자 정의하여 수행

```java
Hooks.onOperatorDebug();
```

연산자 생성을 래핑하고, 스택 추적을 포착하여 Flux (및 Mono) 연산자 메서드 (체인에 어셈블링 된 위치)에 대한 호출 시작
> 연산자 chain이 선언 될 때 수행되므로 훅은 그 전에 활성화되어야하므로, 가장 안전한 방법은 응용 프로그램 시작시 바로 활성화

예외가 발생하면 실패한 operator는 캡처를 참조하여 stack에 추가

_다음으로는 stack trace가 **어떻게 다른지**와 **새로운 정보를 해석하는 방법**_