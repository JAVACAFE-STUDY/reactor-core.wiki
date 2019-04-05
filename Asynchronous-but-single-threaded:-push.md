- `create`과 동일하게 비동기와 backpressure를 관리할 수 있음
- `generate`과 동일하게 오직 하나의 아이템만 발행(싱글 쓰레드만 처리 가능)

## 마블 다이어그램

![](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/push.svg)
[이미지 안보일 경우 클릭](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/push.svg)

## 함수 원형

```java
public static <T> Flux<T> push(Consumer<? super FluxSink<T>> emitter) {
	return onAssembly(new FluxCreate<>(emitter, OverflowStrategy.BUFFER, FluxCreate.CreateMode.PUSH_ONLY));
}
```

## 예제

```java
Flux<String> bridge = Flux.push(sink -> {
    myEventProcessor.register(
      new SingleThreadEventListener<String>() { // Bridge to the SingleThreadEventListener API

        public void onDataChunk(List<String> chunk) {
          for(String s : chunk) {
            sink.next(s); // Events are pushed to the sink using next from a single listener thread.
          }
        }

        public void processComplete() {
            sink.complete(); // complete event generated from the same listener thread.
        }

        public void processError(Throwable e) {
            sink.error(e); // error event also generated from the same listener thread.
        }
    });
});
```

## hybrid push/pull model

- 대부분의 Ractor operator들은 `create`처럼 hybrid push/pull model을 사용
- 대부분의 프로세싱은 비동기로 작동하지만(push 방식), pull 방식을 이용하는 작은 부분도 있음 (`request`)
  - pull 방식이란, consumer가 source로부터 데이터를 pull하기 위한 요청을 하지 않으면 아이템을 발행하지 않음
```java
Flux<String> bridge = Flux.create(sink -> {
    myMessageProcessor.register(
      new MyMessageListener<String>() {

        public void onMessage(List<String> messages) {
          for(String s : messages) {
            sink.next(s); // The remaining messages that arrive asynchronously later are also delivered.
          }
        }
    });
    sink.onRequest(n -> {
        List<String> messages = myMessageProcessor.getHistory(n); // Poll for messages when requests are made.
        for(String s : message) {
           sink.next(s); // If messages are available immediately, push them to the sink.
        }
    });
});
```

## Cleaning up after `push()` or `create()`

`onDispose()` - complete, error, cancelled 발생시 작동
`onCancel()` - `onDispose()` 발생 전, cancelled 발생시 작동

```java
Flux<String> bridge = Flux.create(sink -> {
    sink.onRequest(n -> channel.poll(n))
        .onCancel(() -> channel.cancel()) 
        .onDispose(() -> channel.close())  
    });
```