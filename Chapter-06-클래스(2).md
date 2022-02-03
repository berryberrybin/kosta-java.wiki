# **인스턴스 멤버와 this**
   - 인스턴스 멤버란 객체(인스턴스)를 생성한 후 사용할 수 있는 필드와 메소드를 말함
   - this는 주로 생성자와 메소드의 매개변수 이름이 필드와 동일할 경우, 인스턴스 멤보인 필드임을 명시하고자 할때 사용

```java
   public class Car{
      String model; // 필드
   
      Car(String model){ // 생성자
         this.model = model;
         // this.modle은 자신이 갖고 있는 model 필드를 뜻함
         // 뒤쪽 = model은 생성자의 매개변수 String model을 의미함
      }
   }
```

# **정적 멤버와 static**
1. static 언제 사용
   - 정적멤버는 클래스에 고정된 멤버로서 ⇨ **객체를 생성하지 않고** 사용할 수 있는 필드와 메소드를 말함
   - 정적필드와 정적메소드를 선언하는 방법은 static을 붙여주면 됨
   - 정적필드(static) vs 인스턴스 필드
      > 객체마다 가지고있어야할 데이터라면 인스턴스 필드로 선언      
        ex)객체별로 색깔이 다르다면 색깔은 인스턴스 필드로 선언             
      > 객체마다 가지고 있을 필요성이 없는 `공용적인 데이터`라면 `정적필드`로 선언       
        ex) 계산기에서 사용하는 파이(3.14)는 객체마다 갖고 있을 필요가 없는 공용적 데이터므로 정적필드로  선언
   - 정적메소드(static) vs 인스턴스 메소드
      > 인스턴스 필드를 이용해서 실행해야 한다면 인스턴스 메소드로 선언        
        ex) 인스턴스 필드인 색깔을 변경하는 메소드는 인스턴스 메소드로 선언                
      > `인스턴스 필드를 이용하지 않는다면` `정적메소드`로 선언               
        ex) 계산기의 덧셈, 뺄셈 기능은 인스턴스 필드를 이용하기보다는 외부에서 주어진 매개값들을 가지고 계산을 수행하므로 정적메소드로 선언
2. 정적 초기화 불록
   - `static { ... }`
   - 정적필드는 필드 선언과 동시에 초기값을 주는 것이 보통 ex) `static double pi = 3.14;`
   - 인스턴스 필드는 생성자에서 초기화 하지만, 정적필드는 객체 생성없이도 사용해야 하므로 생성자에서 초기화 작업 불가
   - 정적필드의 `복잡한 초기화 작업`을 위해서 정적블록(static block)을 제공
   - 정적블록은 클래스가 메모리로 로딩될 때 자동적으로 실행됨

```java
public class Television {
   static String company = "삼성"; // company와 modeld은 선언시 초기값을 지정
   static String model = "LCD";
   static String info; // info필드는 정적블록에서 초기값 설정

   static {
      info = company + "-" + model;
   }
}
```
```java
public class TelevisionExample{
   public static void main(String[] args){
      System.out.println(Television.info); // 삼성-LCD 출력됨
   }
}
```
3. 정적 메소드와 블록 선언시 주의점
   - 객체가 없어도 실행된다는 특징 때문에, 객체 자신의 참조인 **this키워드 사용불가**
   - 내부에 **인스턴스 필드나 인스턴스 메소드를 사용할 수 없음**.
   - 인스턴스 멤버를 사용하고 싶다면ㅁ, 객체를 먼저 생성하고, 참조변수로 접근해야 함


# **final 필드와 상수**
   - final은 값을 수정할 수 없다는 의미
### 1. final 필드
   - `final 타입 필드 [ = 초기값];`
   - final 필드의 초기값을 줄 수 있는 방법 2가지
      > 1) 필드 선언시에 주는 방법         
      > 2) 생성자에서 주는 방법 : 복잡한 초기화 코드가 필요하거나 객체 생성시에 외부 데이터로 초기화해야 할 경우 사용         

```java
public class Persion {
   final String nation = "Korea"; // 필드 선언시에 초기값 설정 방법
   final String ssn; // 생성자를 통해 초기값 설정 방법
   String name;
   
   public Person(String ssn, String name){
      this. ssn = ssn; // 주민등록번호는 Person 객체가 생성될때 부여되므로 필드 선언시 초기값으로 설정불가
      this. name = name;
   }

}
```

### 2. 상수   
   - `static final 타입 상수 [=초기값];`
      > 초기값이 단순 값이라면 선언시 지정          
      > 복잡한 초기화일 경우 정적 블록에서 지정가능             
   - 상수이름은 모두 대문자로 작성
   - 상수는 불변의 값을 의미함 
   - final 필드와 차이점      
      ⇨ `final 필드`는 객체마다 저장되지만 `상수`는 객체마다 저장할 필요가 없는 공용성을 띠고 있음                
      ⇨ `final 필드`는 생성자의 매개값을 통해 여러가지 값을 가질 수 있지만 `상수`는 여러가지 값으로 초기화 불가                    
```java
public class Earth {
   static final double EARTH_RADIUS = 6400; // 지구의 반지름은 선언시 초기화함
   static final double EARTH_SURFACE_AREA; // 지구의 표면적은 static{} 정적블록을 통해 초기화

   static {
      EARTH_SURFACE_AREA = 4 * Math.PI * EARTH_RADIUS * EARTH_RADIUS; //MATH.PI는 자바에서 제공하는 상수에 해당
   }
}
```
 
# **접근 제한자**
### 접근 제한자 종류
   - public : `접근제한 없음` ⇨ 외부클래스도 자유롭게 사용할 수 있는 공개 멤버를 생성
   - protected : `같은 패키지` 또는 `자식 클래스`에서 사용할 수 있는 멤버를 생성
   - default : `같은 패키지`에 소속된 클래스에서만 사용할 수 있는 멤버를 생성
   - private : 하나의 `class 내부`에서만 접근 가능 ⇨ 모든 외부 클래스는 접근 불가능

### 클래스의 접근제한
   - public 과 default만 사용 가능
   - default 접근제한
      > 같은 패키지에서는 아무 제한없이 사용 가능
      > 다른 패키지에서는 사용불가
   - public 접근제한
      > 같은 패키지 뿐만 아니라 다른 패키지에서도 아무런 제한 없이 사용 가능

# **Getter와 Setter**
   - 데이터는 외부에서 접근할 수 없도록 막고, 메소드는 공개해서 외부에서 메소드를 통해 데이터에 접근하도록 유도함
   - Setter 메소드 : 메소드를 통해 데이터 변경시 사용, 매개값을 검증해서 유효한 값만 데이터로 저장 할 수 있음
   - Getter 메소드 : 외부에서 객체의 데이터 읽을때 사용, 메소드로 필드값을 가공 후 외부로 전달할 수 있음
```java
private 타입 fieldName;
   //Getter
   public 리턴타입 getFieldName(){
      return fieldName; 
   }

   //Setter
   public void setFieldName(타입 fieldName){
      this.fieldName = fieldName;
   }
```

```java
private boolean stop;
   //필드타입이 boolean일 경우, Getter는 get으로 시작하지 않고, is로 시작하는 것이 관례
   public boolean isStop(){
      return stop;
   }

   //Setter
   public void setStop(boolean stop){
      this.stop = stop;
   }
```
