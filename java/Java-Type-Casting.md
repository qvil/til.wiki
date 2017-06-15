# 자바 기본형 타입 변환

참고 : [{*}helloworld - 기본형 타입 변환 - 실습](http://tryhelloworld.co.kr/courses/자바-입문/lessons/기본형-타입-변환-실습)

>Hint! 크기가 작은 타입의 변수의 값을 더 큰 타입으로 옮겨 담을때는 컴파일러에게 별도로 명령을 하지 않아도 됩니다.

예제
```java
public class TypeCastingExam {
	public static void main(String[] args) {
		int intValue = 200;
		//이 아래줄에 long형 변수 longValue를 선언하고 intValue에 들어있는 값을 담아보세요.
        //long longValue = (long)intValue; // OK
        long longValue = intValue; // OK
		System.out.println(longValue);
	}
}
```

실행결과
```
200
```