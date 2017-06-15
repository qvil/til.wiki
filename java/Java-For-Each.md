# 자바 for each문

## 문법

```java
for (type var: iterate) {
    body-of-loop
}
```
>위 iterate는 루프를 돌릴 객체이고 iterate 객체에서 한개씩 순차적으로 var에 대입되어 for문을 수행하게 된다. iterate부분에 들어가는 타입은 루프를 돌릴수 있는 형태인 배열 및 ArrayList등이 가능하다.

>따로 반복회수를 임의로 주는 형태가 아니라면 for each를 이용해서 훨씬 간단하게 작성할 수 있다. 루프를 핸들링할 수는 없기 때문에 1스탭씩 순차적으로 반복할때만 사용가능하다는 제약이 있다. [점프 투 자바 - for each 문](https://wikidocs.net/264)

## 예제

```java
public class ForEachExam{
  public static void main(String[] args){
    int [] array = {1,5,3,6,7};
    //for each문을 이용해서 array의 값을 한 줄씩 출력하세요
		for(int num : array) {
      System.out.println(num);
    }
  }
}
```

## 참고

* [점프 투 자바 - for each 문](https://wikidocs.net/264)
* [{*}helloworld - for each - 실습](http://tryhelloworld.co.kr/courses/자바-입문/lessons/for-each-실습)