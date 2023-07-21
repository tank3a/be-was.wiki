앞선 [Thread Wiki](https://github.com/tank3a/be-was/wiki/%EC%9E%90%EB%B0%94-%EC%8A%A4%EB%A0%88%EB%93%9C#java-5)에서 언급했다싶히 Java 5 버전부터 java.util.concurrent 패키지가 등장했습니다. 이번에는 concurrent패키지가 무엇인지, 어떤 동작을 하는지 알아보도록 하겠습니다.

<br/>

# Concurrent 패키지
Concurrent 패키지는 동시에(concurrent) 병렬 처리(parallel)를 하기 위해 등장하였습니다. 이전에는 멀티쓰레드 환경을 구축하기 위해서 매우 복잡한 코드들을 작성해야했지만, 이제는 concurrent 패키지에 있는 여러 인터페이스와 클래스를 통해 손쉽게 멀티쓰레드 환경을 구축할 수 있게 되었습니다.

</br>

## 주요 Component

**1. Executors**
<br/>Executor는 일종의 스레드 풀이라고 볼 수 있습니다. 스레드를 생성하고 관리하는 작업을 기존의 어플리케이션에서 분리하여 executor에게 위임한 것입니다. 이 인터페이스를 구현하는 구현체에 따라서 새로 생성한 스레드를 작업에 사용할수도, 또는 존재하는 스레드를 사용할 수도 있습니다. execute() 메서드 내부의 작업을 실행하는데, 만약 받아들일 수 없는 작업이라면 `RejectedExecutionException`을 던집니다. Executor를 extend한 인터페이스인 ExecutorService 인터페이스는 더 완성형의 비동기 작업 처리 환경을 만들어, queuing, 작업 스케줄링, shutdown 기능등을 제공합니다.

> **Thread Pool이란?**<br/><br/> <img src="https://github.com/tank3a/be-was/assets/43626362/cb394ce9-415b-44ed-a4cd-8b030d052358" width="500px">출처: Thread Pool - 위키피디아<br/><br/>스레드 풀이란 여러 스레드가 담겨있는 공간입니다. Task Queue를 통해 스레드 단위에서 처리해야할 작업들이 순서대로 들어오면, 스레드 풀에 있는 유휴 스레드가 작큐에 있는 작업을 빼온 후 처리합니다.

<br/>

**2. Queues**
<br/>스레드 풀과 비슷한 개념으로 본다고 언급했는데, 따라서 일련의 작업을 저장할 queue가 필요합니다. 큐의 구현 방식은 여러가지로 나뉘는데, 아래의 글에서 자세하게 다루고 있기 때문에 참고바랍니다.<br/>
https://www.geeksforgeeks.org/java-util-concurrent-package/

<br/>

**3. Timing**
<br/>Blocking 연산의 경우에는 스레드가 무한정 대기할 수 없기 때문에 timing에 대한 작업도 필요합니다. 일정 시간을 설정해두고, 그 시간이 지나면 time-out이 되도록 처리해줍니다.

<br/>

**4. Synchronizers**
<br/>멀티스레드의 동기화 문제를 concurrent패키지에서 처리할 수 있도록 지원하고 있습니다.


## 참고자료
> concurrent package - [오라클 공식문서 API](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/package-summary.html)