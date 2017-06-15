<a name="top" />

# 자바에서 배열 초기화 하는 방법

>C에서 처럼 `int array[3] = {1,2,3};` 이런 문법이 오류를 발생시킨다. 왜그런가 찾아보니...

## 요약

>문법상 이렇게 써야 하는 듯 -> `int[] height = new int[11];  or int height[] = new int[11];`

## 본문

### [How to declare and initialize an array in Java? - Stack Over Flow](http://stackoverflow.com/questions/1200621/how-to-declare-and-initialize-an-array-in-java)

>You can either use array declaration or array literal (but only when you declare and affect the variable right away, array literals cannot be used for re-assigning an array).

>배열 선언 또는 배열 리터럴을 사용할 수 있습니다 (단, 변수를 즉시 선언하고 영향을 주어야하며 배열 리터럴을 사용하여 배열을 다시 할당 할 수 없습니다).

For primitive types:
```java
int[] myIntArray = new int[3];
int[] myIntArray = {1,2,3};
int[] myIntArray = new int[]{1,2,3};
```

For classes, for example String, it's the same:
```java
String[] myStringArray = new String[3];
String[] myStringArray = {"a","b","c"};
String[] myStringArray = new String[]{"a","b","c"};
```

For more examples, [see the documentation page.](http://stackoverflow.com/documentation/java/99/arrays/404/creating-and-initializing-arrays#t=201607261943570177)


### [개발이 하고 싶어요 - 블로그](http://hyeonstorage.tistory.com/175)

>Java에서 배열은 객체이다. 배열을 생성하기 위해서는 배열을 반드시 선언해야 한다.

```java
int[] height = new int[11];  or int height[] = new int[11];
```

### [자바 배열 선언 및 초기화 메모리에 어떻게 나열되는지 설명 - Tistory](http://kd3302.tistory.com/25)

>배열명 Stack에 4byte, 배열의 값은 Heap영역에 변수 타입에따라 할당.

## 결론

>문법상 이렇게 써야 하는 듯 -> `int[] height = new int[11];  or int height[] = new int[11];`

1. 배열명은 Stack 영역에 메모리 4byte로 할당
2. 배열의 값은 Heap 영역에 변수 타입에 따라(int : 4byte, char : 2byte...) 순차적으로 할당
3. Heap영역 메모리는 자동으로 Garbage Collertor에 의해 소멸된다.(자바특징)

[Back to top](#top)