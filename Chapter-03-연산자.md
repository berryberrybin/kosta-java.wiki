# **연산자와 연산식**
### 1. 연산 방향과 우선순위
   - 단항, 이항, 삼항 연산자 순으로 우선순위 가짐
   - 산술, 비교, 논리, 대입 연산자 순으로 우선순위를 가짐
   - 단항과 대입 연산자를 제외한 모든 연산의 방향은 왼쪽에서 오른쪽이다 (->)
   - 복잡한 연산식에는 괄호()를 사용해서 우선순위를 정해준다.

# **단항 연산자**
### 1. 부호 연산자
   - 부호연산자란 : 양수 및 음수를 표시하는 +, -를 의미함
   - bolean타입과 char타입을 제외한 나머지 기본 타입에 사용 가능 
   - +연산자는 변수 값의 부호를 유지함!!

```java
ex) int x = -100;
int resultt1 = +x; // -100 (+연산자는 부호유지)
int resultt2 = -x; // +100 (-연산자는 음수는 양수로, 양수는 음수로 변경)
```

### 2. 증감 연산자 (++,--)
```java
ex) int x = 1;
int y = 1;
int result1 = ++x + 10; // x : 1->2, result1 =12
int result2 = y++ + 10 ; // result2 = 11, y : 1->2 
```
### 3. 논리 부정 연산자 (!)

# **이항 연산자**
### 1. 이항 연산자 (+, -, *, /, %)
    - long을 제외한 정수타입 연산은 int타입으로 산출 (JVM이 기본적으로 32비트 단위로 계산하기 때문)
    - 피연산자 중 하나라도 실수타입이면 실수타입으로 산출
```java
ex) int x = 10;
int y = 4;
int result1 = x / y ; // result1 = 2
double result2 = x / y ; // result2 = 2.0
double result3 = (x *1.0) / y; // result3 = 2.5
double result4 =  x / (double)y; // result4 = 2.5
```
### 2. 오버플로우 탐지
   - 산출타입으로 표현할 수 없는 값이 산출되었을 경우, 오버플로우가 발생하고 쓰레기값을 얻음
   - ex) 1000000 * 1000000을 int에 저장하려면 -727379968을 얻게 됨 (즉, long으로 받아야 함)
   - Integer.MAX_VALUE 혹은 Integer.MIN_VALUE를 통해 범위값 체크 필요함

### 3. 정확한 계산은 정수 사용
   - 부동소수점 타입(float, double)은 0.1을 정확히 표현 불가능
```java
ex) int apple = 1;
double pieceUnit = 0.1;
int num = 7;
doulbe result = apple - (num * piceUnit); // 1 - 0.7을 했는데 0.3이 아닌 0.299999999999로 출력
```
### 4. NaN과 Infinity 연산
   - 좌측 피연산자가 정수 타입인 경우 나누는 수인 우측 피연산자는 0을 사용 할 수 없다
       - ex) `5/0`   또는 `5%0`
       - 0으로 나눌 경우, 컴파일은 정상적이지만, `ArithmeticException(예외)` 발생함
       - 예외처리 : try {    } catch(ArithmeticException e) {  }
   - 실수 타입인 0.0 혹은 0.0f로 나누면 ArithmeticException이 발생하지 않고
       - `5/0.0` 연산 결과 `Infinity(무한대)` 발생
       - `5%0.0` 연산 결과 `NaN (not a number)` 발생
       - 예외처리 : `Double.isInfinite()`,  `Double.isNaN()` 메소드 이용
   - NaN 검사시 주의사항
       1) 입력 값이 NaN인지 조사시 == 연산자 사용불가
             - ex) if(입력값 == NaN) 사용불가
             - NaN은 != 연산자 제외한 모든 비교연산자 사용시 flase 값 리턴함
             - Doulbe.isNaN()메소드 사용해야 함
       2) NaN은 Doulbe.isNaN()메소드에 의해 Double로 변환되면 산술연산이 가능하므로 주의해야 함

### 5. 문자열 연결 연산자
   - 문자열을 서로 결합하는 연산자 + 사용
```java
ex) 
 "JDK" + 3 + 3.0 ; // 결과 : JDK 3 3.0 
 3 + 3.0 + "JDK" ; // 결과 : 6.0 JDK
```
### 6. 비교 연산자 
   - 동등 비교 : == , !=
   - 크기 비교 : > , < , >= , <=
   - String객체의 문자열만 비교 하고 싶으면 ==연산자 대신 equals()메소드 사용
```java
ex) 
 'A' == 65 // true 결과 :  'A'가 int형 65로 변환된 뒤 비교됨  
   3 == 3.0 // true 결과 :  int 타입 3이 double 타입 3.0 변환  
  0.1 == 0.1f // false 결과 :  부동 소수점 타입은 0.1을 정확히 표현 불가  
```

```java
ex) 
 String strVar1 = "토끼"; // 문자열 리터럴이 동일하다면 동일한 String객체 참조함
 String strVar2 = "토끼"; //  strVar1 과  strVar2는 동일한 객체 번지값 가짐
 String strVar3 = new String("토끼"); // 객체생성연산자 new로 생성한 새로운String 객체의 번지값을 가짐

 strVar1 == strVar2 // 결과 : true
 strVar2 == strVar3 // 결과 : flase  (string문자열만 비교하고 싶으면 equals()메소드 사용)
```   
### 7. 논리 연산자와 비트연산자
   - AND (&& 또는 &) : 모두 true일 때만 연산결과 true
   - OR  (|| 또는 |) : true가 1개라도 있으면 연산결과 true
   - XOR (^) : **양쪽 같으면 false**, 양쪽 다르면 true
   - NOT (!) : 피연산자의 논리값을 바꿈
```java
ex) 
 // ?가 어떤 값인지에 영향 받지 않고 답이 결정됨 
 false && ? // 논리연산자(&&, ||) 뒤에 연산하지 않음
 true || ?

 false & ? // 비트연산자(&, |) 뒤에 연산함  
 true | ?
```  

### 3. 삼항연산자
   - **변수타입 변수명 =  조건식 ?  값1 : 값2 ;**
   - 조건식이 true이면 결과는 값1이 나오고, false이면 값2가 나옴
   - ex) `char grade = (score > 90) ? 'A' : 'F' ;`
