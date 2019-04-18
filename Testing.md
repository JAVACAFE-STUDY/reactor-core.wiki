Reactor는 **reactor-core** 프로젝트의 `reactor-test` artifact를 통해 테스트를 위한 기능들을 제공

## 설정
```xml
<dependency>
    <groupId>io.projectreactor</groupId>
    <artifactId>reactor-test</artifactId>
    <scope>test</scope>
    
</dependency>
```
```gradle
dependencies {
   testCompile 'io.projectreactor:reactor-test'
}
```

## 주사용 방식 3가지
1. step-by-step으로 주어진 시나리오를 `StepVerifier`를 이용하여 테스트
2. 각종 operator가 생성하는 데이터를 검증하기 위해 `TestPublisher`를 이용하여 테스트
3. 테스트를 위한 Publisher를 이용해 Subscribe이 된 것처럼 테스트를 할 수 있음