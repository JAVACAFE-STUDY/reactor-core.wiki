```java
Flux<String> flux =
Flux.<String>error(new IllegalArgumentException())
    .retryWhen(companion -> companion
    .zipWith(Flux.range(1, 4), 
          (error, index) -> { 
            if (index < 4) return index; 
            else throw Exceptions.propagate(error); 
          })
    );
```
- Trick one
1. zip과 range를 사용합니다. range는 재시도수 + 1의 범위를 사용합니다.   
2. zip 함수를 사용하면 원래 오류를 추적하면서 재시도 횟수를 계산할 수 있습니다.   
3. 3회 재시도를 허용하기 위해 4 이전의 index는 index값을 리턴합니다.   
4. 세번의 재시도 후에 원래 예외가 발생하며 error 시퀀스를 발생시키며 종료됩니다.   