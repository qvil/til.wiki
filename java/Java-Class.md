<a name="top" />

# 자바 Class

## 필드(Field)선언

>클래스의 속성을 자바에서는 필드라고 한다.

**예제**

```java
public class Human {
    int age;
    String name;
}
```

**참고**

[{*}helloworld - 필드(Field)선언 - 실습](http://tryhelloworld.co.kr/courses/자바-입문/lessons/필드field선언-실습)

[Back to top](#top)

## 메소드

참조타입에 대한 좋은 예제를 가져왔다. 출처는 아래 `출처` 참고

**해석**

1. 메소드에 변수`value`를 넘겨주면 그 **값**을 넘기기 때문에(**주소가 아님**) 메소드 안에서 `value++`연산을 실행해도 복사된 값이 연산되기 때문에 main메소드의 변수 `value`의 값은 변하지 않는다.
2. 메소드에 배열`arr`을 넘겨주면 그 배열의 **주소(포인터 혹은 참조)**를 넘기기 때문에(**값이 아님**) `arr[i] ++`연산을 실행하면 `arr[0]`의 값 또한 변경됨.

**예제**

```java
class ReferenceTypeExam{
	public static void main(String []args){
		ReferenceTypeExam exam = new ReferenceTypeExam();
		
		//기본형 변수value1을 addOne에 전달합니다.
		int value = 10;
		exam.addOne(value);
		System.out.println("기본형 변수의 값을 다른 메소드에서 변경한 결과: "+value);
		
		//참조형 변수arr을 addOne에 전달합니다.
		int []arr = {10};
		exam.addOne(arr);
		System.out.println("참조형 변수의 값을 다른 메소드에서 변경한 결과: "+arr[0]);
	}
	
	
	public void addOne(int value){
		value++;
	}
	
	public void addOne(int[] arr){
		for(int i = 0; i<arr.length ; i++){
			arr[i] ++;
		}
	}
}
```

**참고**

[{*}helloworld - 필드(Field)선언 - 실습](http://tryhelloworld.co.kr/courses/자바-입문/lessons/메소드-사용해보기-실습)