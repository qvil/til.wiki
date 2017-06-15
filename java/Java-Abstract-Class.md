<!-- TOC -->

- [자바 추상 클래스](#자바-추상-클래스)
    - [정의](#정의)
        - [내 예제](#내-예제)
        - [강의 예제](#강의-예제)

<!-- /TOC -->

# 자바 추상 클래스

>추상 클래스란 구체적이 않은 클래스

## 정의

- 클래스 앞에 `abstract`키워드
    - `public abstract class Bird() {}`
- 미완성 추상 메소드(내용이 없는, 구현이 되지 않은 메소드) 포함 가능
    - 추상 메소드는 리턴 타입 앞에 `abstract`키워드
- 추상 메소드는 인스턴스 생성 불가.

**예제**

```java
public abstract class Bird{
    public abstract void sing();

    public void fly(){
        System.out.println("날다.");
    }
}
```

>## **추상 클래스를 상속받는 클래스 생성**

- 추상 클래스를 상속받은 클래스는 추상 클래스가 갖고 있는 추상 메소드를 반드시 구현해야 함.
- 추상 클래스를 상속받고, 추상 클래스가 갖고 있는 추상 메소드를 구현하지 않으면 해당 클래스도 추상 클래스가 된다.

### 내 예제
Human.java
```java
public abstract class Human {
	public abstract void talk();
	public void common() {
		System.out.println("common");
	}
}

```
Chulsu.java
```java
package com.qvil.javaStudy;

public class Chulsu extends Human {
	public void talk() {
		super.common();
		System.out.println("Chulsu");
	}

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		Chulsu c = new Chulsu();
		c.talk();
	}

}
```

**출력**
```
common
Chulsu
```

### 강의 예제

```java
public class Duck extends Bird{
    @Override
    // Bird 클래스의 추상 메소드 sing() 구현
    public void sing() {
        System.out.println("꽥꽥!!");
    }
}
```

```java
public class DuckExam { 
    public static void main(String[] args) {
        Duck duck = new Duck();
        duck.sing();
        duck.fly();

        //Bird b = new Bird(); // [추상 클래스는 인스턴스 생성 불가](#자바-추상-클래스)
    }   
}
```