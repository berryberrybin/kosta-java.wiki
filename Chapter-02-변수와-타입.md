# **변수**
### 1. 변수란?
   - 데이터를 저장하는 공간
   - 한가지 타입, 한가지 값만 저장 가능
   - 값 변경이 가능함

### 2. 변수 선언
   - 변수 선언 :  `int age;` `int x,y,z;`
   - 변수이름은 메모리 주소에 붙여진 이름 (프로그램은 변수이름을 통해 메모리주소에 접근하여 그곳에 값을 저장하거나 값을 읽음)
   - 변수 명명 규칙
      1) 첫번째 글자 : **문자, $, _** 가능 (숫자는 불가능)
      2) 영어 대소문자가 구분됨
      3) camel 표기법 사용 (ex. firstName, carBodyColr)
      4) 문자 수(길이) 제한 없음
      5) 자바 예약어 사용 불가

### 3. 변수의 사용 범위
   - 변수는 선언된 블록 내에서만 사용이 가능함
     1) 지역변수 : method 내부에 선언된 변수
        - 선언된 영역(method) 내에서만 접근 가능
        - 사용 전에 반드시 초기화 필수
        - 지역변수 앞에는 제한자 올 수 없음
 
     2) 전역변수 : class 내부에 선언된 변수
        - 모든 method에서 접근 가능
        - 객체가 생성되는 시점에 **자동 초기화됨**
```java
class VariableTest {
    public static void main(String[] args) {
        Test t = new Test();
        t.aa();
        t.bb();
    }
}

class Test {
    public int a; // 전역변수
    private String name; // 전역변수

    public void aa() {
        int a = 10; // 지역변수
        String addr; // 지역변수

        System.out.println(a); // 10 출력됨
        System.out.println(this.a); // 0 출력됨 (this.은 전역변수 의미함 -자동초기화됨)
        System.out.println(name); // 전역변수 this. 없이도 사용 가능
        System.out.println(this.name); // 지역변수와 전역변수 이름이 같을 경우 this.을 통해 구분
        // System.out.println(addr);  (에러) addr은 지역변수이므로 초기화 해야 함
        // System.out.println(this.addr); (에러) 지역변수 앞에 this 사용불가
    }

    public void bb() {
        System.out.println(a); // 0 출력됨 => 전역변수 의미함
        System.out.println(this.a); // 0 출력됨
        System.out.println(name); // null
        System.out.println(this.name); // null
    }
}

```

# **데이터 타입**
### 1. Object 타입 (참조타입)
   - String : 문자열 타입 `"Apple is red"`

### 2. primitive 타입 (기본타입)

|      |1byte|2byte|4byte|8byte |
|------|-----|-----|-----|------|
|정수타입|byte |short|int  |long  |
|실수타입|     |     |float|double|
|문자   |     |char |     |      |
|논리타입|boolean|   |     |     |

  - 메모리에는 0과 1을 저장하는 최소 기억단위 bit가 있음
    - 8bit = 1byte
       
  - byte = - 2<sup>n-1</sup> ~ 2<sup>n-1</sup>-1   (n은 bit수)
     - 2<sup>n-1</sup>-1인 이유는 0을 포함되기 때문
     - ex) 1byte = -128~127 (- 2<sup>7</sup> ~ 2<sup>7</sup>-1)
     - byte 변수는 127을 넘어서는 순간 최소값인 -128로 다시 저장됨
        1) 1byte는 0과 1이 8개로 구성된 이진수로 표현가능
        2) 최상위 비트(MSB: Most Significant Bit)는 정수값의 부호를 결정함 (0 : 양의정수, 1이면 음의정수)
        3) 실제 정수값은 나머지 7개의 bit로 결정됨
  - char 타입
    - 모든 문자를 유니코드로 처리함
    - `char c ='';`  작은따옴표(')연달아 붙인 빈(empty)문자 대입시 컴파일 에러 (String은 "" 연달아 붙인 빈문자 가능)
    - `char c =' ';` 공백(유니코드:32)를 하나 포함해서 초기화 해야 함
    - 유니코드는 음수가 없기 때문에 char 타입의 변수에는 음수 값 저장불가

```java
char c = 'A';
int uniCode = c;  // 'A'의 유니코드 65를 알 수 있음
```
  - int 타입
     - 정수 연산을 하기 위한 기본 타입
     - int타입의 저장 범위를 넘어서는 큰 정수는 반드시 'L'을 붙여줌으로써 long타입으로 초기화 해줌
     - byte타입 이나 short타입 변수를 + 연산시 int타입으로 변환 후 연산되며, 결과도 int타입 
```java
           byte a = 2; byte b =3;
           byte c = (byte)(a+b); // 결과가 int이므로 byte로 casting해야함
```

  - 실수 타입
     - 실수 리터럴의 기본 타입은 double로 간주 
     - float타입은 리터럴 뒤에 f나 F붙여야 함(float var = 3.14F)
     - 실수는 정수와 달리 부동 소수점 방식으로 저장됨
        - 형태 :  `+ m x 10<sup>n`  ( 부호, m:가수, n:지수 )
        - ex) 1.2345 부동소수점 방식으로 표현하면, `0.12345 x 10<sup>1` (가수는 0.12345, 지수 1)

# **타입 변환**
### 1. 자동 타입 변환
   - 작은 크기를 가지는 타입이 큰 크기를 가지는 타입에 저장될때 발생함
   - byte(1) < short(2) < int(4) < long(8) < **float(4)** < double(8)
      - 주의!! float은 4byte이지만 표현할 수 있는 값의 범위가 더 크기때문에 int와 long보다 더 큰 타입으로 표시
      - ex) `int intValue = 200; double doulbeValue = int Value; // 200.0 저장됨`  
      - ex) `char charValue = 'A'; int intValue = charValue; // 65가 저장됨`  
      - ex) `byte byteValue = 65; char charValue = byteValue; // 컴파일 에러`

            - char 범위는 0~65535로 음수저장불가 
            - 음수가 저장될 수 있는 byte타입을 char 타입으로 자동 변환 불가  
            - 강제타입변환해야 함 `char charValue = (char)byteValue;`   
### 2. 강제 타입 변환 (Casting)
   - 강제적으로 큰 데이터 타입을 작은 데이터 타입으로 쪼개서 저장하는 것
      - ex) `long longValue = 300;  int intValue = (int)longValue;`
   - int 타입은 char 타입으로 자동 변환되지 않으므로 Casting함
   - 실수타입은 정수타입으로 자동 변환되지 않으므로 Casting함
      - `doulbe doubleValue = 3.14;  int intValue = (int)doubleValue; // intValue는 정수부분인 3만 저장됨.  `
### 3. 연산식에서의 자동 타입 변환 (Casting)
   - 정수연산은 int가 기본 : 4byte보다 작은타입(byte,char,short)은 int로 변환 후 연산 수행됨
      - ex) `char ai = 'A';` `int result = ai + 1 ;` `char na = (char) result;`

   - 피연산자 중 하나가 long타입이라면 : 다른 피연산자(byte,char,short,int)도 long타입으로 자동타입변환됨
   - 피연산자 중 하나라도 "doulbe 또는 실수 리터럴"이 있다면 : 다른 피연산자(byte,char,short,int,float,double)도 double타입으로 자동타입변환됨
