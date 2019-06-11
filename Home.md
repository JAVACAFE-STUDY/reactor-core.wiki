## 1. About the Documentation
* 1.1. Latest Version & Copyright Notice
* 1.2. Contributing to the Documentation
* 1.3. Getting Help
* 1.4. Where to Go from Here
## 2. Getting Started
* 2.1. Introducing Reactor
* 2.2. Prerequisites
* 2.3. Understanding the BOM
* 2.4. Getting Reactor
## 3. Introduction to Reactive Programming
* 3.1. Blocking Can Be Wasteful
* 3.2. Asynchronicity to the Rescue?
* 3.3. From Imperative to Reactive Programming
## 4. Reactor Core Features
* [4.1. Flux, an Asynchronous Sequence of 0-N Items](4.1.-Flux,-an-Asynchronous-Sequence-of-0-N-Items)
* [4.2. Mono, an Asynchronous 0-1 Result](4.2.-Mono,-an-Asynchronous-0-1-Result)
* [4.3. Simple Ways to Create a Flux or Mono and Subscribe to It](4.3.-Simple-Ways-to-Create-a-Flux-or-Mono-and-Subscribe-to-It)
  * [4.3.1. subscribe Method Examples](4.3.1.-subscribe-Method-Examples)
  * [4.3.2. Cancelling a subscribe() with its Disposable](4.3.2)
  * [4.3.3. Alternative to lambdas: BaseSubscriber](4.3.3)
  * [4.3.4. On Backpressure, and ways to reshape requests](On-Backpressure,-and-ways-to-reshape-requests)

* 4.4. Programmatically creating a sequence
  * [4.4.1. Synchronous generate](4.4.1.-Synchronous-generate)
  * [4.4.2. Asynchronous & multi-threaded: create](https://github.com/JAVACAFE-STUDY/reactor-core/wiki/Asynchronous-&-multi-threaded:-create)
  * [4.4.3. Asynchronous but single-threaded: push](https://github.com/JAVACAFE-STUDY/reactor-core/wiki/Asynchronous-but-single-threaded:-push)
  * [4.4.4. Handle](4.4.4.-Handle) 
* [4.5. Threading and Schedulers](4.5.-Threading-and-Schedulers)
* [4.6. Handling Errors](4.6.-Handling-Errors)
  * [4.6.1. Error Handling Operators]
    * [Catch and Rethrow](Catch-and-Rethrow)
    * [Log or React on the Side](Log-or-React-on-the-Side)
    * [Using Resources and the Finally Block](Using-Resources-and-the-Finally-Block)
    * [retry](retry)
  * [4.6.2. Handling Exceptions in Operators or Functions](Handling-Exceptions-in-Operators-or-Functions)
* [4.7. Processors](4.7.-Processors)
## 5. Kotlin support
* 5.1. Introduction
* 5.2. Requirements
* 5.3. Extensions
* 5.4. Null-safety
## [6. Testing](Testing)
* [6.1. Testing a Scenario with StepVerifier](Testing-a-Scenario-with-StepVerifier)
* [6.2. Manipulating Time](Manipulating-Time)
* [6.3. Performing Post-execution Assertions with StepVerifier](6.3.-Performing-Post-execution-Assertions-with-StepVerifier)
* [6.4. Testing the Context](6.3.-Performing-Post-execution-Assertions-with-StepVerifier#64-Testing-the-Context)
* [6.5. Manually Emitting with TestPublisher](6.3.-Performing-Post-execution-Assertions-with-StepVerifier#65-Manually-Emitting-with-TestPublisher)
* [6.6. Checking the Execution Path with PublisherProbe](6.6.-Checking-the-Execution-Path-with-PublisherProbe)
## 7. Debugging Reactor
* [7.1. The Typical Reactor Stack Trace](The-Typical-Reactor-Stack-Trace)
* [7.2. Activating Debug Mode](Activating-Debug-Mode)
* [7.3. Reading a Stack Trace in Debug Mode](7.3.-Reading-a-Stack-Trace-in-Debug-Mode)
* [7.4. Logging a sequence](7.4.-Logging-a-sequence)
## 8. Advanced Features and Concepts
* 8.1. Mutualizing Operator Usage
* [8.2. Hot vs Cold](Hot-vs-Cold)
* [8.3. Broadcasting to Multiple Subscribers with ConnectableFlux](8.3.-Broadcasting-to-Multiple-Subscribers-with-ConnectableFlux)
* [8.4. Three Sorts of Batching](8.4.-Three-Sorts-of-Batching)
* [8.5. Parallelizing Work with ParallelFlux](8.5.-Parallelizing-Work-with-ParallelFlux)
* [8.6. Replacing Default Schedulers](8.6.-Replacing-Default-Schedulers)
* [8.7. Using Global Hooks](Using-Global-Hooks)
* 8.8. Adding a Context to a Reactive Sequence
* 8.9. Dealing with Objects that need cleanup
* [8.10. Null-safety](8.10.-Null-safety)
## Appendix A: Which operator do I need?
* A.1. Creating a New Sequence…​
* A.2. Transforming an Existing Sequence
* [A.3. Peeking into a Sequence](Peeking-into-a-Sequence)
* [A.4. Filtering a Sequence](A.4.-Filtering-a-Sequence)
* [A.5. Handling Errors](Handling-Errors)
* A.6. Working with Time
* [A.7. Splitting a Flux](A.7.-Splitting-a-Flux)
* A.8. Going Back to the Synchronous World
* [A.9. Multicasting a Flux to several Subscribers](A.9.-Multicasting-a-Flux-to-several-Subscribers)
## Appendix B: FAQ, Best Practices, and "How do I…​?"
* [B.1. How do I wrap a synchronous, blocking call?](How-do-I-wrap-a-synchronous,-blocking-call%3F)
* [B.2. I used an operator on my Flux but it doesn’t seem to apply. What gives?](I-used-an-operator-on-my-Flux-but-it-doesn’t-seem-to-apply.-What-gives%3F)
* B.3. My Mono zipWith/zipWhen is never called
* [B.4. How to use retryWhen to emulate retry(3)?](B.4.-How-to-use-retryWhen-to-emulate-retry(3)%3F)
* [B.5. How to use retryWhen for exponential backoff?](B.5.-How-to-use-retryWhen-for-exponential-backoff%3F)
* [B.6. How do I ensure thread affinity using publishOn()?](B.6.-How-do-I-ensure-thread-affinity-using-publishOn())
## Appendix C: Reactor-Extra
* C.1. TupleUtils and Functional Interfaces
* C.2. Math Operators With MathFlux
* C.3. Repeat and Retry Utilities
* C.4. Schedulers