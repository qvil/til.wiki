# 자바 String 클래스

## 요약

- `==`으로 인스턴스 비교하면 `주소`비교
- `equals()`로 인스턴스 비교하면 `값`비교

## 본문

>`==` 연산자를 이용해서 String을 비교하면 레퍼런스를 비교하기 떄문에 같은 값인지 확인할 수 없습니다. 같은 값인지 확인하고 싶을때는 `.equals`를 사용하면 되는데요. 다음 코드를 실행해서 .equals의 동작을 확인해 보세요. [{*}helloworld - String클래스 - 실습](http://tryhelloworld.co.kr/courses/자바-입문/lessons/string클래스-실습-fdd2ea0c-8b1b-48a9-a95d-0eef6ec5f9e0?step=1)

## 예제

```java
public class StringExam{
	public static void main(String[]args){
		String str1 = new String("Hello world");
		String str2 = new String("Hello world");

		if(str1 == str2){
			System.out.println("str1과 str2는 같은 레퍼런스입니다.");
		}
		else{
			System.out.println("str1과 str2는 다른 레퍼런스입니다.");
		}
	}
}
```

```
str1과 str2는 다른 레퍼런스입니다.
```

```java
if( str1.equals(str2) ){
    System.out.println("str1과 str2는 같은 값을 가지고 있습니다.");		
}
else{
    System.out.println("str1과 str2는 다른 값을 가지고 있습니다.");
}
```

```
str1과 str2는 같은 값을 가지고 있습니다.
```

## 참고

* [{*}helloworld - String클래스 - 실습](http://tryhelloworld.co.kr/courses/자바-입문/lessons/string클래스-실습-fdd2ea0c-8b1b-48a9-a95d-0eef6ec5f9e0?step=1)