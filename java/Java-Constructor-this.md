# 자바 생성자

## 특징
- 생성자는 리턴타입 없다.
- 생성자를 만들지 않으면 매개변수 없는 생성자가 컴파일할 때 자동으로 만들어짐.
- 매개변수 없는 생성자 = 기본생성자
- 생성자를 하나라도 만들면 기본생성자는 자동으로 안 만들어짐.

## 역할
- 객체 필드를 초기화 하는 역할
- Car 인스턴스가 반드시 name필드를 가지도록 만드는 예제
```java
public class Car{
    String name;

    public Car(String n){
        name = n;
    }
}
```
- 위 Car 클래스를 이용하여 Car 인스턴스 생성하는 예제
```java
public class CarTest {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		Car c1 = new Car("승용차");
		Car c2 = new Car(); // Error
		
		System.out.println(c1.name);
	}

}
```

# this

>현재 객체, 자기 자신을 나타낸다.

## 위 예제 this 사용 예제
```java
public class Car{
    String name;

    public Car(String name){
        this.name = name;
    }
}
```

# 생성자 오버로딩

>생성자도 오버로딩 가능하다.

**예제**
```java
public class Car{
    String name;
	int number;

    public Car(String name){
        this.name = name;
    }
    public Car(String name, int number){
        this.name = name;
        this.number = number;
    }
    public Car(){
        this("init", 0); // this() 자신의 생성자 호출
    }
}
```
```java
public class CarTest {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		Car c1 = new Car("이", 1);
		Car c2 = new Car();
		System.out.println(c1.name);
		System.out.println(c2.name);
	}
}
```

**출력**
```
이
init
```