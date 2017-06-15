# 자바 패키지

- package이름은 보통 도메인 이름을 거꾸로 적은 후, 그 뒤에 프로젝트 이름을 붙여서 만든다. 물론, 프로젝트 이름 뒤에 또 다른 이름이 나올 수도 있다.
    - com.qvil.Hello
- package이름은 폴더명 점 폴더명 점 폴더명 과 같은 형식으로 만들어진다. 각각의 폴더명은 숫자로 시작할 수 없다.
    - 예) 8cruz.com 이고 프로젝트 이름이 javastudy 라면 com.eightcruz.javastudy.Hello
    - 도메인이 숫자로 시작되는데 패키지명은 첫글자에 숫자를 사용할 수 없으므로 적절하게 수정한다.
- 도메인으로 사용하는 이유는 패키지가 중복되는것을 방지하기 위함이므로, 반드시 존재하는 도메인이 아니라도 상관없다.

## 사용할 때는 import    

**Good**
```java
import com.qvil.javaStudy.Hello;
```
```java
import com.qvil.javaStudy.*;
```

## import 안하고 사용하기

**Bad**
```java
com.qvil.javaStudy.Hello h = new com.qvil.javaStudy.Hello(); // Bad
```