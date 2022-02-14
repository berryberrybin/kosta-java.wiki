# **데이터 타입**
### 1. 기본타입 (primitive type)
   - 정수, 실수, 문자, 논리 리터럴을 저장하는 타입
   - 기본타입으로 선언된 변수는 **실제값을 변수 안에 저장**
      > 종류        
      > - 정수타입 : byte, char, short, int, long
      > - 실수타입 : float, double
      > - 논리타입 : boolean    

### 2. 참조타입 (reference type)
   - 객체(Object)의 번지를 참조하는 타입
      > 종류 : 배열타입, 열거타입, 클래스, 인터페이스
   - 참조타입으로 선언된 변수는 **메모리 번지 값을 가짐**
   - 참조변수의 ==, != 연산 ⇨ 동일한 객체를 참조하는지 체크함 (즉, 주소값을 비교함)
   - 참조타입변수는 null 값을 가질 수 있음 
      - 힙 영역의 객체를 참조하지 않는다는 뜻
      - null값은 초기값으로도 사용됨 (null로 초기화된 참조변수는 스택영역에 생성됨)
      - 참조타입변수가 null을 가지고 있을 경우, 참조타입변수는 사용 불가 
```java
int[] intArray = null;
intArray[0] = 10; // NullpointerException 발생

String str = null;
System.out.println(str.length()); // NullpointerException 발생
```

# **메모리 사용 영역**
### 1. 메소드(Method) 영역
   - JVM이 시작할때 생성되고, 모든 스레드가 공유하는 영역
   - 코드에서 사용되는 클래스(~.class)들을 클래스 로더로 읽어  `런타임상수풀, 필드데이터, 메소드코드, 생성자코드`를 **클래스별**로 분류해서 저장함.

### 2. 힙(heap) 영역
   - 객체와 배열이 생성되는 영역
   - 힙영역에 생성된 객체or배열은 ⇨ JVM 스택 영역의 변수 or 다른 객체의 필드에서 참조함.
   - 참조하는 변수나 필드가 없다면 ⇨ JVM은 `GarbageCollector`를 실행시켜 쓰레기객체를 힙영역에서 자동으로 제거함
   
### 3. JVM 스택(Stack) 영역
   - JVM 스택영역은 각 스레드 마다 하나씩 존재함, 스레드가 시작될때 할당됨
   - JVM 스택은 메소드 호출할 때마다 ⇨ `프레임(Frame)`을 추가(push)하고,      
     메소드 종료되면 ⇨ `해당 프레임`을 제거(pop)하는 동작 수행함
   - 프레임 내부에는 `로컬 변수 스택`이 있으며, 기본타입변수와 참조타입변수가 push되거나 pop된다.
      - 변수가 이 영역에 생성되는 시점은 초기화가 될 때임 (즉, 최초로 변수에 값이 저장될 때)
      - 변수가 선언된 블록 안에서만 스택에 존재하고, 블록을 벗어나면 스택에서 제거됨
   - 기본타입과 참조타입 데이터 저장영역 비교
      - `변수는 스택영역`에 생성되고, `객체는 힙영역`에 생성됨
      - **기본타입변수는 스택영역에 직접 값을 가지고 있음**         
         > `int age = 23;`         
         > 변수 age는 스택영역에 생성됨           
         > int는 기본타입변수로 age가 직접 값을 저장하고 있음 (age에 23이 저장되어있음)            
      - **참조타입변수는 값이 아니라 힙영역이나 메소드 영역의 객체 주소를 가짐**
         > `String animal = "토끼";`               
         > 변수 animal은 스택영역에 생성됨              
         > String 객체는 힙영역에 생성됨 (토끼가 힙영역에 저장됨)            
         > String클래스는 참조변수로 animal은 힙영역의 `String객체주소값`을 갖고 있음.
# **String 타입**
1. Strng 변수 선언 방법
   - `String animal = "토끼";`
   - 문자열은 String 객체로 생성되고, 변수는 String 객체를 참조함.
      - ex) animal 변수는 ⇨ 스택영역에 생성되고, String 객체의 주소값이 저장됨    
            문자열 리터럴인 "토끼"는 ⇨ 힙영역에 String 객체로 생성됨.    

2. String 객체생성 및 문자열 비교
   - 문자열 리터럴이 동일하다면 String 객체를 공유하도록 되어있음.
   - new 연산자 사용해 직접 String객체 생성시 서로 다른 객체 참조함
      - [ **new 연산자** ]    
         - 객체 생성 연산자라고 함
         - 힙영역에 새로운 객체를 만들때 사용하는 연산자

```java
String name1 = "슈비";
String name2 = "슈비"; // name1과 name2는 동일한 String 객체 참조

String name3 = new String("슈비");
String name4 = new String("슈비"); // name3과 name4는 서로다른 String객체를 참조
```
   - 동일한 String 객체인지 다른 String 객체인지 상관없이 문자열만 비교할때는 `equals()메소드` 사용
      - ex) name3과 name4가 동일한 문자열인지 비교시 `boolean result = name3.equals(name4);`

3. String 초기값
   - String 변수는 참조타입이므로 초기값으로 null 대입할 수 있음. 
   - null은 String 변수가 참조하는 String 객체가 없다는 뜻
   - 참조를 잃은 String 객체는 JVM이 garbage collector를 작동시켜 메모리에서 자동 제거함.

```java
String hobby = "여행";
hobby = null; // null을 대입하여 더이상 String 객체를 참조하지 않도록 할 수 있음
```

# **배열 타입**
### 1. 배열이란?
   - 같은 타입의 데이터를 연속된 공간에 나열시키고, 각 데이터에 인덱스(index)를 부여해 놓은 자료구조
   - 배열은 같은 타입의 데이터만 저장 가능
      - 배열은 선언과 동시에 저장할 수 있는 데이터 타입이 결정됨
      - 다른 타입의 값 저장시 ⇨ Type mismatch(타입불일치) 컴파일 오류 발생
   - 한번 생성된 배열은 길이를 늘리거나 줄일 수 없음
   - 배열변수는 참조변수에 속함
      - 배열도 객체이므로 힙영역에 생성
      - 배열 변수는 힙영역의 배열 객체를 참조함
   - 참조할 배열 객체가 없다면 배열 변수는 null값으로 초기화 가능
      - ex) 타입[ ] 변수 = null;
      - 배열 변수가 null값을 가진 상태에서 변수[인덱스]로 값을 읽거나 저장시 NullPointerException이 발생함
   - 배열 변수는 배열을 생성하고, 참조하는 상태에서 값을 저장하거나 읽어야 함

### 2. 배열 생성

**1) 값 목록으로 배열 생성**
```java
String[] animals = { "토끼", "다람쥐", "호랑이" } ; 
animals[1] = "고양이"; // 다람쥐를 고양이로 변경 
```

   - 배열 변수를 이미 선언한 후에 다른 실행문에서 중괄호 사용한 배열 생성은 허용되지 않음
   - `배열 변수를 미리 선언한 후`, 값 목록들이 나중에 결정되는 상황이라면 `new 연산자 사용`해서 값 목록 지정해야 함
```java
타입[] = 변수;
변수 = { 값0, 값1, 값2, 값3 }; // 컴파일 에러
변수 = new 타입 [] { 값0, 값1, 값2, 값3 }; // 사용 가능
```
**2) new 연산자로 배열 생성**
   - 값의 목록을 가지고 있지 않지만, 향후 값들을 저장할 배열을 미리 만들고 싶을때 new 연산자 사용
   - new 연산자로 배열을 처음 생성할 경우, 배열은 자동적으로 **기본값으로 초기화됨**
```java
boolean[] check = new boolean[3]; // 기본값 false로 초기화 됨
int[] scores = new int[5]; // scores[0]~scores[4]까지 모두 기본값 0으로 초기화 됨
scores[0] = 80;
scores[1] = 95;
scores[5] = 100;// ArrayIndexOutOfBoundsException 발생
```
### 3. 배열 길이
   - 배열의 길이 : 배열에 저장할 수 있는 전체 항목 수 
   - 배열 객체의 length 필드를 사용 (필드는 객체 내부의 데이터를 의미함)
```java
int[] intArray = {10,20,30};
int num = intArray.length; // 배열 intArray의 길이 3이 num에 저장됨
intArray.length = 10;// 잘못된 코드 - length는 읽기전용필드이기 때문에 값을 바꿀 수 없음
```

### 4. 다차원 배열
```java
int[][] scores = { {65, 70},{90, 95}};
int score = scores[1][1]; // 95 해당
```

```java
int[][]scores = new int[2][3]; // 3개의 배열 객체를 생성함

scores.length; // 배열 변수인 scores는 길이가 2인 배열 A를 참조
scores[0].length; // 배열 A의 scores[0]은 길이가 3인 배열 B를 참조
scores[1].length; // 배열 A의 scores[1]은 길이가 3인 배열 C를 참조
```

```java
int[][]scores = new int[3][]; // 계단식 구조 배열
scores[0] = new int[2]; // 0 0
scores[1] = new int[3]; // 0 0 0
scores[2] = new int[4]; // 0 0 0 0

scores.length //2
scores[0[.length //2
scores[1].length //3
scores[2].length //4
```
### 5. 객체를 참조하는 배열
   - 기본타입(byte, char, short, int, long, float, double, boolean)배열은 각 항목에 직접 값을 가짐
   - 참조타입(클래스, 인터페이스) 배열은 각 항목에 객체의 번지를 가지고 있음
      > Ex) String은 클래스 타입            
      > String[] 배열은 각 항목에 문자열이 아닌, String 객체주소를 가지고 있음             
      > 즉, String 객체를 참조하게 됨              

```java
String[] strArray = new String[3];
strArray[0] = "강아지";
strArray[1] = "강아지";
strArray[2] = new String("강아지");

strArray[0] == strArray[1]; // true (같은 객체 참조)
strArray[0] == strArray[2]; // false (다른 객체 참조)
strArray[0].equals (strArray[1]); // true (문자열이 동일)
```

### 6. 배열 복사
- System.arraycopy()메소드 사용
- System.arraycopy(Object src, int srcPos, Object dest, int destPos, int lenght);
   > `src` : 원본 배열 / `srcPos` : 원본배열에서 복사할 항목의 시작 인덱스
   > `dest` : 새배열 / `destPos` : 새배열에서 붙여넣을 시작 인덱스
   > `lenght` : 복사할 개수

```java
public class ArrayCopyExample{
   public static void main(String[] args){
      String[] oldStrArray = {"cat","dog","lion"};
      String[] newStrArray = new String[5];

      System.arraycopy(oldStrArray,0,newStrArray,0,oldStrArray.length);

      for(int i=0;i<newStrArrya.lenght;i++){
         System.out.print(newStrArrya[i]+","); // cat, dog, lion, null, null 출력
      }
   }
}
```
