- `FluxSink` API를 이용하여 동기 또는 비동기 방식으로 여러 아이템을 발행하는 `Flux`를 생성
- 여러 개의 스레드로부터 아이템을 발행 가능 -> 비동기 방식 지원

## 마블 다이어그램

![](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/createForFlux.svg)
[이미지 안보일 경우 클릭](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/createForFlux.svg)

## 함수 원형

```java
public static <T> Flux<T> create(Consumer<? super FluxSink<T>> emitter) {
	return create(emitter, OverflowStrategy.BUFFER);
}
```
```java
public static <T> Flux<T> create(Consumer<? super FluxSink<T>> emitter, OverflowStrategy backpressure) {
	return onAssembly(new FluxCreate<>(emitter, backpressure, FluxCreate.CreateMode.PUSH_PULL));
}
```

## 예제

### listerner-based API
```java
interface MyEventListener<T> {
    void onDataChunk(List<T> chunk);
    void processComplete();
}
```
### create을 이용하여 Flux<T>로 연결
```java
Flux<String> bridge = Flux.create(sink -> {
    myEventProcessor.register( // All of this is done asynchronously whenever the myEventProcessor executes.
      new MyEventListener<String>() { // Bridge to the MyEventListener API

        public void onDataChunk(List<String> chunk) {
          for(String s : chunk) {
            sink.next(s); // Each element in a chunk becomes an element in the Flux.
          }
        }

        public void processComplete() {
            sink.complete(); // The processComplete event is translated to onComplete.
        }
    });
});
```

`create`을 이용해 비동기 API들을 연결할 수 있고, backpressure를 관리할 수 있음
## OverflowStrategy

### `IGNORE`
to Completely ignore downstream backpressure requests. This may yield `IllegalStateException` when queues get full downstream.

### `ERROR` 
to signal an `IllegalStateException` when the downstream can’t keep up.

### `DROP` 
to drop the incoming signal if the downstream is not ready to receive it.

### `LATEST` 
to let downstream only get the latest signals from upstream.

### `BUFFER` (the default)
 to buffer all signals if the downstream can’t keep up. (this does unbounded buffering and may lead to OutOfMemoryError).