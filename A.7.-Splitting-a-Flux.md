# A.7. Spliting a Flux

- `Flux<T>`를 `Flux<Flux<T>>`로 분할

    - size: `window(int)`

        일정 개수로 묶어서 Flux 만들기

        ```java
        Flux.range(1, 10)
            .window(3)
            .subscribe((Flux<Integer> seq) -> {
                Mono<List<Integer>> monos = seq.collectList();
                monos.subscribe(list -> log.info("window: {}", list));
            });
        
        // 결과
        window: [1, 2, 3]
        window: [4, 5, 6]
        window: [7, 8, 9]
        window: [10]
        ```

        

        [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/windowWithMaxSize.svg)

        - window를 overlap 하거나 drop하는 경우: `window(int, int)`

            [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/windowWithMaxSizeLessThanSkipSize.svg)

            [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/windowWithMaxSizeGreaterThanSkipSize.svg)

    - time: `window(Duration)`

        일정 시간 간격으로 묶어서 Flux 만들기

        [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/windowWithTimespan.svg)

        - window를 overlap 하거나 drop하는 경우: `window(Duration, Duration)`

            ```java
            Flux.interval(Duration.ofMillis(100))
                .window(Duration.ofMillis(500), Duration.ofMillis(600))
                .subscribe((Flux<Long> seq) -> {
                    Mono<List<Long>> monos = seq.collectList();
                    monos.subscribe(list -> log.info("window: {}", list));
                });
            
            Thread.sleep(10000);
            
            // 결과
            window: [0, 1, 2, 3, 4]
            window: [6, 7, 8, 9, 10]
            window: [12, 13, 14, 15, 16]
            window: [18, 19, 20, 21, 22]
            window: [23, 24, 25, 26, 27, 28]
            window: [30, 31, 32, 33, 34]
            window: [35, 36, 37, 38, 39, 40]
            window: [42, 43, 44, 45, 46]
            window: [48, 49, 50, 51, 52]
            window: [53, 54, 55, 56, 57, 58]
            window: [60, 61, 62, 63, 64]
            window: [66, 67, 68, 69, 70]
            window: [71, 72, 73, 74, 75, 76]
            window: [78, 79, 80, 81, 82]
            window: [83, 84, 85, 86, 87, 88]
            window: [90, 91, 92, 93, 94]
            ```

            

            [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/windowWithTimespanLessThanOpenWindowEvery.svg)

    - size OR time (카운트에 도달하거나 제한 시간이 경과하면 window는 close 됩니다.): `windowTimeout(int, Duration)`

        [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/windowTimeout.svg)

    - predicate: `windowUntil`

        특정 조건을 만족할때 까지 묶어서 Flux 만들기

        ```java
        Flux.just(1, 1, 2, 3, 4, 5)
            .windowUntil(x -> x % 2 == 0)
            .subscribe((Flux<Integer> seq) -> {
                seq.collectList().subscribe(list -> log.info("window: {}", list));
            });
        
        // 결과
        window: [1, 1, 2]
        window: [3, 4]
        window: [5]
        ```

        

        [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/windowUntil.svg)

        - 특정 조건을 만족할때 까지 window에 Elemnt를 모아서 Flux 만들기: `windowUntil(predicate, true)`

            ```java
            Flux.just(1, 1, 2, 3, 4, 5)
                .windowUntil(x -> x % 2 == 0, true)
                .subscribe((Flux<Integer> seq) -> {
                    seq.collectList().subscribe(list -> log.info("window: {}", list));
                });
            
            // 결과
            window: [1, 1]
            window: [2, 3]
            window: [4, 5]
            ```

            

            [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/windowUntilWithCutBefore.svg)

        - 특정 조건을 만족하는 동안 다음 window에 Elemnt를 모아서 Flux 만들기 : `windowWhile` 

            ```java
            Flux.just(1, 1, 2, 3, 4, 5)
                .windowWhile(x -> x % 2 == 1) // 홀수 동안
                .subscribe((Flux<Integer> seq) -> {
                    seq.collectList().subscribe(list -> log.info("window: {}", list));
                });
            
            // 결과
            window: [1, 1]
            window: [3]
            window: [5]
            ```

            

            [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/windowWhile.svg)

    - Publisher에서 onNext 이벤트가 발생 할때 까지 묶어서 Flux 만들기: `window(Publisher)`, `windowWhen`

        ```java
        Flux.interval(Duration.ofMillis(100))
            .window(Flux.interval(Duration.ofMillis(300)))
            .subscribe((Flux<Long> seq) -> {
                seq.collectList().subscribe(list -> log.info("window: {}", list));
            });
        
        Thread.sleep(2000);
        
        // 결과
        [0, 1, 2]
        [3, 4, 5]
        [6, 7, 8]
        [9, 10, 11]
        [12, 13, 14]
        [15, 16]
        ```

        

        [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/windowWithBoundary.svg)

- `Flux<T>` 를 버퍼 Element로 분할

    -  `List`

        - size: `buffer(int)`

            [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/bufferWithMaxSize.svg)

            ```java
            Flux.range(1, 5)
                .buffer(3)
                .subscribe((List<Integer> list) -> {
                    log.info("buffer: {}", list);
                });
            
            // 결과
            buffer: [1, 2, 3]
            buffer: [4, 5]
            ```

            

            - buffer를 overlap 하거나 drop하는 경우: `buffer(int, int)`

                [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/bufferWithMaxSizeGreaterThanSkipSize.svg)

                ```java
                Flux.range(1, 5)
                    .buffer(3, 2)
                    .subscribe((List<Integer> list) -> {
                        log.info("buffer: {}", list);
                    });
                // 결과
                buffer: [1, 2, 3]
                buffer: [3, 4, 5]
                buffer: [5]
                ```

                [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/bufferWithMaxSizeLessThanSkipSize.svg)

        - duration: `buffer(Duration)`

            ```java
            Flux.interval(Duration.ofMillis(100))
                .filter(seq -> seq <= 5)
                .buffer(Duration.ofMillis(300))
                .subscribe((List<Long> list) -> {
                    log.info("buffer: {}", list);
                });
            
            Thread.sleep(600);
            
            // 결과
            buffer: [0, 1, 2]
            buffer: [3, 4]
            ```

            

            [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/bufferWithTimespan.svg)

            - buffer를 overlap 하거나 drop하는 경우: `buffer(Duration, Duration)`

                ```java
                Flux.interval(Duration.ofMillis(100))
                    .filter(seq -> seq < 5)
                    .buffer(Duration.ofMillis(200), Duration.ofMillis(350))
                    .subscribe((List<Long> list) -> {
                        log.info("buffer: {}", list);
                    });
                
                Thread.sleep(600);
                
                // 결과
                buffer: [0, 1]
                buffer: [3, 4]
                ```

                

                [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/bufferWithTimespanLessThanOpenBufferEvery.svg)

                ```java
                Flux.interval(Duration.ofMillis(100))
                    .filter(seq -> seq < 5)
                    .buffer(Duration.ofMillis(300), Duration.ofMillis(200))
                    .subscribe((List<Long> list) -> {
                        log.info("buffer: {}", list);
                    });
                
                Thread.sleep(1000);
                
                // 결과
                buffer: [0, 1, 2]
                buffer: [2, 3, 4]
                buffer: [3, 4]
                buffer: []
                ```

                

                [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/bufferWithTimespanGreaterThanOpenBufferEvery.svg)

        - size OR duration: `bufferTimeout(int, Duration)`

            [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/bufferTimeoutWithMaxSizeAndTimespan.svg)

        - Predicate: `bufferUntil(Predicate)`

            특정 조건을 만족할 때까지 버퍼에 Element를 모아서 Flux 만들기

            [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/bufferUntil.svg)

            - 특종 조건을 만족할 때까지 다음 버퍼에 Element를 모아서 Flux 만들기: `.bufferUntil(predicate, true)`

                [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/bufferUntilWithCutBefore.svg)

            - 특정 조건을 만족하는 동안 버퍼에 Element를 모아서 Flux 만들기 : `bufferWhile(Predicate)`

                [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/bufferWhile.svg)

                ```java
                StepVerifier.create(
                	Flux.just(1, 3, 5, 2, 4, 6, 11, 12, 13)
                		.bufferWhile(i -> i % 2 == 0)
                	)
                	.expectNext(Arrays.asList(2, 4, 6)) // triggered by 11
                	.expectNext(Arrays.asList(12)) // triggered by 13
                	.verifyComplete();
                ```

                

        - Publisher에서 onNext 이벤트가 발생 할때 까지 buffer에 Element를 모아서 Flux 만들기: `buffer(Publisher)`, `bufferWhen`

            [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/bufferWithBoundary.svg)

    - 임의의 Collection 유형으로 변환:  `buffer(int, Supplier<C>)`

- Flux를 키로 분할: `groupBy(Function<T,K>)`

    ```java
    Flux.just(1, 3, 5, 2, 4, 6, 11, 12, 13)
        .groupBy(i -> i % 2 == 0 ? "even" : "odd")
        .subscribe(groupedFlux -> {
            groupedFlux.collectList().subscribe(integers -> log.info("{} - {}", groupedFlux.key(), integers));
        });
    
    // 결과
    even - [2, 4, 6, 12]
    odd - [1, 3, 5, 11, 13]
    ```

    

    [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/groupByWithKeyMapper.svg)