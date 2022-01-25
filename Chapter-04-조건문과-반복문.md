# **조건문**
### 1. if문
```java
    if (조건식) { 실행문; }
    else if (조건식) { 실행문; }
    else if (조건식) { 실행문; }
    else { 실행문; }
```
  
### 2. switch문
```java
    int num = 0;
    switch (변수 num) {  // 변수에  byte, short, int, String, char 올 수 있음
    case 값1 : 
         실행문;
          break; // break가 없다면 break가 있을때까지 case값과 상관없이 연달아 실행됨 
    case 값2 : 
         실행문;
          break; 
    default: 
         실행문;
          break; 
    }
```

# **반복문**
### 1. for문
```java
  for ( 초기화 int i =0,  조건식 i <= 100,  증감식 i ++ ) {
     실행문 ;
  }
```
### 2. while문
```java
    초기화 ;
    while(조건식) {
       실행문장;
       증감식;
    }

```
```java
    초기화 ;
    while(조건식) {
        초기화;
        while(조건식){
            실행문장;
            증감식;
         }
        증감식;
    }
```

### 3. do - while문
```java
    초기화 ;
    do {
        실행문장;
        증감식;
    } while(조건식) ;
```
