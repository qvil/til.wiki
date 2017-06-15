# 자바 메소드 오버로딩

[Override](Java-Override)와 헷갈리지 않도록 확실하게 이해하자.

>매개변수의 유형과 개수가 다르게 하여 같은 이름의 메소드를 여러 개 가질 수 있게하는 기술

**예제**
```java
public class Overloading {
	public int sum(int x, int y) {
		return x + y;
	}
	
	public int sum(int x, int y, int z) {
		return x + y + z;
	}
	
	public String sum(String x, String y) {
		return x + y;
	}
	
//	public int sum(int a, int b) { // 매개변수의 이름이 아니라 타입이 중요
//		
//	}
}
```
```java
public class OverloadTest {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		Overloading o = new Overloading();
		
		System.out.println(o.sum(1,2));
		System.out.println(o.sum(1,2,3));
		System.out.println(o.sum("1","2"));
	}

}
```

**출력**
```
3
6
12
```
