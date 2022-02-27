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