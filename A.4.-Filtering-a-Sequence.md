

# 1. 순차 필터링

- 조건 필터: **filter**

    [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/filterForFlux.svg)

    - 비동기 필터: filterWhen

        ```java
        StepVerifier.withVirtualTime(() -> Flux.range(1, 10)
                        .filterWhen(v -> Mono.just(v % 2 == 0)
                                .delayElement(Duration.ofMillis(100))))
                        .thenAwait(Duration.ofSeconds(1))
                        .expectNext(2, 4, 6, 8, 10)
                        .verifyComplete();
        ```

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/filterWhenForFlux.svg)

- 통지되는 객체의 유형 제한: ofType

    허용하는 클래스 유형만 전달합니다.

    ```java
    StepVerifier.create(Flux.just(1)
                    .ofType(Number.class))
                    .expectNext(1)
                    .verifyComplete();
    ```

    

    [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/ofTypeForFlux.svg)

- 전체 element 무시: ignoreElements

    onNext 신호를 무시, 종료 이벤트만 전달합니다.

    [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/ignoreElementsForFlux.svg)

- 중복 무시

    - 전체 시퀀스: **Flux#distinct**

        중복 된 element 데이터 제거

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/distinct.svg)

    - 연속적으로 방출되는 element 에서 중복된 값 제거 : **Flux#distinctUntilChanged**

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/distinctUntilChanged.svg)

# 2. 시퀀스의 부분 집합만 유지

- N개 원소

    - 시퀀스 시작 부분: **Flux#take(long)**

        Flux에서 처음 발행 데이터 요소를 기준으로 N개의 값만 take합니다.

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/take.svg)

        - 기간에 따라: **Flux#take(Duration)**

            Flux의 값을 지정된 Duration이 경과 할 때까지 릴레이

            [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/takeWithTimespanForFlux.svg)

        - 첫 번째 요소 만: **Flux#next()**

            Flux가 방출 한 첫 번째 element만 새로운 Mono로 방출합니다.

            [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/next.svg)

        - 취소보다는 request(N) 사용: **Flux#limitRequest(long)**

            업스트림으로 요청가능한 request를 제한합니다.

            [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/limitRequest.svg)

    - 시퀀스의 끝에서 부터: **Flux#takeLast**

        Flux가 완료되기 전에 방출 된 마지막 N 개의 값을 내 보냅니다.

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/takeLast.svg)

    - 기준이 충족 될 때까지 (포함): **Flux#takeUntil**, **Flux#takeUntilOther**

        지정된 조건이 일치 할 때까지이 Flux를 통지

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/takeUntil.svg)

        Flux에서 지정된 Publisher가 데이터를 통지할 때까지 값을 통지

        ```java
        StepVerifier.create(Flux.range(1, 10)
                        .takeUntilOther(Flux.empty()))
                        .expectNext(1)
                        .verifyComplete();
        ```

        

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/takeUntilOtherForFlux.svg)

    - 기준이 충족되면 (독점적 인 경우): **Flux#takeWhile**

        predicate 조건이 true를 반환하는 동안이 Flux 집합

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/takeWhile.svg)

- 최대 1개의 element를 take

    - 특정 위치에서: **Flux#elementAt**

        지정된 인덱스 위치에있는 element만 통지

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/elementAt.svg)

    - 마지막 통지 element 부터: **takeLast(1)**

        Flux가 완료되기 전에 방출 된 마지막 N개의 값을 내 보냅니다.

        [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/takeLast.svg)

        - 비어있는 경우 오류 통지: **Flux#last()**

            완성 된 신호가 Mono가되기 전에 관찰 된 마지막 요소를 내 보냅니다.

            [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/last.svg)

        - 비어있는 경우 기본값을 내 보냅니다.: **Flux#last(T)**

        ​		[마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/lastWithDefault.svg)

- element 생략(skip)

    - 시퀀스 시작 부분:  Flux#skip(long)

        Flux 시작 부분에서 지정된 수의 요소를 건너 뛰고 나머지 요소를 방출

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/skip.svg)

    - 시퀀스 시작기간: **Flux#skip(Duration)**

        지정된 초기 지속 시간 내에 방출 된이 Flux에서 요소 건너 뛰기

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/skipWithTimespan.svg)

    - 순서의 끝에서: **Flux#skipLast**

        Flux 시퀀스의 끝에사 부터 지정된 수의 element를 생략

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/skipLast.svg)

    - 기준이 충족 될 때까지 (포함): **Flux#skipUntil**

        Predicate조건이 true를 반환 할 때까지이 Flux에서 값을 생략하고 이후 element를 통지

        ```java
        StepVerifier.create(Flux.range(1, 10)
                        .hide()
                        .skipUntil(v -> v > 4 && v < 10))
                        .expectNext(5, 6, 7, 8, 9, 10)
                        .verifyComplete();
        ```

        

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/skipUntil.svg)

    - **Flux#skipUntilOther**

        지정된 발행자가 onNext 또는 onComplete 신호를 보낼 때까지이 Flux에서 값을 생략

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/skipUntilOther.svg)

    - 기준이 충족되는 경우 : **Flux#skipWhile**

        Predicate가 값에 대해 true를 반환하는 동안 Flux에서 값을 생략

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/skipWhile.svg)

- 항목 샘플링

    - 기간별:  **Flux#sample(Duration)**

        정기적으로 해당 Flux 최신 통지 값에 해당하는 항목을 주기적으로 통지하여 Flux를 샘플링

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/sampleAtRegularInterval.svg)

    - 마지막 샘플 대신 샘플링 윈도우의 첫 번째 요소를 유지: **sampleFirst**

        Flux에서 반복적으로 값을 가져오고 주어진 지속 시간 내에 따르는 값을 생략

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/sampleFirstWithSamplerFactory.svg)

    - publisher 기반 window: **Flux#sample(Publisher)**

        동료 sampler publisher 값을 신호 할 때마다 Flux 최신 배출 값에 해당하는 항목을 방출하여이 Flux를 샘플링합니다.

        [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/sampleWithSampler.svg)

    - publisher가 시간 초과: **Flux#sampleTimeout**

        특정 값에서 파생 된 동료 publisher가 정의한 window에서 새 값이 방출되지 않은 경우에만이 Flux에서 최신 값을 내 보냅니다.

        [마블다이어그램](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/doc-files/marbles/sampleTimeoutWithThrottlerFactory.svg)

    

# 3. 최대 1개의 element (두 개 이상일 경우 오류)

- 시퀀스가 비어 있으면 오류가 발생: **Flux#single()**

    Flux 소스에서 단일 항목 기대 및 방출

    ```java
    StepVerifier.create(Mono.just(1)
                    .flux()
                    .single())
                    .expectNext(1)
                    .verifyComplete();
    ```

    [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/singleForFlux.svg)

- 시퀀스가 비어 있으면 기본값 적용: **Flux#single(T)**

    Flux 소스에서 단일 항목을 예상 및 방출하고 빈 소스에 대한 기본값

    ```java
    StepVerifier.create(Flux.empty()
                    .single(1))
                    .expectNext(1)
                    .verifyComplete();
    ```

    [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/singleWithDefault.svg)

- 빈 시퀀스 허용: **Flux#singleOrEmpty**

    Flux 소스에서 단일 항목을 예상 및 방출하고 빈 소스를 허용

    ```java
    StepVerifier.create(Flux.empty()
                    .singleOrEmpty())
                    .verifyComplete();
    ```

    ```java
    StepVerifier.create(Flux.just(1, 2, 3)
                    .singleOrEmpty())
                    .verifyError(IndexOutOfBoundsException.class);
    ```

    [마블다이어그램](https://projectreactor.io/docs/core/snapshot/api/reactor/core/publisher/doc-files/marbles/singleOrEmpty.svg)

