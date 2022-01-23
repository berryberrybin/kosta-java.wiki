### **< 클래스 >**
1. 클래스 선언
  - 클래스이름.java 소스 파일 생성
  - 소스 파일을 열고, 다음과 같이 클래스 선언
  - `public class 클래스이름 {            }`
      클래스 이름은 첫글자 대문자

2. 클래스 생성시 주의 사항
    - Java 문서 안에서 여러개의 class는 작성 가능
        - public class는 1개만 작성 가능
        - public class가 있으면 반드시 **public클래스 이름**으로 파일명 지정해야 함
        -  예시)
             ```
              public class Car {
               }
              class Tire {
              }
             ```
               두개 이상의 클래가 선언된 소스파일(.java)을 컴파일 하면 바이트 코드 파일은 (.class) 클래스를 선언한 개수 만큼 생김
               Car.class와 Tire.class 가 각각 생성됨
               파일명을 Car로 하지 않으면 컴파일 에러가 남
    - main method가 있는 class 이름으로 파일명 저장
          public class 안에 메인 메소드 작성해야 함
    - class 앞에 modifier가 올 수 있는데 접근제어자 중 **public** or **생략(default)** 2가지 중 1가지만 사용 가능

### **< 객체 생성 >**
`클래스이름   변수이름   =   new    클래스이름 ( ) ;`
  `Test  t  =  new  Test ();`

### **< 메소드 >**

메소드는 class 내부에서만 만들 수 있음 !!
```
modifiers   returnType   메소드이름 (parameter) {
    기능 구현 ; 
}
``` 

1. modifiers  = 접근 제한자
    - 여러개 사용 가능하며,  default(생략) 아무것도 사용하지 않을 수 있다
    1) 접근제한자
         종류 :  private < default (생략) < protected < public
    2) 기타제한자
         종류 : static,  final,  abstract,  sychronized 등.

2. returnType 
     - 반드시 1개만 작성
     1) void  : return 값 없음
     2) 기본형 8가지 :  구현부 마지막줄에 **return 기본형값;**  필요
     3) Object Type  :  구현부 마지막줄에 **return 기본형값;**  필요

3. parameter =  매개변수 = 인수 = argument
     - (dataType 변수이름, dataType 변수이름, dataType 변수이름 ...)  형태로 작성
     - 여러개 들어 올 수 있으며, 생략도 가능

### **< 메소드 호출 방법 >**
1. static이 붙은 메소드 호출방법
   - 객체를 생성하지 않고 호출 가능
   - `class이름. method이름 (parameter) ;`
         (class이름 대문자)
2. 같은 class 내부에서 메소드 호출방법
   - `this. method이름 (parameter);`
3. 가장 일반적인 방법
   - 호출하려는 메소드를 감싸고있는 class의 객체 생성
      `클래스이름   변수이름   =   new    클래스이름 ( ) ;`
   - 생성된 객체 변수를 이용하여 method 호출
      `변수이름.  method이름 ();`