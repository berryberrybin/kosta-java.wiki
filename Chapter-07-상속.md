# 상속
- 객체지향 프로그램에서도 부모클래스의 멤버를 자식클래스에게 물려줄 수 있음.
   - 부모클래스 = 상위클래스
   - 자식클래스 = 하위클래스 = 파생클래스
- 상속 장점
   - **코드 중복 줄여줌** : 이미 잘 개발된 클래스를 재사용해서 새로운 클래스를 만들기 때문
   - **유지보수 시간이 최소화됨** (클래스 수정 최소화): 부모클래스를 수정하면 모든 자식 클래스들도 수정되기 때문
- 상속 불가 범위
  - 부모 클래스에서 `private 접근 제한`을 갖는 필드와 메소드는 `상속 대상에서 제외`됨.
  - 부모 클래스와 자식클래스가 `다른 패키지에 존재`한다면 `default 접근 제한`을 갖는 필드와 메소드도 `상속 대상에서 제외됨`

### 클래스 상속 (extends)
- 자식 클래스 선언할때 어떤 부모 클래스를 상속 받을지 결정 (자식이 부모를 선택함)
- `class 자식 클래스 extends 부모클래스 {  }`
- `다중상속 불가 !!` : extends 뒤에는 단 하나의 부모 클래스만 와야한다.

### 부모 생성자 호출 (super)
- 모든 객체는 클래스의 생성자를 호출해야만 생성됨
   > 자식 객체를 생성하면 ⇨ 부모 객체가 먼저 생성되고, 자식 객체가 그 다음에 생성됨 
   > 부모생성자는 자식생성자의 맨 첫줄에서 호출됨
- `super(매개값, ...)`는 매개값의 타입과 일치하는 부모 생성자를 호출함
   - 부모의 기본생성자가 존재하면(생성자가 선언되어있지 않으면 자동생성되어 생략되어있기도 함)           
      ⇨ 자식생성자에 super();가 자동적으로 추가됨
   - 부모클래스에 기본생성자가 없고, `매개변수가 있는 생성자만 있다면` (기본생성자를 자동으로 만들어 주지 않음)               
      ⇨ 자식 생성자에서 반드시 부모생성자 호출을 위해 `super(매개값)를 명시적으로 호출`해야 한다.
```java
public class people{
   public String name;
   public String ssn;
   // 부모 클래스에서 생성자를 직접 생성하여 기본생성자가 자동으로 만들어지지 않음
   public People(String name, String ssn){ 
      this.name = name;
      this.ssn = ssn;
   }
}

public class Student extends People{
   public int studentNo;
   pubilc Student(String name, String ssn, int studentNo){
      super(name, ssn); 
      // 부모의 기본생성자가 없기 때문에 super()사용해 부모생성자 직접 호출해야함
      this. studentNo = student No;
   }
}
```
### 메소드 재정의 (@Override)
- 메소드 오버라이딩
   - 상속된 메소드의 내용이 자식클래스에 맞지 않을 경우, `자식클래스에서 동일한 메소드를 재정의` 하는 것
   - 부모의 메소드와 동일한 시그너처(리턴타입, 메소드 이름, 매개변수 리스트)를 가져야 함
   - 접근제한을 더 강하게 오버라이딩 불가    
      - 자식은 부모보다 제한 범위가 넓어야 함
      - ex.부모가 public이면 자식은 private, default 사용 불가
   - 새로운 예외를 throws 할 수 없다
   - 자식클래스에서 부모클래스의 메소드를 오버라이딩했을 경우
      - 부모클래스의 메소드는 숨겨지고, 오버라이딩 된 자식메소드만 사용됨
      - 자식클래스 내부에서 오버라이딩된 부모클래스 호출해야 할 경우, super키워드 붙여서 부모메소드 호출 가능

# Final

### Final 클래스
   - 상속불가

### Final 메소드
   - 오버라이딩 불가

### Final 필드
   - 초기값 설정후, 값 변경 불가
   - `final 변수명` : 객체 생성시 다른 값 초기화 가능
   - `static final` 변수명 : 상수를 의미함. 선언시 초기화 해야하며, 생성자에서 초기화 불가

# protected 접근 제한자
   - public과 default 접근 제한의 중간쯤 해당함
   - 같은 패키지에서는 default와 같이 접근제한이 없지만, `다른 패키지`에서는 `자식 클래스만 접근 허용`

# 타입변환과 다형성
   - 다형성을 위해 자바는 부모클래스로 타입변환을 허용함
   - 부모타입에 모든 자식 객체가 대입될 수 있다. 
### 자동타입변환(Promotion)
   - 자식타입은 부모타입으로 자동타입변환 가능하다.
      > `Cat cat = new Cat();`
      > `Animal animal = cat; // Animal animal = new Cat();`
   - 부모타입으로 자동타입 변환된 이후에는 `부모클래스에 선언된 필드와 메소드만!! 접근이 가능함`
      > `Parent p = new Child();`했다면        
      > Child에서만 선언된 멤버와 메소드 사용 불가       
      > Parent에서만 선언된 멤버와 메소드만 사용 가능        
   - 예외❗❗ 메소드가 자식클래스에서 `오버라이딩` 되었다면, `자식클래스의 메소드가 대신 호출`된다. 

### 강제타입변환(Casting)
   - 자식타입이 부모타입으로 자동변환한 후, 다시 자식타입으로 변환할때 강제타입변환해서 사용 가능
   - `자식클래스 변수 = (자식클래스) 부모클래스타입;`

```java
class Parent{ }
class Child extends Parent{
   Parent p = new Child(); // 자식타입을 부모타입으로 자동변환을 선행해야 함
   // Child ch = p; 캐스팅 없이 사용불가
   Child ch = (Child)p; // 강제타입변환 Casting
}
```


### 객체타입 확인 (instanceof)
   - 강제타입 변환은 자식 타입이 부모타입으로 변환되어 있는 상태에서만 가능함
   - 부모타입의 변수가 부모객체를 참조할 경우, 자식 타입으로 변환 불가
```java
class Parent{ }
class Child extends Parent{
   Parent p = new Parent();
   // Child ch = (Child)p; 에러!! 강제타입 변환을 할 수 없음
   // new Parent()이기 때문에 자식타입을 자동변환 하지 않아서 캐스팅 불가 
}

public class Instanceofexample{
   public static void method1(Parent parent){
      if(parent instanceof Child){
         Child child = (Child) parent;
         System.out.println("method1 - Child변환 성공) // 성공 출력됨
      } else{
         System.out.println("method1 - Child변환 실패)
      }
   }
}
```
   - `instanceof`는 어떤 변수가 객체 타입이 될 수 있는지 비교하는 연산자
   - 상속관계일때만 사용하며, ObjectDownCating하기 전에 `instanceof 연산자로 확인`하고 안전하게 강제타입변환하는 것이 좋음

# 추상클래스 (abstract)
- 추상(abstract) : 실체 간에 공통되는 특성을 추출한 것
   - 실체클래스 : 객체를 직접 생성할 수 있는 클래스(자식)
   - 추상클래스 : 실체클래스들의 공통적인 특성(필드,메소드)을 추출해서 선언한 클래스(부모)
   - 추상클래스와 실체클래스는 `상속관계`를 가짐

- 추상클래스는 객체를 직접 생성해서 사용 불가 
   - new연산자 사용해서 인스턴스 생성불가
   - 추상클래스는 새로운 실체클래스를 만들기 위해 부모클래스로만 사용됨
   - 상속을 통해 자식클래스만 만들 수 있음

- 추상클래스 선언
   - ⭐️`abstract`를 붙여서 사용. 
   - `public abstract class 클래스 {  }`

- 추상메소드와 오버라이딩
   - 추상메소드 필요한 상황   
      > 메소드의 실행내용이 동일하다면 추상클래스에 메소드를 작성하면 되지만,
      > 메소드의 선언만 통일하고, 실행내용은 실체클래스마다 달라야 하는 경우 사용        
      > ex) Animal 추상클래스에서 sound()라는 메소드 정의했을때,         
      > sound()메소드를 실체에서 작성하면 sound()메소드 작성을 까먹을 수 있음       
      > ⇨ 추상클래스에 sound()메소드를 추상메소드로 선언하면 문제 해결        
   - 메소드의 선언부만 있고, 메소드 실행내용인 {}중괄호가 없는 메소드
      - `[public | protected]  abstract  리턴타입 메소드명(매개변수,...);`
   - 하위클래스가 반드시 실행내용을 채우도록 강요하고 싶은 메소드가 있을 경우 사용
   - 자식클래스는 반드시 추상메소드를 재정의(오버라이딩)해서 실행내용을 작성해야 함 (작성하지 않으면 컴파일 에러 발생)

```java
public abstract class Animal{
   public String kind;
   public void breath(){
      System.out.println("숨을 쉽니다");
   }
   public abstract void sound();
}

public class Dog extends Animal{
   public Dog() { this.kind ="포유류";}
   @Override
   public void sound() { System.out.println("멍멍");}
}

public class Cat extends Animal{
   public Cat() { this.kind ="포유류";}
   @Override
   public void sound() { System.out.println("야옹");}
}
```

- ** sound()메소드 호출하는 방법 3가지 **

```java
public class AnimalExample{
   public static void main(String[] args){
      // 1) Dog와 Cat 변수로 호출
      Dog dog = new Dog();
      Cat cat = new Cat();
      dog.sound();
      cat.sound();

      //2) Animal변수로 타입변환해서 sound()메소드 호출
      // 자식타입은 부모타입으로 자동타입 변환 가능
      Animal animal = null;
      animal = new Dog();
      animal.sound();
      animal = new Cat();
      animal.sound();

      // 3) 메소드 다형성 적용
      // 부모타입의 매개변수에 자식객체를 대입해서 메소드 다형성 적용함
      animalSound(new Dog());
      animalSound(new Cat());
      public static void animalSound(Animal animal){ // new Dog와 new cat이 자동타입변환되어 Animal animal로 들어옴
         animal.sound(); // 재정의된 메소드 호출함
      }
   }
}
```
