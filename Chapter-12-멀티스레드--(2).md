# 스레드그룹
- 관련된 스레드를 묶어서 관리할 목적으로 이용
- 스레드는 반드시 하나의 스레드 그룹에 포함되어야 함
   - 명시적으로 스레드그룹에 포함시키지 않으면, 자신을 생성한 스레드와 같은 스레드그룹에 속함
   - 우리가 생성하는 작업스레드는 대부분 main 스레드가 생성하므로 기본적으로 main 스레드그룹에 속하게 됨

- 실행방법
   - ① JVM이 실행되면 ⇨ system 스레드그룹을 만듦 
   - ② JVM 운영에 필요한 스레드들을 생성해 ⇨ system스레드 그룹에 포함시킴
   - ③ system 하위스레드그룹으로 main을 만듦
   - ④ 메인스레드를 main 스레드그룹에 포함시킴

## 스레드그룹 이름얻기

- 현재 스레드가 속한 스레드그룹의 이름 얻기
```java
ThreadGroup group = Thread.currentThread().getThreadGroup();
String groupname = group.getName();
```

- 프로세스 내에서 실행하는 모든 스레드에 대한 정보얻기
   - Thread의 정적메소드인 `getAllStackTraces()` 이용
   - `Map < Thread, StackTraceElement[] > map = Thread.getAllStackTraces();`
   - getAllStackTraces() 메소드
      > 리턴타입 : Map타입의 객체             
      > 키 : 스레드 객체              
      > 값 : 스레드의 상태기록들을 갖고있는 stackTraceElement[]배열          
```java
Map < Thread, StackTraceElement[] > map = Thread.getAllStackTraces();

Set<Thread> threads = map.keySet();

for(Thread thread : threads) {
   System.out.println("스레드 이름 : " + thread.getName());
   System.out.println("속한 소속 : " + thread.getThreadGroup().getName());
}
```

## 스레드그룹 생성
- 명시적으로 스레드그룹을 만드는 방법
   - ❶ 과 ❷ 생성자 중 하나를 이용해서 ThreadGroup 객체를 만들면 됨
```java
ThreadGroup tg = new ThreadGroup(String name); // ·····❶
ThreadGroup tg = new ThreadGroup(ThreadGroup parent, String name); //·····❷
```

- ❶ ThreadGroup 이름만 매개값 제공
   - 부모스레드그룹을 지정하지 않으면 현재스레드가 속한 그룹의 하위그룹으로 생성됨

- ❷ 부모ThreadGroup과 이름을 매개값으로 제공
   - 새로운 스레드그룹을 생성한 후, 생성한 스레드그룹에 포함시키려면 ⇨ Thread 객체를 생성할때 생성자 매개값으로 스레드그룹을 지정하면 됨
   - 스레드그룹을 매개값으로 갖는 Thread생성자 4가지  
```java
Thread t = new Thread(ThreadGroup group, Runnable target); // Runnalbe 타입 target ⇨ Runnable 구현객체를 의미함
Thread t = new Thread(ThreadGroup group, Runnable target, String name); // String name ⇨ 스레드이름
Thread t = new Thread(ThreadGroup group, Runnable target, String name, long stackSize); // long stackSize ⇨ JVM이이 이 스레드에 할당할 stack 크기
Thread t = new Thread(ThreadGroup group, String name);
```

## 스레드그룹의 일괄 interrupt()
- 스레드를 스레드그룹에 포함시키면 스레드그룹에서 제공하는 interrupt()메소드를 이용하여 그룹내에 포함된 `모든 스레드들을 일괄 interrupt` 할 수 있음
   > 10개 스레드들을 모두 종료시키기위해 각 스레드에서 interrupt()메소드를 10번 호출할 수도 있음                           
   > 하지만 이 스레드들이 같은 스레드그룹에 소속되어 있을 경우, 스레드그룹의 interrupt()메소드를 한번만 호출하면 됨                     
- 일괄 interrupt가 가능한 이유
   - 스레드그룹의 interrupt()메소드는 포함된 `모든 스레드의 interrupt()메소드를 내부적으로 호출`해주기 때문
- 스레드그룹의 interrupt()메소드 주의점
   - 스레드그룹의 interrupt()메소드는 소속된 스레드의 interrupt()메소드만 호출함
   - 즉, 개별스레드에서 발생하는 InterruptedEceptino에 대한 예외처리는 하지 않음
   - 안전한 종료를 위해 `개별스레드가 예외처리 해야함`  

```java
// InterruptedException 발생할때 스레드 종료됨
public class workThread extends Thread {
   public WorkThread(ThreadGroup threadGroup, String threadName){
       super(threadGroup, threadName); // 스레드그룹과 스레드이름 설정
   }

   @Override
   public void run(){
      while(true){
      try { Thread.sleep(1000);} catch(InterruptedException e){bread;} }
      }
   } 
}
```
```java
// 스레드 그룹을 이용한 일괄종료 예제
public class ThreadGroupExample{
   public static void main(String[] args){
      ThreadGroup myGroup = new ThreadGroup("myGroup"); // myGroup이름의 스레드그룹생성

      // myGroup그룹에 wtA와 wtB 두스레드를 포함시킴
      WorkThread wtA = new WorkThread(myGroup,"workThreadA");
      WorkThread wtB = new WorkThread(myGroup,"workThreadB");
      wtA.start();
      wtB.start();

      //main스레드 그룹의 list()메소드 출력 내용
      ThreadGroup mainGroup = Thread.currentThread().getThreadGroup();
      mainGroup.list(); 

      try{Thread.sleep(3000); catch(InterruptedException e) {} // main스레드 3초 sleep
      myGroup.interrupt(); // myGroup스레드 그룹의 interrupt()메소드 호출

```
- list()메소드 
   - 현재스레드 그룹의 이름과 최대우선순위를 헤더로 출력하고,
   - 그 아래에 현재 스레드 그룹에 포함된 스레드와 하위스레드 그룹의 내용을 보여줌
   - 스레드는 [스레드이름, 우선순위, 소속그룹명] 형태로 출력됨

----------------------------------------------------------------------------------------------------------------
# 스레드풀
- 스레드 풀은 작업처리에 사용되는 `스레드 개수를 제한`
- 작업 큐(QUEUE)에 들어오는 작업들을 하나씩 스레드가 맡아서 처리하며, 작업처리가 끝난 스레드는 다시 작업큐에서 새로운 객체를 가져와 처리
- 스레드풀의 장점 : 병렬작업의 폭증으로 인한 스레드의 폭증을 막을 수 있음
- 자바는 스레드풀을 생성하고 사용할 수 있도록 java.util.concurrent 패키지에서 `ExecutorService 인터페이스`와 `Executors클래스` 제공  

<img src="https://user-images.githubusercontent.com/67494127/155884004-b76a52af-e9e5-4a1f-a290-cb0d5143c58c.png" width="40%" height="80%">


## 스레드풀 생성
- ExecutorService 구현객체가 스레드풀이며, Eecutors클래스의 2가지 메소드 중 하나를 이용해서 생성가능
   > `초기스레드 수` : ExecutorService 객체가 생성될때 기본적으로 새성되는 스레드 수  
   > 스레드 개수보다 작업 개수가 많으면 새 스레드를 생성시켜 작업을 처리함                       
   > `코어스레드 수` : 스레드가 증가된 후 사용하지 않는 스레드를 스레드풀에서 제거할때 최소 유지할 스레드 수                                       
   > `최대스레드 수` : 스레드 풀에서 관리하는 최대 스레드 후            
- ❶ newCachedThreadPool()
   - 초기스레드수 0, 코어스레드수 0, 최대스레드수 Integer.MAX_VALUE
   - 1개 이상의 스레드가 추가되었을때, 60초동안 추가된 스레드가 `아무작업을 하지 않으면` 추가된 스레드를 종료하고 `풀에서 제거함
   - int값이 가질 수 있는 최대값만큼 스레드가 추가되지만 운영체제의 성능과 상황에 따라 달라짐 
- ❷ newFixedThreadPool(int nThreads)
   - 초기스레드수 0, 코어스레드수 nThreads, 최대스레드수 nThread
   - 스레드가 작업을 처리하지 않고 놀더라도 스레드 개수는 줄지 않음 (코어스레드수가 nThreads 이므로)                
   - 최대 스레드 개수는 매개값으로 준 nThreads     

```java
ExecutorService executorService = Executors.newCachedThreadPool(); //·····❶

ExecutorService executorService = Executors.newFixedThreadPool( //·····❷
   Runtime.getRuntime().availableProcessors() // CPU코어의 수만큼 최대스레드 사용하는 스레드풀 생성
);  
```
- ❸ 직접 ThreadPoolExecutor 객체를 생성
   - ❶과❷방법을 사용하지 않고 `코어스레드개수와 최대스레드개수를 직접 설정`하고 싶을때 사용
   - ❶과❷방법도 내부적으로 ThreadPoolExecutor 객체를 생성해서 리턴함
```java
ExecutorService threadPool = new ThreadPoolExecutor(
   3, // 코어스레드 개수
   100, // 최대 스레드 개수
   120L, / 놀고있는 시간
   TimeUnit.SECONDS, // 놀고있는 시간 단위
   new SynchronousQueue<Ruunable>() // 작업 큐

// 초기스레드 개수가 0개, 코어스레드 개수가 3개, 최대스레드개수가 100개인 스레드 풀을 생성
// 코어스레드 3개를 제외한 나머지 추가된 스레드가 120초 동안 놀면 해당스레드를 제거해서 스레드 수 관리
```

## 스레드풀 종료
- 스레드풀의 스레드는 데몬스레드가 아니라서 main스레드가 종료되더라도 작업을 처리하기 위해 계속 실행상태로 남음
- 애플리케이션을 종료하려면 스레드풀을 종료시켜 스레드들이 종료상태가 되도록 처리해야 함
   - `shutdown()` : 남은 작업 마무리하고 스레드풀 종료
   - `shutdownNow()` : 즉시 강제 종료


## 스레드풀 작업 생성
- 하나의 작업은 Runnalbe 또는 Callable구현 클래스로 표현함
- 차이점은 작업처리 완료 후 리턴값 유무 
   - ❶ Runnalbe 구현 클래스 : 리턴값 없음
   - ❷ Callable 구현 클래스 : 리턴값 있음
      - call()의 리턴타입은 implements Callable<T>에서 지정한 T타입
- 스레드풀의 스레드는 작업큐에서 Runnable 또는 Callable객체를 가져와 run()과 call()메소드를 실행함

```java
Runnable task = new Runnable(){
   @Override
   public void run() { //스레드가 처리할 작업내용 }
}

Callable<T> task = new Callable<T>() {
   @Override
   public T call() throws Exception {
      //스레드가 처리할 작업내용
      return T;
   }
}
```

## 스레드풀 작업처리 요청
- 작업처리 요청이란 ExecutorService의 작업큐에 Runnable 또는 Callable객체를 넣는 행위를 말함
- ExecutorService는 작업처리 요청을 위해 2가지 종류의 메소드 제공
   - ❶ execute()
      - 작업처리 결과를 받지 못함
      - 작업처리 도중 예외가 발생하면 스레드가 종료되고, 해당스레드는 스레드풀에서 제거됨 ⇨ 스레드풀은 다른작업 처리를 위한 새로운 스레드를 생성함
   - ❷ submit()
      - 작업처리결과를 받을 수 있도록 Future를 리턴함
      - 작업처리 도중 예외가 발생하더라도 스레드는 종료되지 않고, 다음 작업을 위해 재사용 됨
      - 스레드의 생성 오버헤드를 줄이기 위해 submit()사용이 좋음 

### 블로킹 방식의 작업완료 통보
- `submit()메소드`는 매개값으로 준 Runnable 또는 Callable 작업을 `스레드풀의 작업 큐에 저장`하고 `즉시 Future객체를 리턴함`
- `Future 객체`란? 
   - 작업결과가 아니라 작업이 완료될 때까지 기다렸다가(지연했다가=블로킹되었다가) 최종결과를 얻는데 사용함
   - 지연완료(pending completion)객체라고도 함
- Future의 get()메소드
   - Future의 get()메소드 호출시 스레드가 작업을 완료할 때까지 블로킹되었다가, 작업을 완료하면 처리결과를 리턴함 ⇨ 이를 `블로킹을 사용하는 작업완료 통보방식`이라고 함
   - `get()메소드` :  작업이 완료될때까지 블로킹되었다가 처리결과 V를 리턴함
   - `get(long timeout, TimeUnit unit)` : timeout 시간전에 작업이 완료되면 결과 V를 리턴하지만, 작업이 완료되지 않으면 TimeoutException을 발생시킴
- submit()메소드 종류
   - ❶`submit(Runnable task)` : future.get() 작업처리 완료 후 -> null 리턴
   - ❷`submit(Runnable task, V result)` : future.get() 작업처리 완료 후 -> V 타입값 리턴
   - ❸`submit(Callable<V> task)` : future.get() 작업처리 완료 후 -> V 타입값 리턴
- Future을 이용한 블로킹 방식의 주의점
   - 작업처리하는 스레드가 작업완료하기 전까지는 get()메소드가 블로킹되어 다른코드 실행불가
   - 즉, get()메소드를 호출하는 스레드는 `①새로운 스레드`이거나 `②스레드풀의 또 다른 스레드`가 되어야 함
```java
//①새로운 스레드가 생성해서 get()호출
new Thread( new Runnable() {
   @Override
   public void run() {
      try {
         future.get();
      } catch(Exception e){ }
   }
}).start();

//②스레드풀의 또 다른 스레드가 get()호출
executorService.submit( new Runnable() {
   @Override
   public void run() {
      try {
         future.get();
      } catch(Exception e){ }
   }
}).start();
```
- Future 객체의 메소드 종류
   - `get()` : 작업 결과를 얻기 위한 메소드 (처리결과 V를 리턴)
   - `cancle(boolean mayInterruptIfRunning)` : 작업을 취소하고 싶을때 호출 (Bolean타입 리턴)
      - 작업 시작 전일 경우 ⇨ mayInterruptIfRunning 매개값과는 상관없이 작업취소 (true 리턴)
      - 작업 진행중일 경우 ⇨ mayInterruptIfRunning 매개값이 true일때만 작업스레드를 interrupt함
      - 작업이 이미 완료되었거나, 어떤 이유로 취소 불가능일때 false 리턴
   - `isCancelled()` : 작업이 완료되기 전에 작업이 취소되었을 경우에만 true를 리턴함
   - `isDone()` : 정상적, 예외, 취소 등 어떤 이유에서건 작업이 완료되었다면 true를 리턴

### 리턴값이 없는 작업완료 통보
- 리턴값이 없는 작업일 경우 Runnable 객체로 생성
- 결과값이 없는 작업처리 요청은 submit(Runnable task)메소드 이용
- 결과값이 없지만 Future 객체를 리턴하는 이유
   - 스레드가 작업처리를 정상적 완료했는지, 작업도중 예외가 발생했는지 확인하기 위해서
   - 작업처리가 정상적으로 완료되었다면 Future의 get()메소드는 null 리턴
   - 스레드가 작업도중 interrupt되면 InterruptedException 발생 
   - 작업도중 예외가 발생하면 ExecutionException 발생

- **리턴값이 없는 작업완료 통보 예시 코드**                 
   > 리턴값이 없고 1~10까지 합을 출력하는 작업을                  
   > Runnable 객체로 생성하고, 스레드풀의 스레드가 처리하도록 요청한 것              
   - ❶ 스레드풀 생성 : ExecutorService 구현객체 생성, newFixedThreadPool() 메소드 이용
   - ❷ 작업처리 요청 : 리턴값이 없는 작업은 `Runnalbe 객체`로 생성
   - ❸ 결과값이 없는 작업요청은 `submit(Runnable task) 메소드` 이용, submit()메소드는 `즉시 Future객체 리턴함`
   - ❹ Future의 get()메소드 호출하면 `스레드가 작업완료될때까지 블로킹됨` 
   - 1~10까지 더하는 스레드가 완료될때까지 메인스레드가 대기함 ⇨ 즉, "작업처리완료"라는 출력으로 넘어가지 않음 
   - ❺ 만약 `future.get();`이 없었다면 1~10까지 합이 출력되기도 전에 main스레드가 진행되어 "작업처리 완료"가 출력될 수도 있음                    
```java
public class NoResultExample{
   public static void main(String[] args) {
      // ❶ 스레드풀 생성 
      ExecutorService executorService = Executors.newFixedThreadPool(
         Runtime.getRuntime().availableProcessors()
      );

      // ❷ 리턴값이 없는 작업처리 요청 
      Runnable runnable = new Runnable() {
         @Override
         public void run() {
            int sum = 0;
            for(int i=1; i<=10; i++) { sum += i; }
            System.out.println( sum );
         }
      };

      Future future = executorService.submit(runnable); // ❸

      try {  
         future.get(); // ❹
         System.out.println("작업처리 완료"); // ❺ 
      } catch(Exception e) { e.getMessage(); }
      
      executorService.shutdown();
   }
}
```

### 리턴값이 있는 작업완료 통보
- 스레드풀의 스레드가 작업완료 후에 애플리케이션이 처리결과를 얻어야 할 경우 ⇨ 작업객체를 Callable로 생성하면 됨
- **리턴값이 있는 작업완료 통보 예시 코드**                 
   > 1~10까지의 합을 리턴하는 작업을                   
   > Callable 객체로 생성하고, 스레드풀의 스레드가 처리하도록 요청한 것              
   - ❶ 리턴값이 있는 작업처리 요청 : Callable 객체로 생성, call()메소드가 Integer타입 리턴
   - Callable<T> task에서 제네릭타입 파라미터 T는 call()메소드가 리턴하는 타입
   - ❷ Callable 작업의 처리요청도 Runnable과 마찬가지로 ExecutorService의 submit()메소드를 호출
   - submit()메소드는 작업큐에 Callable객체를 저장하고 즉시 Future<T>를 리턴함
   - ❸ 스레드풀의 스레드가 Callable 객체의 call()메소드를 모두 실행하고 T타입의 값을 리턴하면, Future<T>의 get()메소드는 블로킹이 해제되고, T타입의 값을 리턴함
```java
public class ResultByCallableExample{
   public static void main(String[] args) {
      // 스레드풀 생성 
      ExecutorService executorService = Executors.newFixedThreadPool(
         Runtime.getRuntime().availableProcessors()
      );

      // ❶ 리턴값이 있는 작업처리 요청 
      Callable<Integer> task = new Callable<Integer>() { // Callable <T> task
         @Override
         public Integer call() throws Exception { // call()메소드, Integer타입 리턴
            int sum = 0;
            for(int i=1; i<=10; i++) { sum += i; }
            return sum;
         }
      };

      Future<Integer> future = executorService.submit(task); // ❷ Callable작업의 처리요청

      try {  
         int sum = future.get(); // ❸
         System.out.println( sum );  
         System.out.println("작업처리 완료"); 
      } catch(Exception e) { e.getMessage(); }
      
      executorService.shutdown();
   }
}
```

### 작업처리 결과를 외부 객체에 저장
- 스레드가 작업처리를 완료하고, 외부 Result 객체에 작업결과를 저장해야 할 경우도 있음
- Result 객체는 공유객체가 되어, 2개 이상의 스레드 작업을 취합할 목적으로 이용됨
- ExecutorService의 `submit(Runnable task, V result)` 메소드 사용
   - V가 Result 타입
   - submit()호출하면 즉시 Future<V>가 리턴됨
   - Future의 get()호출하면 스레드 작업을 완료할때까지 블로킹되었다가 작업을 완료하면 V타입 객체를 리턴
```java
Result result = ··· ;
Runnable task = new Task(result); 
Future<Result> future = executorService.submit(task, result);
result = future.get();
```
- 작업객체는 Runnable 구현클래스로 생성
- 주의❗ 스레드에서 결과를 저장하기위해 `외부 Result객체를 사용`해야 하므로 ⇨ 생성자를 통해 Result객체를 주입받도록 해야 함
```java
Class Task implements Runnable {
   Result result;
   Task(Result result) { this.result. result; } // 생성자를 통해 Result 객체 주입
   @Override
   public void run() {
      // 작업코드 와 처리결괄르 result에 저장
   }
}
```
- **작업처리 결과를 외부객체에 저장 예시 코드**                 
   > 1~10까지의 합을 계산하는 2개의 작업을 스레드풀에 처리 요청하고,                   
   > 각각의 스레드가 작업첯리를 완료한 후 산출된 값을 외부 Result객체에 누적
```java
public class ResultByRunnableExample{
   public static void main(String[] args) {
      // 스레드풀 생성 
      ExecutorService executorService = Executors.newFixedThreadPool(
         Runtime.getRuntime().availableProcessors()
      );

      // 작업처리 요청
      Class Task implements Runnable {
         Result result;
         Task(Result result) { this.result = result; }  // 외부 Result 객체를 필드에 저장
         @Override
         public void run() {
            int sum = 0;
            for(int i=1; i<=10; i++) { sum += i; }
            result.addValue(sum); // Result객체에 작업결과 저장
         }
      }

      // 2가지 작업처리를 요청
      Result result = new Result();
      Runnable task1 = new Task(result); //task1 스레드 : 1~10까지 더함
      Runnable task2 = new Task(result); //task2 스레드 : 1~10까지 더함
      Future<Result> future1 = executorService.submit(task1, result);
      Future<Result> future2 = executorService.submit(task2, result);


      // 2가지 작업 결과를 취합
      try {  
         result = future1.get();
         result = future2.get();
         System.out.println("처리결과 :" + result.accumValue);
         System.out.println("작업처리 완료"); 
      } catch(Exception e) { e.printStackTrace(); e.getMessage(); }
      
      executorService.shutdown();
   }
}

//처리결과를 저장하는 Result클래스 
class Result {
   int accumValue;
   synchronized void addValue(int value) {
      accumValue += value;
   }
}
```

### 작업완료 순으로 통보
- 스레드풀에서 작업처리가 완료된 것만 통보받는 방법 : `CompletionService` 이용
   - `poll()` : 완료된 작업의 Future을 가져옴. 완료된 작업이 없다면 즉시 null 리턴
   - `take()` : 완료된 작업의 Future을 가져옴. 완료된 작업이 없다면 있을때까지 블로킹 됨
- 작업 완료순으로 통보 예제 코드
   - 3개의 Callable 작업을 처리요청하고, 처리가 완료되는 순으로 작업의 결과값을 콘솔에 출력
   - ❶ CompletionService 생성
      - CompletionService 구현 클래스는 ExecutorCompletionService<V>
      - 객체생성할때 생성자 매개값으로 ExecutorService 제공
   - ❷ poll()과 take()메소드를 이용해서 처리완료된 작업의 Future을 얻기위해
      - ⇨ CompletionService의 submit()메소드로 작업처리 요청 해야함
   - ❸ take()메소드 호출
      - 완료된 Callable작업이 있을때까지 블로킹되었다가 ⇨ 완료된 작업의 Future을 얻고, get()메소드로 결과값을 얻내는 코드
      - take()메소드가 리턴하는 완료된 작업은 submit()로 처리요청한 작업순서가 아님 ⇨ 작업내용에따라 순서가 달라질 수 있음  
   - ❹ while문은 애플리케이션이 종료될때까지 반복실행해야하므로 스레드풀의 스레드에서 실행하는 것이 좋음
      - 더이상 완료된 작업을 가져올 필요가 없다면 take() 블로킹에서 빠져나와 while문 종료해야 함
   - ❺ ExecutorService의 shutdownNow()를 호출
      - take()에서 InterruptedException이 발생하고, catch절에서 break가 되어 while문을 종료하게 됨
    
```java
public class CompletionServiceExample extends Thread{
   public static void main(String[] args) {
      // 스레드풀 생성 
      ExecutorService executorService = Executors.newFixedThreadPool(
         Runtime.getRuntime().availableProcessors()
      );

      // ❶ CompletionService 생성
      CompletionService<Integer> completionService = new ExecutorCompletionService<Integer>(executorService);

      // 작업처리 요청 
      for(int i=0; i<3 ;i++) {
         // ❷ 스레드풀에게 작업처리 요청
         CompletionService.submit( new Callable<Integer>(){  
            @Override
            public Integer call() throws Exception {
               int sum = 0;
               for(int i=1; i<=10; i++) { sum += i; }
               return sum;
            }
         });
      }

      // 처리 완료된 작업 확인
      executorService.submit( new Runnable () { // ❹ 스레드풀의 스레드에서 실행하도록 함
         @Override 
         public void run() {
            while(true) {
               try {
                  // ❸ take()호출 : 완료된 작업이 있을때까지 블로킹 / 완료된 작업이 있으면 Future 리턴
                  Future<Integer> future = completionService.take(); // completionsService.take(): 완료된 작업 가져오기
                  int value = future.get(); // get()은 블로킹되지않고, 바로 작업결과를 리턴
                  System.out.println("처리결과 :" + value);
               } catch(Exception e) { break; }
            }
         }
      });       
      
      // 3초후 스레드풀 종료 
      try { Thread.sleep(3000); } 
      catch (InterruptedException e) { }
      executorService.shutdown(); // ❺
   }
}
```

### 콜백방식의 작업완료 통보
- `콜백` : 애플리케이션이 스레드에게 작업처리를 요청한 후, 스레드가 작업을 완료하면 특정메소드를 자동실행하는 기법
- 자동실행되는 메소드를 `콜백메소드`라고 함
- ExecutorService는 콜백을 위한 별도기능 제공하지 않음 ⇨ Runnable구현 클래스 작성시 콜백기능 구현 가능
   - java.nio.channels.CompletionHandler 이용
      - 이 인터페이스는 NIO 패키지에 포함되어 있음
      - 비동기통신에서 콜백 객체를 만들때 사용됨
- 콜백방식의 작업완료 통보받는 예제 코드
   - ❶ CompletionHandler 객체생성 코드
      - `completed() 메소드` : 작업을 정상처리 완료했을때 호출되는 콜백메소드
      - `failed() 메소드` : 작업처리 도중 예외가 발생했을때 호출되는 콜백메소드   
      - CompletionHandler<V, A> callback = new CompletionHandler<V, A>;
         > V타입 파라미터는 결과값의 타입          
         > A타입 파라미터는 첨부값의 타입 : 첨부값은 콜백메소드에 결과값 이외에 추가적으로 전달하는 객체이며, 첨부값이 필요없다면 void로 지정하면됨
   - ❷ 작업처리결과에 따라 콜백메소드 호출하는 Runnable 객체
      - 작업 처리가 정상적으로 완료되면 completed() 콜백메소드 호출해서 결과값 전달
      - 예외가 발생하면 failed() 콜백메소드 호출해서 예외 객체를 전달
   - 2개의 문자열을 정수화해서 더하는 작업 처리하고, 결과를 콜백방식으로 통보
      - 첫번째 작업은 "3", "3"을 줌 : 작업이 정상적 처리되어 completed()가 자동 호출됨
      - 두번째 작업은 "3", "삼"을 줌 : NumberFormatException이 발생되어 failed()메소드 호출됨
```java
public class CallbackExample {
   private ExecutorService executorService;
   public CallbackExample () {
      executorService = Executors.newFixedThreadPool (Runtime.getRuntime().availableProcessors());
   }
   
   // ❶콜백메소드가진 CompletionHandler 객체 생성
   private CompletionHandler<Integer, Void> callback = new CompletionHandler <Integer, Void> () {
      @Override
      // Integer:결과타입, Void:첨부타입
      public void completed (Integer result, Void attachment) { System.out.println("completed()실행 : "+result); }
      // Throwable:예외타입, Void:첨부타입
      public void failed (Throwable exc, Void attachment) { System.out.println("failed()실행 : "+ exc.toString()); }
   };

   public void doWork(final String x, final String y) {
      // ❷ 작업처리결과에 따라 콜백메소드 호출하는 Runnable 객체
      Runnable task = new Runnable () {
         @Override
         public void run() {
            try { 
               int intX = Integer.parseInt(x);
               int intY = Integer.parseInt(y);
               int result = intX + intY;
               callback.completed(result, null); // 정상처리했을때 호출
            } catch (NumberFormatException e) { callback.failed e, null); // 예외 발생시 호출  
         }   
      };
      executorService.submit(task); // 스레드풀에게 작업처리 요청
   }

   public void finish() { executorService.shutdown(); } // 스레드풀 종료

   public static void main(String[] args) {
      CallbackExample example = new CallbackExample();
      example.doWork("3","3");
      example.doWork("3","삼");
      example.finish();
   }
}
```



