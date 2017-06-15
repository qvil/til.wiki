# 자바 인터페이스
<!-- TOC -->

- [자바 인터페이스](#자바-인터페이스)
    - [정의](#정의)
    - [사용](#사용)
    - [궁금한 점](#궁금한-점)
    - [결론](#결론)

<!-- /TOC -->
## 정의

- 추상 메소드와 상수를 정의

```java
public interface TV{
    public int MAX_VOLUME = 100;
    public int MIN_VOLUME = 0;

    public void turnOn();
    public void turnOff();
    public void changeVolume(int volume);
    public void changeChannel(int channel);
}
```

- 인터페이스에서 변수를 선언하면 컴파일시 자동으로 아래와 같이 변경된다.
```java
public static final int MAX_VOLUME = 100;
public static final int MIN_VOLUME = 0;
```
- 인터페이스에서 정의된 메소드는 모두 추상 메소드로, 컴파일시 자동으로 아래와 같이 변경된다.
```java
public abstract void on();
public abstract void off();
public abstract void volume(int value);
public abstract void channel(int number);
```

## 사용

- 인터페이스를 구현하는 클래스에서 `implements`키워드 사용

```java
public class LedTV implements TV{
    public void on(){
        System.out.println("켜다");
    }
    public void off(){
        System.out.println("끄다");   
    }
    public void volume(int value){
        System.out.println(value + "로 볼륨조정하다.");  
    }
    public void channel(int number){
        System.out.println(number + "로 채널조정하다.");         
    }
}
```

- 인터페이스가 가지고 있는 메소드를 하나라도 구현하지 않는다면 해당 클래스는 추상클래스가 된다.(추상클래스는 인스턴스를 만들 수 없음)
```java
public class LedTVExam{
    public static void main(String args[]){
        TV tv = new LedTV(); // 인터페이스 메소드를 모두 구현했으므로 인스턴스 만들 수 있다.
        tv.on();
        tv.volume(50);
        tv.channel(6);
        tv.off();
    }
}
```

## 궁금한 점
- 아래 [결론](#결론)의
    - 참조변수의 타입으로 인터페이스를 사용할 수 있다. 이 경우 인터페이스가 가지고 있는 메소드만 사용할 수 있다. -> ??

## 결론

- 참조변수의 타입으로 인터페이스를 사용할 수 있다. 이 경우 인터페이스가 가지고 있는 메소드만 사용할 수 있다. -> ??
- 만약 TV인터페이스를 구현하는 LcdTV를 만들었다면 위의 코드에서 new LedTV부분만 new LcdTV로 변경해도 똑같이 프로그램이 동작할 것다. **동일한 인터페이스를 구현한다는 것은 클래스 사용법이 같다는 것을 의미**한다.
- 클래스는 이러한 인터페이스를 여러개 구현할 수 있다.