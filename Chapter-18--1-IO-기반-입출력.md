# IO 패키지
- 프로그램에서는 데이터를 외부에서 읽고, 다시 외부로 출력하는 작업이 많음
- 자바에서 데이터는 `스트림(Stream)`을 통해 입출력 됨
   - 스트림(Stream)
      >`단일방향`으로 연속적으로 흘러가는 것                
      >데이터는 출발지에서 나와 도착지로 들어간다는 개념

### 입력스트림과 출력스트림
- 프로그램이 출발지인지 도착지인지에 따라 스트림 종류가 결정됨
- 항상 프로그램을 기준으로 데이터가 들어오면 입력스트림, 데이터가 나가면 출력스트림
  - 데이터를 입력 받을때 ⇨ `입력스트림` (InputStream)
  - 데이터를 보낼때 ⇨  `출력스트림` (OutputStream)
      - 입력스트림의 출발지는 키보드, 파일, 네트워크상의 프로그램이 될 수 있음
      - 출력스트림의 도착지는 모니터, 파일, 네트워크상의 프로그램
- 스트림의 특성이 단방향이기 때문에 하나의 스트림으로 입력과 출력 모두 할 수 없음
  - 프로그램이 네트워크상의 다른 프로그램과 데이터 교환을 하기 위해서는 **양쪽모두 입력스트림, 출력스트림이 따로 필요함**

<img src="https://user-images.githubusercontent.com/67494127/154787884-8866dd50-9e62-4d44-b88a-9494d745faf2.png" width="40%" height="80%">
<img src="https://user-images.githubusercontent.com/67494127/154787978-a0260cf7-0fba-4883-b2b5-7a9395c4717a.png" width="40%" height="80%">

# java.io 패키지
- 자바의 데이터 입출력 (IO : Input/Output) API는 java.io 패키지에서 제공하고 있음
- java.io패키지 구성        
   ① 파일시스템의 정보를 얻기 위한 `File클래스`와               
   ② 데이터를 입출력하기 위한 다양한 `입출력 스트림 클래스`를 제공함

- 스트림클래스 종류                
   - ① `바이트(byte) 기반스트림` : 그림, 멀티미디어, 문자 등 모든종류의 데이터를 받고 보낼 수 있음                  
      - `InputStream` : byte기반 `입력`스트림의 최상위 클래스     
      - `OutputStream` : byte기반 `출력`스트림의 최상위 클래스        
   - ② `문자(character) 기반스트림` : 오로지 문자만 받고 보낼 수 있도록 특화              
      - `Reader`: 문자기반 `입력`스트림의 최상위 클래스          
      - `Writer`: 문자기반 `출력`스트림의 최상위 클래스       

### InputStream
- 바이트기반 입력스트림의 최상위 클래스로 `추상클래스(abstract)`임
- 모든 바이트 기반 입력 스트림은 Inputstream 클래스를 상속받아 만들어짐
   - FileinputStream
   - BufferedInputStream
   - DatainputStream

- `read()메소드`    
   - 리턴타입 int 
   - 입력스트림으로부터 1바이트를 읽고, 4바이트 int타입으로 리턴
   - 리턴된 4바이트 중 끝의 1바이트에만 데이터가 들어가있음
   - 더이상 입력스트림으로부터 바이트를 읽을 수 없다면 read()메소드는 -1을 리턴

```java
InputStream is = new FileinputStream("C:/test.jpg");
int readByte;
while((readByte=is.read())!= -1) { ... }
```    
- `close() 메소드`
   - 리턴타입 void
   - InputStream을 더이상 사용하지 않을 경우, close()메소드를 호출
   - InputStream에서 사용했던 시스템 자원을 풀어줌    
               
- `read(byte[]b) 메소드`              
   - 리턴타입 int
   - 입력스트림으로부터 읽은 바이트들을 매개값으로 주어진 바이트 배열 b에 저장하고, 실제로 읽은 바이트 수를 리턴함
                   
```java
InputStream is = new FileInutStream("C:\test.txt");
int readByteNo;
byte[] readBytes = new byte[3];

while((readByteNo = is.read()) != -1){
    System.out.println("읽은 바이트 수 : " + readByteNo);
    String str = new String(b);
    System.out.println("읽은 문자열 : " + str);
}
```
<img src="https://user-images.githubusercontent.com/67494127/154789166-c3768eb7-4e51-4109-a40c-d7d683ad90cb.png" width="60%" height="90%">

> 한글의 각 글자는 기본 Charset인 UTF-8 기준으로 3바이트로 처리                          
> test.txt 파일이 "ABC한글"의 경우 ⇨ "ABC"와 "한", "글"로 알맞게 끊겨서 처리가 됨                    
> test.txt 파일이 "ABCDE한글"의 경우 ⇨ 2번째 루프에서 "DE"에다가 1바이트가 더 들어가 버리기 때문에 한글이 제대로 출력되지 못하고 깨짐                      


- `read(byte[]b, int off, int len)메소드` 
   - 리턴타입 int
   - 입력스트림으로부터 len개의 바이트만큼 읽고, 매개값으로 주어진 바이트 배열 b[off]부터 len개 까지 저장. 실제로 읽은 바이트수를 리턴함. 
   - read(byte[]b, 2, 3) : b[2]부터 3캐만 읽음 (b[2],b[3],b[4]

<img src="https://user-images.githubusercontent.com/67494127/154789523-c2f7024e-0097-4bad-84d2-e8737c8649d2.png" width="40%" height="40%">


### OutputStream
- 바이트기반 출력스트림의 최상위 클래스로 `추상클래스(abstract)`임
- 모든 바이트 기반 출력스트림은 Outputstream 클래스를 상속받아 만들어짐
   - FileOutputStream
   - BufferedOutputStream
   - DataOutputStream
   - PrintStream

- `write(int b)메소드`    
   - 리턴타입 void 
   - 매개변수로 주어진 int 값에서 끝에있는 1바이트만 출력 스트림으로 보냄
   - 매개변수는 int타입이므로 4바이트이지만 실제 보내는것은 끝에 있는 1바이트만 보냄

```java
OutputStream os = new OutputStream("C:\test.txt");
byte[] data = "ABC".getBytes(); // 길이가 3

for(int i = 0 ; i < data.length ; i++){
    os.write(data[i]); // "A", "B", "C"를 하나씩 출력
}
```

- `write(byte[] b)메소드` : 매개값으로 주어진 바이트 배열의 모든 바이트를 출력스트림으로 보냄
- `write(byte[] b, int off, int len) 메소드` : b[off]로부터 len개의 바이트를 출력스트림으로 보냄

```java
OutputStream os = new OutputStream("C:\test.txt");

byte[] data = "ABC".getBytes(); 
os.write(data); // "ABC"가 적히게 됨

byte[] data = "ABC".getBytes();
os.write(data, 1, 2); // "BC"가 적히게 됨   
```

- `flush()메소드` 와 `close()메소드`
   - 출력스트림은 내부에 작은 버퍼(buffer)가 있어서 데이터가 출력되기 전에 **버퍼에 쌓여있다가 순서대로 출력됨**
   - flush()메소드 : 버퍼에 잔류하고 있는 데이터를 모두 출력시키고 버퍼를 비우는 역할
   - close()메소드 : OutputStream을 더이상 사용하지 않을 경우, close()메소드를 호출하여 OutputStream에서 사용했던 시스템 자원을 풀어줌

### Reader
- 문자기반 입력스트림의 최상위 클래스로 `추상클래스(abstract)`임
- 모든 문자기반 입력스트림은 Reader 클래스를 상속받아 만들어짐
   - FileReader
   - BufferedReader
   - InputStreamReader

- `read()메소드`    
   - 리턴타입 int
   - 입력스트림으로부터 1개의 문자(2byte)를 읽고, 4바이트 int타입으로 리턴함
   - 리턴된 4바이트 중 끝에있는 2바이트에 문자 데이터가 들어있음
   - read()메소드가 리턴한 int값을 char 타입으로 변환하면 읽은 문자를 얻을 수 있음
   - 더이상 입력스트림으로부터 문자를 읽을 수 없다면 read()메소드는 -1을 리턴함

```java
Reader reader = new FileReader("C/:test.txt");
int readData;
while((readData = reader.read()) != -1){
    char charData = (car)readData;
    System.out.println("읽은 문자 : " + charData);
    System.out.println("유니코드 값 : " + readData);
}
```
- `cloase()메소드` : 시스템 자원을 반납하고 입력 스트림을 닫는다.
- `read(char[] cbuf)메소드`
   - 입력 스트림으로부터 읽은 문자열을 cbuf에 저장하고, 실제로 읽은 문자수를 반환 
   - 예를 들어 길이가 2인 배열로 3문자로 된 파일을 읽으면 처음에는 2, 다음에는 1이 반환되는 것이다.

<img src="https://user-images.githubusercontent.com/67494127/154790593-36d60a57-6020-43e3-9d51-9ea543754494.png" width="60%" height="90%">

- `read(char[] cbuf, int off, int len)메소드`
   - 입력 스트림으로부터 len개의 문자를 읽고, 배열 cbuf에 cbuf[off]부터 len개까지 저장
   - 실제로 읽은 문자 수를 반환한다.    

<img src="https://user-images.githubusercontent.com/67494127/154790624-37fb05f4-be89-4f5d-afe8-a29ff0b42cd5.png" width="40%" height="40%">


### Writer
- 문자기반 출력스트림의 최상위 클래스로 `추상클래스(abstract)`임
- 모든 문자기반 출력스트림은 Writer 클래스를 상속받아 만들어짐
   - FileWriter
   - BufferedWriter
   - InputStreamWriter
   - PrintWriter

- `write(int c)메소드`    
   - 리턴타입 void
   - int 타입 끝의 2바이트(한개의 문자)만 출력 스트림으로 보냄
- `write(char[] cbuf)메소드` `write(String str)메소드` :char배열 또는 str의 모든 문자를 출력스트림으로 보냄        
- `write(char[] c, int off, int len)메소드` `write(String str, int off, int len)메소드` : cbuf나 str의 off번째부터 len개까지의 문자를 보냄


# 콘솔 입출력
- 콘솔(Console) : 시스템을 사용하기 위해 키보드로 입력받고, 화면으로 출력하는 소프트웨어를 말함
   - 유닉스나 리눅스 운영체제는 `터미널(terminal)`, Windosws 운영체제는 `명령프롬프트`에 해당함
   - 자바는 콘솔로부터 데이터를 입력받을때 `System.in`사용, 콘솔에 데이터 출력할때는 `System.out`사용, 에러 출력시 `System.err`를 사용

### System.in 필드
- `System 클래스`의 InputStream 타입의 `정적필드 in`
   - `InputStream is = System.in`
   - 자바에서 프로그램이 콘솔로부터 데이터를 입력받을 수 있도록 함
- `int asciiCode = is.read();`
   - 키보드로부터 어떤 키가 입력되었는지 확인
   - InputStream의 read()메소드로 한 바이트를 읽을 수 있음
   - 리턴된 int 값에는 십진수 아스키코드(Ascii Code)가 들어있음
      > 아스키코드란?
      > 1byte로 표현되는 256가지 숫자에 영어알파벳, 아라비아숫자, 특수기호를 매칭함
      > ex) a입력하고 Enter키를 누르면, a키의 97번과 Enter키의 13,10번이 차례로 읽혀짐
- `char inputChar = (char)is.read();`
   - 키보드에서 입력한 문자를 직접 얻고싶다면 read()메소드로 읽은 아스키코드를 char타입으로 변환하면 됨

```java
// 키보드에서 "Java"라고 입력하고 Enter키를 누르면 바이트배열에 저장된는 값과 리턴값
byte[] byteData = new byte[15]; // byteData는 바이트 배열
int readByteNo = System.int.read(byteData); // readByteNo는 실제로 읽은 바이트개수

//바이트 배열에 저장된 아스키코드를 사용하기위해 문자열로 변환
String strData = new String (byteData, 0 , readByteNo-2); // Enter키에 해당하는 마지막 2바이트 제외하고 JAVA만 출력
System.out.println("입력된 문자 : " + strData);
```
[ 키보드에서 "Java"라고 입력하고 Enter키를 눌렀을때 ]

<img src="https://user-images.githubusercontent.com/67494127/154792438-fb38ae8c-0dbf-4d13-b590-c97094614c1a.png" width="40%" height="80%">



### System.out


