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
   - FileInputStream
   - BufferedInputStream
   - DataInputStream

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
- `System 클래스`의 PrintStream 타입의 `정적필드 out`
   - PrintStream이 OutputStream의 하위클래스이므로 out필드를 OutputStream타입으로 변환해서 사용할 수 있음
   - `OutputStream os = System.out`
   - 콘솔로 데이터를 출력함

- OutputStream의 `write(intb)메소드` 또는 `write(byte[]b)메소드`를 이용하여 콘솔로 출력

```java
OutputStream os = System.out;
for(byte b=48; b <58; b++){ 
   os.write(b); // 0123456789 출력
}
os.write(10); // 라인피드(10)을 출력하면 다음행으로 넘어감

for(byte b=97; b <123; b++){ 
   os.write(b); // abcdefghijklmnopqrstuvwxyz 출력
}
os.write(10);

String str = "가나다라마바사"; // 2byte로 표현되는 한글은 write(int b)메소드로 출력불가
byte[] b = str.getBytes(); // 한글을 바이트배열로 얻은다음 wirte(byte[] b)메소드로 콘솔에 출력
os.write(b); // 가나다라마바사 출력

os.flush(); 
```

- `System.out.println()`
   - OutputStream 타입으로 변환해서 콘솔에 출력하는 작업 번거로움
   - out은 원래 PrintStream 타입의 필드이므로 PrintStream의 print() 또는 println()메소드를 사용시 편리해짐
```java
PrintStream ps = System.out;
ps.println(...);
// 위 방법이 번거로우므로 아래방법 사용
System.out.println(...);
```

### Console 클래스
- 콘솔에서 입력받은 문자열을 쉽게 읽을 수 있도록 java.io.Console클래스 제공
- `Console console = System.console();`
- Console 클래스에서 읽기메소드 종류
   - `readLine()메소드` : 리턴타입 String, Enter키를 입력하기전의 모든 문자열을 읽음
   - `readPassword()메소드` : 리턴타입 char[], 키보드 입력문자를 콘솔에 보여주지않고 문자열로 읽음


- 주의) 이클립스에서 실행시 System.console()메소드는 null을 리턴하므로 명령프롬프트에서 실행
[ 아이디와 패스워드를 콘솔로부터 읽기 ]
```java
public class ConsoleExample {
   public static void main(String[]args){
      Console console = System.console(); // console객체를 얻기위해 System의 정적메소드인 console()을 호출

      System.out.print("아이디: ");
      String id = console.readLine(); // Enter키를 입력하기전의 모든 문자열을 읽음

      System.out.print("비밀번호: ");
      char[] charPass = console.readPassword(); // 키보드 입력문자를 콘솔에 보여주지 않고 문자열을 읽음
      String strPassword = new String(charPass); // char[]배열을 문자열로 생성
   }
}
```
### Scanner 클래스
- Console 클래스는 콘솔로부터 문자열을 읽을 수 있지만 기본타입(정수,실수)값을 바로 읽을 수 없음
- java.utill패키지의 Scanner클래스를 이용하면 콘솔로부터 기본타입의 값을 바로 읽을 수 있음 (❗java.io 패키지의 클래스 아님❗)
```java
public class ScannerExample {
   public static void main(String[] args) {
      Scanner scanner = new Scanner(System.in);
      System.out.print("문자열 입력 > ");
      String inputString = scanner.nextLine();

      System.out.print("정수 입력 > ");
      int inputInt = scanner.nextInt();

      System.out.print("실수 입력 > ");
      Double inputDouble = scanner.nextDouble();
   }
}
```
 
# 파일 입출력
### File 클래스
- File클래스는 IO 패키지(java.io)에서 제공
- File 클래스 기능 
   - ① 파일 정보를 얻는 기능 : 파일크기, 파일속성, 파일이름 등
   - ② 파일 생성 및 삭제 기능
   - ③ 디렉토리를 생성
   - ④ 디렉토리에 존재하는 파일 리스트를 얻어내는 기능
   - ⭐️ 파일의 데이터를 읽고 쓰는 기능은 없음 ⇨ 파일의 입출력은 스트림을 사용❗

- File 객체생성
   - 디렉토리 구분자
     > File.separator 상수를 출력해보면 해당 운영체제에서 사용하는 디렉토리 구분자 확인 가능             
     > 윈도우에서는 \ 와 / 둘다 사용 ⇨ \를 디렉토리 구분자로 사용시 이스케이프문자(\\)로 기술해야 함                  
     > 리눅스 or 유닉스는 / 만 사용            
   - File객체를 생성했다고해서 파일 or 디렉토리가 생성되는 것이 아님❗❗            
   - File객체를 통해 해당경로에 실제 파일이나 디렉토리가 있는지 확인하려면 `exists()메소드` 호출          
      - 생성자 매개값으로 주어진 경로가 유효하지 않더라도 컴파일에러나 예외가 발생하지 않음              
      - boolean isExist = file.exists(); 통해 경로가 있는지 확인             
   - exist()메소드의 리턴값이 false라면 ⇨ createNewFile(), mkdir(), mkdirs()메소드로 파일 or 디렉토리를 생성할 수 있음   
```java
// C:\Temp 디렉토리의 file.txt 파일을 File 객체로 생성
File file = new File("C:\\Temp\\file.txt"); 
File file = new File("C:/Temp/file.txt"); 
```
```java
public class FileExample {
   public static void main(String[] args) throws Exception {
      File dir = new File("C:/Temp/Dir");
      if(dir.exists() == false) { dir.mkdirs();} // 새로운 디렉토리 생성

      File file1 = new File("C:/Temp/file.txt")
      if(file1.exists() == false) { file1.createNewFile();} // 새로운 파일 생성

      File temp = new File("C:/Temp");
      File[] contents = temp.listFiles(); // 디렉토리에 포함된 파일 및 서브데릭토리 목록 전부를 String배열로 리턴
      SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd. a. HH:mm"); // ex) 2022-02-19 오전 09:30 
      for( File file : contents) {
         System.out.print( sdf.format( new Date(file.lastModified()))); // lastModifed() - 마지막 수정날자 및 시간 리턴
         if(file.isDirectory()){ // 디렉토리인지 여부
            System.out.print("<DIR> : "+ file.getName());
         }else{
            System.out.print(file.length() + file.getName()); // 디렉토리가 아니면 파일크기 와 파일이름 리턴
         }
         System.out.println();
      }
   }
}
```

### FileInputStream 클래스
- InputStream의 하위 클래스
- 파일로부터 바이트단위로 읽어들일때 사용하는 바이트기반 입력스트림
- 바이트단위로 읽기 때문에 그림, 오디오, 비디오, 텍스트 파일등 모든 종류의 파일을 읽을 수 있음
- FileInputStream 객체가 생성될때 파일이 존재하지 않으면 ⇨ FileNotFoundException을 발생시키므로 `try-catch문으로 예외처리`해야 함
```java
// FileInputStream 생성
File file = new File("C:/temp/image.gif")
FileInputStream fis = new FileInputStream(file);
```

```java
// 전체 파일 읽기
public class FileInputStreamExample {
   public static void main(String[] args){
      try {
         FileInputStream fis = new FileInputStream("C:/temp/image.gif");
         int readByteNo;
         byte[] readBytes = new byte[100];
         while(( readByteNo = fis.read(readBytes) ) != -1){
              //읽은 바이트 배열(readBytes)을 처리
         }
         fis.close();
      } catch(Exception e){
         e.printStackTrace();
      }
   }
}
```
### FileOutputStream 클래스
- OutputStream의 하위 클래스
- 바이트단위로 데이터를 파일에저장할때 사용하는 바이트기반 출력스트림
- 바이트단위로 읽기 때문에 그림, 오디오, 비디오, 텍스트 파일등 모든 종류의 데이터를 파일로 저장할 수 있음
- 파일이 이미 존재할 경우 ⇨ 데이터를 출력하면 파일을 덮어쓰며, 기존 파일내용이 사라짐
- `기존 파일내용 끝에 데이터를 추가`할 경우 ⇨ FileOutputStream 생성자의 2번째 매개값을 `true`로 주면 됨

```java
// FileOutputStream 생성
File file = new File("C:/Temp/image.gif");
FileOutputStream fos = new FileOutputStream(file);

FileOutputStream fos = new FileOutputStream("C:/Temp/image.gif", true); 
// 파일이 이미 존재한다면, 데이터 출력시 기존파일 내용 끝에 데이터 추가함
```
```java
//파일 복사
public class FileOutputStreamExample {
   public static void main(String[] args) throws Exception{
      String originalFileName = "C:/Java/source/image.gif"
      String targetFilename = "C:/Temp/image.gif"

      FileInputStream fis = new FileInputStream(originalFileName);
      FileOutputStream fos = new FileOutputStream(targetFileName);
       
      int readByteNo;
      byte[] readBytes = new byte[100];
      while( (readByteNo = fis.read(readBytes)) != -1) {
         fos.write(readBytes, 0, readByteNo);
      }

      fos.flush();
      fos.close();
      fis.close();
   }
}
```

### FileReader 클래스
- Reader의 하위클래스
- 텍스트파일을 프로그램으로 읽어들일 때 사용하는 문자기반 스트림
- FileReader 객체가 생성될때 파일이 존재하지 않으면 ⇨ FileNotFoundException을 발생시키므로 `try-catch문으로 예외처리`해야 함
```java
//텍스트 파일 읽기
public class FileReaderExample{
   public static void main(String[] args){
      FileReader fr = new FileReader("C:/Java/source/FileReaderExample.java");
      int readCharNo;
      char[] cbuf = new char[100];
      while( (readCharNo = fr.read(cbuf)) != -1) {
         String data = new String(cbuf, 0, readCharNo);
         System.out.print(data);
      }
      fr.close();
   }
}
```

### FileWriter 클래스
- Writer의 하위클래스
- 텍스트 데이터를 파일에 저장할 때 사용하는 문자 기반 스트림
- FileWriter를 생성시 지정된 파일이 이미 존재할 경우 ⇨ 그 파일을 덮어쓰며, 기본 파일 내용이 사라짐
- 기존 파일 내용 끝에 데이터를 추가할 경우 ⇨ FileWriter 생성자에 두번째 매개값으로 true를 주면 됨
   - `FileWriter fw = new FileWriter( "C:/Temp/file.txt" , true);`
 
```java
// 문자열을 파일에 저장
public class FileWriterExample {
   public static void main(String[] args){   
      File file = new File("C:/Temp/file.txt");
      FileWriter fw = new FileWriter(file, true);
      fw.write("FileWriter은 한글로된" + "\r\n");  
      // 캐리지리턴(\r), 라인피드(\n)로 Enter와 동일한 역할 - 행을 바꾸는 역할
      fw.write("문자열을 바로 출력할 수 있다." + "\r\n"); 
      fs.flush();
      fs.close();
}
```

# 보조 스트림
- 다른 스트림과 연결되어 여러 편리한 기능을 제공해주는 스트림
- 보조스트림 일부가 FilterInputStream, FilterOutputStream의 하위 클래스이기 때문에 `필터(filter)스트림`이라고도 함
- 보조스트림 기능
   - 문자 변환
   - 입출력 성능향상
   - 기본데이터타입 입출력
   - 객체 입출력
- 보조스트림은 자체적으로 입출력 할 수 없기 때문에 입력소스와 바로연결되는 `입출력스트림에 연결`해서 사용
- 보조스트림을 생성할때는 자신이 연결될 스트림을 생성자의 매개값으로 받음
   - `보조스트림 변수명 = new 보조스트림(연결스트림);`
   - 보조스트림은 또 다른 보조스트림에도 연결되어 스트림 체인을 구성할 수 있음

```java
// 보조스트림을 입력스트림에 연결
InputStream is = System.in; // 콘솔입력스트림
InputStreamReader reader = new InputStreamReader(is); // 문자변환보조스트림 InputStreamReader 

// 보조스트림 여러개 연결
InputStream is = System.in; // 입력스트림
InputStreamReader reader = new InputStreamReader(is); // 보조스트림
BufferedReader br = new BufferedReader(reader); // 성능향상 보조스트림 BufferedReader
```

### 문자변환 보조스트림 (InputStreamReader, OutputStreamWriter)
- 소스스트림이 바이트 기반이지만 데이터가 문자일 때 사용

<img src="https://user-images.githubusercontent.com/67494127/154801252-93904029-1ed6-4778-b660-8b3ff193dfa6.png" width="50%" height="80%">


- InputStreamReader
   - 바이트입력스트림에 연결되어 문자입력스트림인 Reader로 변환시키는 보조스트림
   - `Reader reader = new InputStreamReader(바이트입력스트림);`

```java
InputStream is = System.in; // 콘솔로부터 얻는 InputStream이기 때문에 문자만 입력받음
Reader reader = new InputStreamReader(is); 
// Reader로 변환하면 강제캐스팅이나 문자배열로 바꾸는 작업이 생략됨

FileInputStream fis = new FileInputStream("C:/file.txt");
Reader reader = new InputStreamReader(fis);
```

- OutputStreamReader
   - 바이트 출력스트림에 연결되어 문자출력 스트림인 Writer로 변환시키는 보조스트림
   - `Writer writer = new OutputStreamWriter(바이트출력스트림);`

```java
FileOutputStream fos = new FileOutputStream("C:/file.txt"):
Writer writer = new OutputStreamWriter(fos);
```

### 성능향상 보조스트림 (Buffered)
- 버퍼(Buffer)사용시 장점
   > 프로그램의 실행 성능은 입출력이 가장 늦은 장치를 따라감            
   > 입출력 소스와 직접 작업하지 않고, 중간에 버퍼와 작업하게 되면      
   > 프로그램은 성능이 좋은 버퍼와 작업하기 때문에 데이터를 빠르게 전송가능                 
   > 저장장치의 경우 버퍼로부터 데이터를 한꺼번에 주고받기 때문에 입출력 횟수가 줄어들게 됨          
- 메모리 버퍼 제공하여 프로그램 실행 성능 향상시키는 보조스트림
   - 바이트 기반 스트림 : BufferedInputStream, BufferedOutputStream
   - 문자 기반 스트림 : BufferedReader, BufferedWriter

- BufferedInputStream, BufferedReader
   - 입력소스로부터 자신의 내부버퍼크기만큼 데이터를 미리 읽고 버퍼에 저장해둠
   - 프로그램은 외부의 입력소스로부터 직접 읽는 대신 버퍼로부터 읽음으로써 읽기 성능이 향상됨
   - BufferedReader는 `readLine()메소드`를 갖고 있음
      - 캐리지리턴(\r)과 라인피드(\n)로 구분된 행단위의 문자열을 한꺼번에 읽을 수 있음
<img src="https://user-images.githubusercontent.com/67494127/154802422-de0106ca-b4fb-49ab-b35e-9d317c0d8106.png" width="40%" height="80%">


```java
BufferedInputStream bis = new BufferedInputStream(바이트입력스트림); //최대 8192 바이트 저장가능
BufferedReader br = new BufferedReader(문자입력스트림); //최대 8192 문자 저장가능
```

```java
InputStream is = system.in;
Reader reader = new InputStreamReader(is);
BufferedReader br = new BufferedReader(reader); // 버퍼스트림 생성

System.out.print("입력 : "); 
String lineString = br.readLine(); // Enter키를 입력하기전까지 콘솔에 입력한 모든 문자열을 한꺼번에 읽음
System.out.println("입력된 값 출력 :" + lineString);
```

- BufferedOutputStream, BufferedWriter
   - 프로그램에서 전송한 데이터를 내부버퍼에 쌓아두었다가 버퍼가 꽉차면, 버퍼의 모든 데이터를 한꺼번에 보냄
   - 프로그램은 직접 데이터를 보내는 것이 아닌, 메모리버퍼로 데이터를 고속전송하기 때문에 실행 성능이 향상되는 효과를 얻음
   - 주의❗ `버퍼가 가득찼을때만 출력`하기 때문에 마지막 자투리 데이터부분이 목적지로 가지 못하고 버퍼에 남을 수 있음
      - 마지막 출력작업 마친 후, `flush()메소드를 호출`하여 버퍼에 잔류하고 있는 데이터를 모두 보내야 함

<img src="https://user-images.githubusercontent.com/67494127/154802445-abc6df0d-0037-4909-b4c6-10b78bd6d152.png" width="40%" height="80%">

```java
BufferedOutputStream bos = new BufferedOutputStream(바이트출력스트림); //최대 8192 바이트 저장
BufferedReader br = new BufferedReader(문자입력스트림); //최대 8192 문자 저장가능
```
### 기본타입 입출력 보조스트림(DataInputStream, DataOuputStream)
- 바이트스트림은 바이트단위로 입출력하기 때문에 자바의 기본데이터타입인 boolean, char, short, int, long, float, double단위로 입출력 불가
- `DataInputStream` 과 `DataOutputStream` 보조스트림을 연결하면 기본데이터 타입으로 입출력 가능
- 주의❗ 데이터타입의 크기가 모두 다르므로 DataOutputStream으로 출력한 데이터를 다시 DataInputStream으로 읽어올때는 `출력한 순서와 동일한 순서로 읽어야함`
```java
FileOutputStream fos = new FileOutputStream("C:/Temp/primitive.dat");
DataOutputStream dos = new DataOutputStream(fos);

dos.writeUTF("토끼");
dos.writeDouble(60.7);
dos.writeInt(1);

dos.flush();
dos.close();
fos.close();

FileInputStream fis = new FileInputStream("C:/Temp/primitive.dat");
DataInputStream dis = new DataInputStream(fis);

for(int i=0; i<2; i++){
   String name = dis.readUTF();
   double score = dis.readDouble();
   int order = dis.readInt();
   System.out.println(name +","+ score +","+ order);
}
dis.close();
fis.close();
```

### 프린터 보조스트림 (PrintStream, PrintWriter)
- PrintStream은 바이트출력스트림과 연결, PrintWriter는 문자출력스트림과 연결됨
- print(), println(), printf() 메소드를 갖고있는 보조스트림
- System.out이 `PrintStream 타입`이므로 print()와 println()메소드 사용 가능

- printf() 메소드
   - 형식화된 문자열(format String)을 출력
   - 아규먼트인덱스(argument_index$)
      > 아라비아 숫자와 $문자로 구성, 적용할 매개값의 순번을 나타냄         
      > 1$는 첫번째 매개값, 2$는 두번째 매개값                     
      > Ex)`System.out.printf(“%2$d년 %3$d월 %1$d일”,1, 1919, 3);`               
      > [ 결과 ] 1919년 3월 1일 출력               
   - flags : 빈공간 채우는 방법
      > 생략되면 왼쪽이 공백      
      > - 는 오른쪽이 공백     
      > 0은 왼쪽이 0으로 채워짐
   - 자리수 표현 : 전체자리수.소수자릿수
   - 변환문자 : 정수(d), 실수(f), 문자열(s)
```java
// %d 정수출력
System.out.printf("상품가격:%d원\n", 123); //상품가격:123원 (정수)
System.out.printf("상품가격:%6d원\n", 123); //상품가격:___123원 (6자리정수,왼쪽빈자리공백)
System.out.printf("상품가격:%-6d원\n", 123); //상품가격:123___원 (6자리정수,오른쪽빈자리공백)
System.out.printf("상품가격:%06d원\n", 123); //상품가격:000123원 (6자리정수, 왼쪽빈자리 0채움)
```
```java
// %f 실수출력
System.out.printf("반지름 %d인 원넓이:%10.2f\n", 10, Math.PI.10*10); // 반지름 10인 원넓이:____314.16
// %10.2f는 소수점이상 7자리, 소수점이하2자리, 왼쪽빈자리 공백
// %-10.2f는 소수점이상 7자리, 소수점이하2자리, 오른쪽빈자리 공백 :314.16____
// %010.2f는 소수점이상 7자리, 소수점이하2자리, 왼쪽빈자리 0채움 : 0000314.16
```
```java
//%s 문자열 출력
System.out.printf("%-6s | %6s\n", "고양이", "토끼") // 고양이___|____토끼
// %-6s - 6자리문자열, 오른쪽빈자리 공백
// %6s - 6자리문자열, 왼쪽빈자리 공백
```
```java
Date now = new Date();
System.out.printf("오늘 %tY년 %tm월 %td일\n", now, now, now)//오늘 2020년 02월 20일
System.out.printf("오늘 %1$tY년 %1$tm월 %1$d일\n", now)//오늘 2020년 02월 20일
System.out.printf("현재 %1$tH시 %1$tM분 %1$S초\n", now)//현재 09시 31분 05초

// %tF (%tY-%tm-%td) - 2020-02-20 출
// %tY(4자리 년도)
// %ty(2자리 년도) , %tm(2자리 월) , %td(2자리 일)
// %tI(시 0~12)
// %tH(2자리 시 0~23) , %tM(2자리 분) , %tS (2자리 초)
```

### 객체 입출력 보조스트림(객체직렬화,역직렬화)

- 객체는 문자가 아니기때문에 바이트기반스트림으로 출력해야 함       
- `객체 직렬화(serialization)`
   - 메모리에 생성된 객체를 파일 or 네트워크로 출력(=저장)할 수 있음
   - 객체를 출력하기 위해 객체의 데이터(필드값)를 일렬로 늘어선 연속적인 바이트로 변경하는 것 
   - ObjectOutputStream : 바이트출력스트림과 연결되어 객체를 직렬화 하는 역할         
   - ObjectoutputStream으로 객체 직렬화 하기위해서 `oos.writeObject(객체)메소드` 사용       

- `역직렬화(deserialization)`
   - 파일에 저장되어있거나 네트워크에서 전송된 객체를 읽을 수도 있음
   - 입력스트림으로부터 읽어들인 연속적인 바이트를 객체로 복원하는 것
   - ObjectInputStream : 바이트입력스트림과 연결되어 객체로 역직렬화 하는 역할
   - ObjectInputStream의 `readobject()메소드`는 입력스트림에서 읽은 바이트를 역직렬화해서 객체로 생성함
      > readobject()메소드의 리턴타입은 Ojbect타입이므로, 객체 원래의 타입으로 변환해야 함                
      > `객체타입 변수명 = (객체타입) ois.readObject();`         
      > 복수의 객체를 저장할경우, 출력된 객체 순서와 동일한 순서로 객체를 읽어야 함               

<img src="https://user-images.githubusercontent.com/67494127/154808195-c8855646-f5d8-49be-8cf8-370939d65138.png" width="40%" height="80%">

```java
FileOutputStream fos = new FileOutputStream("C:/Temp/Object.dat");
ObjectOutputStream oos = new ObjectOutputStream(fos);//바이트출력스트림과 연결

//객체 직렬화를 위해 writeObject()메소드 사용
oos.writeObject(new Integer(123));
oos.writeObject(new int[]{9,8,7});
oos.writeObject(new String("고양이");

oos.flush();
oos.close();
fos.close();

FileInputStream fis = new FileInputStream("C:/Temp/Object.dat");
ObjectInputStream ois = new ObjectInputStream(fis); // 바이트입력스트림과 연결

// readobject()메소드통해 입력스트림에서 읽은 바이트를 역직렬화해서 객체로 생성함
Integer obj1 = (Integer) ois.readObject(); 
int[] obj2 = (int[]) ois.readObject();
String obj3 = (String) ois.readObject();

ois.close();
fis.close();
```

### 직렬화가 가능한 클래스(Serializable)
- Serializable 인터페이스
   - `public clas XXX implements Serializable { }`
      - 자바는 Serializable 인터페이스를 구현한 클래스만 직렬화 할 수 있도록 제한함
      - 필드나 메소드가 없는 빈 인터페이스이지만, 객체직렬화 할때 private필드를 포함한 모든 필드를 바이트로 변환해도 좋다는 표시 역할
   - 객체를 직렬화하면 바이트로 변환되는 것은 필드들이고, 생성자 및 메소드는 직렬화에 포함되지 않음
   - 역직렬화할때에는 필드 값만 복사됨
   - 필드 선언시 static 또는 transient가 붙어있는 경우 직렬화가 되지 않음
<img src="https://user-images.githubusercontent.com/67494127/154809520-72452682-d931-489b-8a03-5f1077133104.png" width="40%" height="80%">

- serialVersionUID 필드
   - 직렬화된 객체를 역직렬화할 때는 직렬화했을때와 같은 클래스를 사용해야함
      - 클래스 이름이 동일하더라도 클래스 내용이 변경되면, 역직렬화는 실패함
   - serialVersionUID 필드 : 같은 클래스임을 알려주는 식별자 역할을 함
      - Serializable 인터페이스를 구현한 클래스를 구현하면 자동적으로 serialVersionUID 정적필드가 추가됨
      - 클래스를 재컴파일 하면 serialVersionUID의 값이 달라짐
   - `static final long serialVersionUID = 정수값 ;`
      - 클래스 수정이 필요하다면 클래스 작성시 serialVersioinUID를 명시적으로 선언하면 됨
      - 명시적으로 선언되어있으면, 컴파일시 serialVersionUID 필드가 추가되지 않기 때문에 동일한 값을 유지할 수 있음

- wirteObject() 와 readObject()메소드
   > 부모클래스가 Serializable 인터페이스를 구현하고 있지 않고            
   > 자식클래스만 Serializable 인터페이스를 구현하고 있다면             
   > 자식 객체를 직렬화 할때 부모의 필드는 직렬화에서 제외됨                
   > 부모클래스 필드를 직렬화 하고 싶다면 2가지 방법 있음               
      - 부모클래스가 Serializable 인터페이스를 구현하도록 함
      - 자식클래스에서 writeObject()와 readObject()메소드를 선언해서 부모객체의 필드를 직접 출력시킴    
```java
Public class Parent{
   public String field1;
}
```

```java
Public class Child extends Parent implements Serializable{
   public String field2;
   
   private void writeObject (ObjectOutputStream out) throws IOException {
      out.writeUTF(field1); // out.writXXX(부모필드); 부모객체의 필드값 출력
      out.defaultWriteObject(); // 자식객체의 필드갑을 직렬화
   }

   private void ReadObject (ObjectInputStream in) throws IOException, ClassNotFoundException {
      field1 = in.readUTF(); // 부모필드 = in.readXXX(); 부모객체의 필드값 읽어옴
      int.defaultReadObject(); // 자식객체의 필드값 역직렬화
   }
}

```