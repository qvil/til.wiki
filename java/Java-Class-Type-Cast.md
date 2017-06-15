<!-- TOC -->

- [자바 클래스 타입 변환](#자바-클래스-타입-변환)
    - [결론](#결론)
    - [궁금한 점](#궁금한-점)
    - [알게된 점](#알게된-점)
        - [예제](#예제)
        - [출력](#출력)
        - [결론](#결론-1)
    - [참고](#참고)

<!-- /TOC -->

# 자바 클래스 타입 변환

- 부모타입으로 자식객체를 참조가능(부모의 메소드만 사용 가능)
    - Bus는 Car의 메소드만 사용 가능
    - Bus의 메소드를 사용하고 싶으면 Bus타입 참조변수로 참조해야 함.(아래 예제 참고)


**예제**

Car.java
```java
public class Car{
    public void run(){
        System.out.println("Car의 run메소드");
    }
}
```
Bus.java
```java
public class Bus extends Car{
    public void ppangppang(){
        System.out.println("빵빵");
    }
}
```
BusExam.java
```java
public class BusExam{
    public static void main(String args[]){
        Car car = new Bus();
        car.run();
        // car.ppangppang(); // 컴파일 오류 발생

        Bus bus = (Bus)car;  //부모타입을 자식타입으로 형변환 
        bus.run();
        bus.ppangppang();
    }
}
```

**출력**
```java
Car의 run메소드
Car의 run메소드
빵빵
```

## 결론
- 객체 끼리 형변환 가능. **단 상속관계에 있을 때만 가능**
- 부모타입으로 자식타입의 객체를 참조할 때는 묵시적으로 형 변환
    - 묵시적 형 변환 : `Car car = new Bus();` 
    - 명시적 형 변환 : `Car car = (Car)new Bus();`
- 부모타입의 객체를 자식타입으로 참조하게 할때는 명시적 형변환 필요. **단 부모가 참조하는 인스턴스가 형변환 하려는 자식타입일 때만 가능**
    - 왜??[궁금한 점](#궁금한-점)

**예제**
```java
Car car = new Car();
Bus bus = (Bus)car;
```
혹은
```java
Bus bus = (Bus)new Car();
```

**출력**
```
Exception in thread "main" java.lang.ClassCastException: com.qvil.javaStudy.Car cannot be cast to com.qvil.javaStudy.Bus
	at com.qvil.javaStudy.BusExam.main(BusExam.java:17)
```

## 궁금한 점

- 부모타입의 객체를 자식타입으로 참조하게 하는 이유는??
    - 자식타입 참조하는 부모 객체에서 부모메서드 자식메서드 모두 위 에러 출력 -> 적절한 다른 예가 있나?
        - [helloworld 클래스 형변환 - 실습 2단계](http://tryhelloworld.co.kr/courses/자바-입문/lessons/클래스-형변환-실습?step=1#)
        - 함수의 파라미터를 한가지 타입으로 사용하고 싶은 경우에 사용. [알게된 점](#알게된-점) 참고
    - 위의 반대경우(자식타입의 객체를 부모타입으로 참조하게 하는 이유)는 아래 [참고](#참고)를 보면 이해 됨.

## 알게된 점

[궁금한 점](#궁금한-점)에서 질문했던 질문에 대한 답
>부모타입의 객체를 자식타입으로 참조하게 하는 이유는??

[helloworld 클래스 형변환 - 실습 2단계](http://tryhelloworld.co.kr/courses/자바-입문/lessons/클래스-형변환-실습?step=1#) 예제가 적절한 답이 된다.

### 예제

Car.java
```java
public class Car{
	public int gas;
}
```

Suv.java
```java
public class Suv extends Car{
}
```

Bus.java
```java
public class Bus extends Car{
}
```

GasStation.java
```java
public class GasStation{
	public static void main(String[]args){
		GasStation gasStation = new GasStation(); //gasStation인스턴스 생성
		Suv suv = new Suv(); //suv 인스턴스 생성
		Bus bus = new Bus(); //bus 인스턴스 생성

		//gasStation에서 suv에 기름을 넣습니다.
		gasStation.fill(suv);

		//gasStation에서 bus에 기름을 넣습니다.
		gasStation.fill(bus);
		
	}

// 	public void fill(Suv suv){
// 		System.out.println("Suv에 기름을 넣습니다.");
// 		suv.gas += 10;
// 		System.out.println("기름이 "+suv.gas+"리터 들어있습니다.");
// 	}

// 	public void fill(Bus bus){
// 		System.out.println("Bus에 기름을 넣습니다.");
// 		bus.gas += 10;
// 		System.out.println("기름이 "+bus.gas+"리터 들어있습니다.");
// 	}

	public void fill(Car car){
		//참고. car.getClass().getName()은 car오브젝트가 실제로 어떤 클래스인지를 알려줍니다.
		System.out.println(car.getClass().getName()+"에 기름을 넣습니다.");

		car.gas += 10;
		System.out.println("기름이 "+car.gas+"리터 들어있습니다.");
	}
}
```

### 출력

```
Suv에 기름을 넣습니다.
기름이 10리터 들어있습니다.
Bus에 기름을 넣습니다.
기름이 10리터 들어있습니다.
```

### 결론

함수의 파라미터로 부모타입의 객체를 받고 `car.getClass().getName()` 같은 클래스 확인하는 함수를 사용하여 `switch문`을 사용하면 **코드 중복을 막으면서 하나의 함수에서 분기 처리가 가능할 것 같다.** -> OOP의 장점

## 참고

- [http://hashcode.co.kr/questions/1881/자바에서-클래스-형변환을-하면-상위-클래스의-메소드만-사용-가능한-이유가-뭔가요](http://hashcode.co.kr/questions/1881/자바에서-클래스-형변환을-하면-상위-클래스의-메소드만-사용-가능한-이유가-뭔가요)
- [helloworld 클래스 형변환 - 실습 2단계](http://tryhelloworld.co.kr/courses/자바-입문/lessons/클래스-형변환-실습?step=1#)