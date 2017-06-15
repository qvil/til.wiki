# 자바 super, 부모 생성자

>클래스가 인스턴스화 될때, 생성자가 실행되면서
>1. 부모의 생성자 실행
>2. 자신의 생성자 실행

## super

- 자신을 가르키는 키워드 this
- 부모를 가르키는 키워드 super
    - super()는 부모의 생성자
    - 부모의 생성자를 호출하지 않으면, 부모의 기본 생성자 자동으로 호출

**예제**
```java
public class Car{
    public Car(){
        System.out.println("Car의 기본생성자입니다.");
    }
}

public class Bus extends Car{
    public Bus(){
        System.out.println("Bus의 기본생성자입니다.");
    }

}
```

```java
public Bus(){
    super(); // 기본 생성자 호출이라 써도 안써도 결과는 똑같음
    System.out.println("Bus의 기본생성자입니다.");
}
```

**결과**
```
Car의 기본생성자입니다.
Bus 기본생성자입니다.
```

>## 부모의 생성자가 아닌 다른 생성자 호출

- 클래스가 기본 생성자(매개변수가 없는 생성자)가 없는 경우도 있음.
- 아래 예제처럼 클래스가 바뀌면 기본 생성자가 없기 때문에 컴파일 오류

**예제**

```java
public class Car{
    public Car(String name){
        System.out.println(name + " 을 받아들이는 생성자입니다.");
    }
}
```

**해결**

```java
public Bus(){
    super("소방차"); // 문자열을 매개변수로 받는 부모 생성자를 호출하였다.
    System.out.println("Bus의 기본생성자입니다.");
}
```

>super 키워드는 자식에서 부모의 메소드나 필드를 사용할 때도 사용한다.
