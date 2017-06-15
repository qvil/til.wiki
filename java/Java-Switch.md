# 자바 switch문

- 여러개의 `case`를 사용하고 한번에 `break;` 하면 코드 줄일 수 있음.
- Javascript처럼 switch문 안에서 `return;`은 안된다.

예제
```java
switch(month){
      case 1:
      case 2:
      case 12:
        season = "겨울";
        break;
      case 3:
      case 4:
      case 5:
        season = "봄";
        break;
      case 6:
      case 7:
      case 8:
        season = "여름";
        break;
      case 9:
      case 10:
      case 11:
        season = "가을";
        break;        
    }
```

## 참고

* [{*}helloworld - switch문 - 실습 2단계](http://tryhelloworld.co.kr/courses/자바-입문/lessons/switch문-실습-d645dd04-de46-42fb-b391-cd60a74bc945?step=1)