# 멀티스레드 개념
### 프로세스와 스레드
- `멀티태스킹 (multi tasking)`
   - 2가지 이상의 작업을 동시에 처리하는 것 
   - 운영체제는 멀티태스킹을 할 수 있도록 CPU 및 메모리 자원을 프로세스마다 적절히 할당해주고 병렬로 실행시킴
   - **멀티프로세스** 
      > 애플리케이션 단위의 멀티태스킹               
      > ex) 워드로 문서작업 하면서 동시에 윈도우미디어플레이어로 음악을 들을 수 있음            
      > 운영체제에서 할당받은 자신의 메모리를 가지고 실행하기 때문에 `서로 독릭적임` ⇨ 다른 프로세스에게 영향을 미치지 않음             

   - **멀티스레드**
      > 애프리케이션 내부에서의 멀티태스킹              
      > ex) 미디어플레이어는 동영상재생과 음악재생 2작업을 동시에 함                 
      > 하나의 프로세스 내부에서 생성되기 때문에, 하나의 스레드에서 예외가 발생되더라도 ⇨ 프로세스 자체가 종료될 수 있어 다른 스레드에게 영향을 미침               
      > ex) 메신저에서 파일전송 도중 스레드에서 예외가 발생되면, 메신저 프로세스 자체가 종료되어 채팅스레드도 같이 종료됨      
            
- `프로세스 (process)`
   - 운영체제에서 실행중인 하나의 애플리케이션
   - 운영체제로부터 실행에 필요한 메모리를 할당받아 애플리케이션의 코드를 실행하는 것
   - 하나의 애플리케이션이 다중 프로세스를 만들기도함
   - ex) chrome브라우저를 2개 실행했다면 2개의 chrome프로세스가 생성된 것

- `스레드 (thread)`
   - 1개의 스레드는 하나의 코드실행 흐름
   - 1개의 프로세스 안에서 스레드가 2개라면 2개의 코드 실행 흐름이 생긴다는 의미

### 메인스레드
- 모든 자바 애플리케이션은 `main()메소드가 실행`하면서 메인스레드(main thread)가 시작됨
   - 메인스레드는 main()메소드 첫코드부터 아래로 순차적 실행, `마지막코드를 실행`하거나 `return문`을 만나면 실행이 종료됨
   - 싱글스레드 애플리케이션에서는 메인스레드가 종료하면 프로세스도 종료됨.
- 메인스레드는 필요에 따라 작업스레드들을 만들어서 병렬로 코드를 실행가능 (멀티스레드 생성가능)
   - 멀티스레드 애플리케이션에서는 메인스레드가 작업스레드보다 먼저종료되더라도 `작업스레드가 계속 실행중`이라면 `프로세스는 종료되지 않음`

# 작업스레드 생성과 실행
- 자바에서는 작업스레드도 객체로 생성되므로 클래스가 필요함
- 작업스레드 생성방법
   - ① java.lang.Thread 클래스를 직접 객체화해서 생성
   - ② Thread를 상속해서 하위클래스를 만들어 생성

### Thread 클래스로부터 직접 생성
- java.lang.Thread 클래스로부터 작업스레드 객체를 직접 생성하려면 ⇨ `Runnable 매개값`으로 갖는 생성자를 호출해야함
- `Runnable`
   - 작업스레드가 실행할수있는 코드를 가지고 있는 객체라는 의미
   - Runnable은 인터페이스 타입 ⇨ 구현객체를 만들어 대입해야 함
   - `run()메소드` 1개만 갖고있음 ⇨ 구현객체는 run()을 재정의해서 작업스레드가 실행할 코드를 작성해야 함
- Thread의 `start()메소드`가 호출되면 작업스레드는 매개값으로 받은 Runnable의 run()메소드를 실행하면서 자신의 작업을 처리함

```java 
//Runnalbe 구현 클래스 작성방법
class Task implements Runnable {
   public void run() {
      //스레드가 실행할 코드 ;
   }
}
```
```java
public class TaksExample{
   public static void main(String[] args){
      // Runnable은 작업내용을 갖고있는 객체이지 실제 스레드가 아님
      Runnable task = new Task(); //Runnalbe 구현객체를 생성한 후,
      Thread thread = new Thread(task); // 이를 매개값으로해서 Thread 생성자를 호출하면 작업스레드가 생성됨 
      thread.start(); // 작업스레드는 생성되는 즉시 실행되는 것이 아니라 .start()메소드를 호출해야만 실행됨
   }
}
```
**[ 코드 절약방법 2가지 ]**
- ① 익명구현객체 : Thread 생성자를 호출할때 Runnable익명객체를 매개값으로 사용
```java
Thread thread = new Thread( new Runnalbe(){
   public void run() {
      //스레드가 실행할 코드;
   }
});

```

- ② 람다식 활용 
   - `Runnable 인터페이스`는 run()메소드 1개만 정의되어 있기 때문에 `함수적 인터페이스`
   - 람다식을 매개값으로 사용할 수 있음
```java
Thread thread = new Thread( ()->{
   // 스레드가 실행할 코드;
});
```

### Thread 하위클래스로부터 생성
- 작업스레드가 실행할작업을 Runnable로 만들지 않고, Thread의 하위클래스로 작업스레드를 정의하면서 작업내용을 포함시킬수 있음
- Thread 클래스를 상속한 후, run메소드를 재정의(overriding)해서 스레드가 실행할 코드를 작성
```java
public class WorkerThread extends Thread {
   @Override
   public void run(){
      // 스레드가 실행할 코드
   }
}
```
```java
public class WorkerThreadExam {
   public static void main(String[] args){
      Thread thread = new WorkerThread();
      thread.start
   }
}
```
[ 코드 절약 방법 ]
- Thread 익명객체로 작업스레드 객체를 생성할 수 있음
```java
Thread thread = new Thread(){
   public void run(){
      //스레드가 실행할 코드;
   }
};
```

# 스레드 활용
### 스레드 이름
- 메인스레드는 "main", 직접생성한 스레드는 "Thread-n"이라는 이름으로 설정됨
   - 이름 설정하고 싶을때 : `thread.setName("스레드 이름");`
   - 이름 알고 싶을때 : `thread.getName();`
   - setName()과 getName()은 Thread의 인스턴스 메소드이므로 스레드 객체의 참조가 필요함
- 스레드 객체의 참조를 갖고 있지 않다면 currentThread()로 현재 스레드의 참조를 얻을 수 있음         
   -`Thread thread = Thread.currentThread();`

### 스레드 우선순위
- 멀티스레드는 동시성(Concurrency) 또는 병렬성(Parralleism)으로 실행됨
   - `동시성(Concurrency)` : 하나의 코어에서 `멀티스레드가 번갈아가며` 실행하는 성질
   - `병렬성(Parralleism)` : 멀티코어에서 개별스레드를 동시에 실행하는 성질
- 스레드 스케줄링 2가지 방식
   - `스레드 개수 > 코어 수` 경우 스레드를 어떤 순서에 의해 동시성으로 실행할 것인가 결정해야 함
   - 스레드 스케줄링에 의해 스레드들은 짧은시간에 번갈아가면서 run()메소드를 조금씩 실행함                  
   - ① 순환할당 (Round-Robin) 방식
      - 시간할당량(Time Slice)를 정해서 하나의 스레드를 정해진 시간만큼 실행하고, 다시 다른 스레드를 실행하는 방식  
      - 자바가상기계에 의해 정해지므로 코드로 제어 불가                 
   - ②  우선순위 (priority) 방식
      - 우선순위가 높은 스레드가 실행상태를 더 많이 가지도록 스케줄링 
      - 스레드 객체에 우선순위 번호를 부여할 수 있기때문에 개발자가 코드로 제어할 수 있음                
         > 우선순위는 1(우선순위 낮음) ~ 10(우선순위 높음)까지 부여               
         > 우선순위를 부여하지 않으면 기본적으로 5의 우선순위를 할당받음                  
      - 우선순위 변경 방법 : `thread.setPriority(우선순위);`    
         > thread.setPriority(7); - 매개값으로 1~10 중 직접 값을 넣어도 됨        
         > thread.setPriority(Thread.MAX_PRIORITY); - 10에 해당                    
         > thread.setPriority(Thread.NORN_PRIORITY); - 5에 해당                
         > thread.setPriority(Thread.MIN_PRIORITY); - 1에 해당              

# 동기화 메소드와 동기화 블록
- `임계영역 (critical section)`
   - 멀티스레드 프로그램에서 스레드들이 객체를 공유해서 작업시 스레드가 사용중인 객체를 다른 스레드가 변경할 수 없도록 해야함
   - `단하나의 스레드만 실행`할 수 있는 `코드영역`을 임계영역(critical section)이라고 함
   - 자바는 임계영역을 지정하기 위해서 동기화(synchronized)메소드와 동기화블록을 제공함
   - 스레드가 객체 내부의 `동기화 메소드 or 블록`에 들어가면 즉시 객체에 잠금을 걸어 다른 스레드가 임계영역코드를 실행하지 못하도록 함
- 동기화 메소드 or 블록 만드는 방법
   - `synchronized` 키워드 활용
   - `동기화 메소드`
      - 메소드 전체 내용이 임계영역
      - 스레드가 동기화메소드를 실행하는 즉시 객체에는 잠금이 일어나고, 스레드가 동기화메소드를 종료하면 잠금이 풀림
   - `동기화 블록`
      - 메소드 전체 내용이 아니라, 일부내용만 임계영역으로 만들고 싶을때 사용   
      - 공유객체가 객체 자신이면 `this`를 넣을 수 있음

```java
// 동기화 메소드
public synchronized void method(){
   // 임계영역 ;
}

// 동기화 블록
public void method(){
   //여러 스레드가 실행가능 영역
   sychronized(공유객체) {
      // 임계영역;
   }
   // 여러 스레드가 실행가능 영역
}
```
**[ 예제 ]**
- ❶ 공유객체 사용할때 주의할 점
   > User1 스레드가 Calculator 객체의 memory필드에 100을 먼저 저장하고, 2초간 일시정지 상태           
   > 그동안 User2 스레드가 momory 필드값을 50으로 변경        
   > 2초 후 User1 스레드가 다시 실행상태가 되어 memory필드 값 출력시 User2가 저장한 50이 나옴          
```java
// 메인스레드가 실행
public class MainThreadExample{
   public static void main(String[] args){
      Calculator calculator = new Calculator();

      User1 user1 = new User1(); //User1스레드 생성
      user1.setCal(calculator); //공유객체 설정
      user1.start(); //User1스레드 시작

      User2 user2 = new User2(); //User2스레드 생성
      user2.setCal(calculator); //공유객체 설정
      user2.start(); //User2스레드 시작
   }
}
```
```java
//공유객체
public class Calculator{
   private int memory;
   public int getMemory(){
      return memory;
   }

   public void setMemory(int memory){
      this.memory = memory;
      try{
         Thread.sleep(2000); // 스레드를 2초간 일시정지
      }catch(InterruptedException e){...}

      // [출력] 스레드이름 : 메모리값
      System.out.println(Thread.currentThread().getName()+" : "+this.memory);
   }
}
```
```java
public class User1 extends Thread{
   private Calculator calculator;
   public void setCal(Calculator calculator){
      this.setName("User1"); //스레드 이름을 User1로 저장
      this.calculator = claculator; // 공유객체인 Calculator를 필드에 저장
   }
   public void run(){
      calculator.setMemory(100); //공유객체인 Calculator의 메모리에 100 저장
   }
}
```

```java
public class User2 extends Thread{
   private Calculator calculator;
   public void setCal(Calculator calculator){
      this.setName("User2"); //스레드 이름을 User2로 저장
      this.calculator = claculator; // 공유객체인 Calculator를 필드에 저장
   }
   public void run(){
      calculator.setMemory(50); //공유객체인 Calculator의 메모리에 100 저장
   }
}
```
- ❷ 동기화 메소드로 수정된 공유객체             
   > setMemory()메소드에 synchronized 사용하여 동기화 메소드로 변경                  
   > User1 스레드가 setMemory()를 실행할 동안 User2스레드가 setMemory() 실행불가                 
   > User1은 100, User2는 50이 출력                
```java
public class Calculator {
   private int memory;
   public int getMemory(){
      return memory;
   }
   public synchronized void setMemory(int memory){
      this.memory = memory;
      try{
         Thread.sleep(2000);
      }catch(InteruptedException e){...}
      System.out.println(Thread.currentThread().getName()+" : "+this.memory);
   }
}
```

- ❸ 동기화 블록
   > synchronized(this)를 통해 동기화 블록 설정                  
   > this의 의미 : `공유객체인 Calculator의 참조(잠금대상)`                 
   > 스레드가 동기화 블록으로 들어가면 this(Calculator 객체)를 잠그고, 동기화 블록을 실행              
   > 동기화블록을 모두 실행할 때까지다른 스레드들은 this(Calculator 객체)의 모든 동기화메소드 또는 동기화 블록을 실행불가                 
```java 
public void setMemory(int memory){
   synchronized(this){
      this.memory = memory;
      try{
         Thread.sleep(2000);
      }catch(InteruptedException e){...}
      System.out.println(Thread.currentThread().getName()+" : "+this.memory);
   }
}
```


# 스레드 상태
### 스레드 상태 종류
- 스레드 객체를 생성하고, `start()메소드 호출시` 바로 스레드가 실행되는 것이 아닌 `실행대기상태`가 됨
- 스레드는 `실행대기상태와 실행상태를 번갈아`가면서 자신의 run()메소드를 조금씩 실행함
- 실행상태에서 실행대기상태가 아닌 일시정지상태로 가기도 함 
   - `실행대기상태` : 아직 스케줄링 되지 않아 실행을 기다리고 있는 상태
   - `실행(Running)상태` : 실행대기상태에 있는 스레드 중에서 스레드 스케줄링으로 선택된 스레드가 CPU를 점유하고, run()메소드를 실행하는 상태
   - `일시정지상태` : 스레드가 실행할 수 없는 상태이며, 스레드가 `다시 실행상태로` 가기 위해서는 `일시정지상태에서 실행대기상태로 가야함`   
   - `종료상태` : 실행상태에서 더이상 실행할 코드가 없어 run()메소드가 종료될 때

### getState()메소드
   - Thread 클래스의 getState()메소드 활용하여 `스레드 상태` 확인 가능
   - 스레드 상태에 따라 `Thread.State 열거상수`를 리턴함
      > 객체생성 : NEW              
      > 실행대기 : RUNNABLE         
      > 일시정지 : WAITING, TIMED_WAITING, BLOCKED       
      > 종료 : TERMINATED           
```java
public class StatePrintThread extends Thread {
   private Thread targetThread;

   public StatePrintThread(Thread targetThread){
      this.targetThread = targetThread;
   }
   public void run(){
      while(true){
         Thread.State state = targetThread.getState(); // 스레드 상태 얻기
         if(state == Thread.State.NEW) { // 객체생성상태일경우 실행대기상태로 만듦
            targetThread.start();
         }
         if(state == Thread.State.TERMINATED){ // 종료상태일경우 while문을 종료함
            break;
         }
      }
   }
```
```java
public class TargetThread extends Thread{
   public void run(){...}
}
```
```java
public class ThreadStateExample{
   public static void mian(String[] args){
      StatePrintThread spt = new SatePrintThread(new TargeThread());
      spt.start();
   }
}
```
## 스레드 상태 제어
   - `스레드 상태제어` : 실행중인 스레드의 상태를 변경하는 것
### Thread.sleep()
- 주어진 시간동안 `일시정지`, 주어진시간이 지나면 자동적으로 실행대기상태가 됨
- `Thread.sleep(1000)`; 1초동안 일시정지상태, 밀리세컨드(1/1000)단위
- 주어진 시간이 되기전에 interrupt()메소드가 호출되면 InterruptedException이 발생하므로 예외처리 반드시 필요함
```java
try{
   Thread.sleep(3000);
}catch(InterruptedException e){
   // thread.interrupt(); 호출시 실행됨
   // 실행대기 또는 실행상태에서는 InterruptedException이 발생하지 않음
}
```

### thread.interrupt()
- run()메소드를 정상종료 시킬 수 있음
   - 스레드가 ⭐️일시정지상태⭐️에 있을때 **InterruptedException 예외를 발생**시키는 역할
   - stop()메소드로 스레드를 갑자기 종료시, 스레드가 사용중이던 자원들이 불안전한 상태로 남겨져 사용을 권장하지 않음
- 스레드가 ❗실행대기❗ or ❗실행상태❗에서는 InterruptedException이 발생하지 않음
   - 스레드가 일시정지상태가 되지 않으면 interrupt()메소드는 의미가 없음 ⇨ 일시정지상태로 만들기위해 가장 짧은 시간인 `Thread.sleep(1)을 호출`해야 함
   - 일시정지를 만들지않고, interrupt() 호출되었는지 확인하는 2가지 방법
      - `boolean status = Thread.interrupted();` // 정적메소드
      - `boolean status = objThread.isInterrupted();` //인스턴스 메소드
```java
public class printThread extends Thread {
   public void run(){
      try{ 
         while(true){
            System.out.println("실행중");
            // InterruptedException 예외 발생시키기 위해서 sleep()호출
            Thread.sleep(1); 
         }
      } catch(InterruptedException e){...}
      System.out.println("실행종료");
   }
}
```
```java
public class printThread extends Thread {
   public void run(){
      while(true){
      System.out.println("실행중");
         if(Thread.interrupted()) { // Thread.sleep(1)을 사용하지 않고, while문 빠져나옴
            break;
         }
      }
      System.out.println("실행종료");
   }
}
```

### Thread.yield()
- `실행중`에 우선순위가 동일한 다른 스레드에게 실행을 양보하고 `실행대기상태가 됨`
- 반복문에서 무의미한 반복이 되지 않도록 도와줌
   > work가 false라면 while문은 어떠한 실행문도 실행하지 않고, 무의미한 반복을 함              
   > Thread.yield()를 통해 work가 false라면 다른 스레드에게 실행기회를 줄 수 있음                   
```java
public void run(){
    while(true){
        if(work){
            System.out.println("Thread A 작업 내용 : ");
        }
        else{
            Thread.yield(); 
        }
    }
}
```

### thread.join()
- 다른 스레드의 종료를 기다리는 메서드
   - join()메소드를 호출한 스레드는 일시정지상태가 됨                
   - 실행대기상태로 가려면, join()메소드를 멤버로 가지는 스레드가 종료되거나, 매개값으로 주어진 시간이 지나야 함               
<img src="https://user-images.githubusercontent.com/67494127/154838497-29db63bb-8c58-4d09-99d6-0b9361860d58.png" width="50%" height="80%">                  

   > threadB.join()을 호출하면 ThreadA는 일시정지(Timed-Waiting) 상태가 됨                     
   > ThreadA는 ThreadB의 종료를 기다렸다가 종료되었을 때, 실행대기(Runnable) 상태가 됨                             

### wait(), notify(), notifyAll()
- Thread 클래스가 아닌 ⭐️Object 클래스에 선언된 메서드⭐️
   - 모든 공유객체에서 호출이 가능함
   - 주의❗ 이 메소드들은 `동기화 메서드 or 블록에서만` 호출할 수 있음
- 2개의 스레드를 교대로 번갈아가며 실행해야 할 경우 사용
- 정확한 교대작업을 위해 자신의 작업이 끝나면 상대방스레드를 일시정지상태에서 풀어주고, 자신은 일시정지상태로 만드는 것           
   > 한 스레드가 작업을 완료하면 notify()메소드를 호출 ⇨ 일시정지상태에 있는 다른 스레드를 실행대기상태로 만듦            
   > 자신은 2번 작업되지 않도록 wait()메소드 호출 ⇨ 일시정지상태로 만듦               
- wait() : 동기화(synchronized)블록 내에서 스레드를 일시정지상태로 만듦
   - 매개값으로 시간이 주어지지 않으면 notify() of notifyAll()에 의해 실행대기상태로 감
   - wait(long mills) : notify()하기전에 매개값으로 주어진 시간이 지나면 자동적으로 실행대기상태가 됨
- notify() : 동기화 블록내에서 wait()에 의해 일시정지상태가 된 스레드 중 1개를 실행대기상태로 만듦
   - notifyAll() : wait()에 의해 일시정지상태가 된 모든 스레드들을 실행대기상태로 만듦

# 데몬스레드
- 주스레드의 보조역할을 하는 스레드
   - 주스레드가 종료되면 같이 종료되는 특징을 가짐
   - 데몬스레드 적용 ex) 워드프로세서의 자동저장기능, 가비지컬렉션, 미디어플레이어의 음악재생
- 스레드를 데몬으로 만들기 위해 ⇨ 주 스레드가 `데몬이 될 스레드의 setDaemon(true)`을 호출하면 됨
- 주의❗ start()메소드가 호출되고 나서 setDaemon(true)를 호출하면 IllegalThreadStateException이 발생
   - start()메소드 호출 전에 setDaemon(true)를 호출해야 함

```java
public static void main(String[] args){
   AutoSaveThread thread = new AutoSaveThread();
   thread.setDaemon(true); // start()메소드 호출전에 setDaemon(true)호출해야 함
   thread.start();
}
```