# 자바 오버라이딩

[Overload](Java-Overload)와 헷갈리지 않도록 확실하게 이해하자.

>부모가 가지고 있는 메소드를 **재정의**

- **메소드 오버라이드 하면, 항상 자식클래스에서 정의된 메소드가 호출**된다.
- `super`키워드를 이용하면, **부모의 메소드를 호출 가능.**

**예제**
```java
//run 메소드를 가지고 있는  Car클래스 
public class Car{
    public void run(){
        System.out.println("Car의 run메소드");
    }
}

//Car 를 상속받는 Bus 클래스 
public class Bus extends Car{
    public void run(){
        System.out.println("Bus의 run메소드");
    }
}

public class BusExam{
    public static void main(String args[]){
        Bus bus = new Bus();
        super.run();  // 부모의 run()메소드를 호출 
        bus.run();  //Car의 run메소드가 실행된다. 
    }
}
```

**출력**
```
Car의 run메소드
Bus의 run메소드
```
