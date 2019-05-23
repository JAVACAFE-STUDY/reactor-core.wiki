Reactor에는 다양한 상황에서 Reactor 연산자에 의해 설정 가능한 콜백의 카테고리가 존재
`Hooks` 클래스에 모두 설정되어으며 세 가지로 나뉘어짐

- Dropping Hooks
- Internal Error Hook
- Assembly Hooks

## Dropping Hooks

연산자(Operator)가 리액티브 스트림 스펙을 준수하지 않았을 때, Dropping hooks가 발생

- 일반적인 실행 경로(방식)를 벗어난 에러
  - `OnError`를 통해 전파 되지 않음 
  - 예를들면, `Publisher`가 `onCompleted`를 이미 호출 된 후에 `onNext`를 호출하는 경우 -> `onNext`의 입력 값은 **drop**
- `onNextDropped`과 `onErrorDropped`를 이용하여 전역 `Consumer`를 제공 가능
  - 예를들면, drop된 값을 logging하고 해당 값과 연관된 리소스 정리(cleanup) 가능
- 행에 두번 Hook를 설정하는 것은 부가적인 부분으로, 제공하는 모든 `Consumer`가 호출 됨
  - Hooks.restOn*Dropped() 메소드를 이용하여 Hook를 기본 값으로 다시 설정 가능

## Internal Error Hook

`onOperatorError`는 `onNext`, `onError` 및 `onComplete` 메서드를 실행하는 동안 예기치 않은 Exception이 throw 될 때 연산자에 의해 호출

- 일반적인 실행 경로(방식)에서 발생한 에러
  - `OnError`를 통해 전파 
  - 예를들면, map 연산자에서 _divide by zero_와 같은 `Exception`을 throw
- 먼저 `onOperatorError`를 통해 `Exception`을 전달
  - Hook을 이용하여 error를 검사하고 Exception을 변경할 수 있음
- `onOperatorError` hook은 여러 번 설정이 가능 
- 기본 Hook 동작은 `Hooks.resetOnOperatorError()`를 사용하여 완전히 재설정되거나 `Hooks.resetOnOperatorError(String)`을 사용하여 특정 키에 대해서만 부분적으로 재설정 

## Assembly Hooks

연산자(Operator) 체인에서 어셈블(인스턴스화) 될때 Assembly hooks가 발생

- `onEachOperator`는 연산자 마다  다른 `Publisher`를 반환하여 체인에서 조립된 각 연산자를 동적으로 변경 가능
- `onLastOperator`는 비슷하지만  `subscription` 호출 전에 마지막 연산자에서만 호출
- `onOperatorError`와 같이 hook을 여러 번 설정을 할 수 있고, 특정 키로 식별이 가능



## Hook Presets

Hooks 유틸리티 클래스는 몇 가지 사전 설정된 Hook를 제공

##### onNextDroppedFail()

- `onNextDropped`는 `Exceptions.failWithCancel()` 예외를 throw하는 데 사용
- DEBUG 레벨에서 삭제 된 값을 로깅하는 것이 기본값
- 이전 동작 방식으로 돌아가려면 `onNextDroppedFail()을 사용

##### OnOperatorDebug()

- Debug 모드를 활성화하는 메소드
- `onOperatorError` hook에 연결되고, `resetOnOperatorError()`호출하여 재설정
- 내부적으로 특정키를 사용하여 `resetOnOperatorDebug()`를 통해 독립적으로 재설정도 가능