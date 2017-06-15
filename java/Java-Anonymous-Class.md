<!-- TOC -->

- [자바 익명 클래스(Anonymous Class)](#자바-익명-클래스anonymous-class)
    - [궁금한 점](#궁금한-점)

<!-- /TOC -->

# 자바 익명 클래스(Anonymous Class)

- 익명 중첩 클래스 혹은 익명 클래스
- 익명클래스를 만드는 이유는 Action을 상속받는 클래스를 만들 필요가 없을 경우
- Action을 상속받는 클래스가 해당 클래스에서만 사용되고 다른 클래스에서는 사용되지 않는 경우이다.

**예제**
```java
//추상클래스 Action 
public abstract class Action{
    public abstract void exec();
}

//추상클래스 Action을 상속받은 클래스 MyAction

public class MyAction extends Action{
    public void exec(){
        System.out.println("exec1");
    }
}

//MyAction을 사용하는 클래스 ActionExam 
public class ActionExam{
    public static void main(String args[]){
        // 아래 두가지 action 변수 타입에 따른 차이는? -> 궁금한 점
        Action action = new MyAction();
        // MyAction action = new MyAction(); // 같은 결과가 나온다.
        action.exec();
    }
}
```

**출력**
```java
exec1
```

**예제**
```java
//MyAction을 사용하지 않고 Action을 상속받는 익명 클래스를 만들어서 사용하도록 수정해 보도록 하겠습니다.
public class ActionExam{
    public static void main(String args[]){
        Action action = new Action(){
            // 괄호 안에는 메소드를 구현하거나 메소드를 추가할 수 있다. 이렇게 생성된 이름 없는 객체를 action이라는 참조변수가 참조하도록 하고, exec()메소드를 호출.
            public void exec(){
                System.out.println("exec3");
            }
        };
        action.exec();
    }
}
```

**출력**
```java
exec3
```

## 궁금한 점

- 아래 두가지 action 변수 타입에 따른 차이는?
    - Action action
        - Action클래스에서 추상메서드가 아니라 exec()를 정의해도 MyAction에서 상속받아서 오버라이딩 해버리기 때문에 결국 MyAction의 함수가 호출되는게 아닌가? 그렇다면 명시적으로 MyAction 타입으로 선언하는것이 낫지 않은가?
    - MyAction action
        - 생각해보니까 현재 예제에서는 의미가 없을 것 같다.

```java
Action action = new MyAction(); // 같은 결과가 나온다.
MyAction action = new MyAction(); // 같은 결과가 나온다.
action.exec();
```