# 자바 String 클래스의 메소드

## 문자열 메소드

- 문자열 붙이기 - concat
    - [concat 과 + 연산자의 차이](http://tryhelloworld.co.kr/questions/571)
        - `concat`을 사용하면 합친 문자열을 new String으로 `String`클래스에서 합침.  **문자열을 더할 때마다 주소를 새로 할당**
        - `+`연산자를 사용하면 `StringBuilder`클래스에서 합침. **문자열을 합쳐도 같은 주소를 사용**
        - **결론 : 여러 문자를 합칠 때, `+`연산자 사용하면 좋음.**
- 문자열 자르기 - substring

**예제**
```java
public class StringExam{
	public static void main(String[] args) {
		String str1 = "안녕하세요. ";
		String str2 = "벌써 여기까지 오셨네요. 끝까지 화이팅!!";

		String concatResult;
		String substringResult;

		//아래쪽에 코드를 작성하세요.
	
		concatResult = str1.concat(str2);
		substringResult = str1.substring(2);
	
		//이 아래는 정답 확인을 위한 코드입니다. 수정하지 마세요.
		System.out.println(concatResult);
		System.out.println(substringResult);
	}
 
}
```

**결과**
```
안녕하세요. 벌써 여기까지 오셨네요. 끝까지 화이팅!!
하세요. 
```

## 참고

* [{*}helloworld - String클래스의 메소드 - 실습](http://tryhelloworld.co.kr/courses/자바-입문/lessons/string클래스의-메소드-실습)