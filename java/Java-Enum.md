<a name="top" />

# 자바 열거형

## 옛날에 쓰던 열거형 방식

```java
public static final String MALE="MALE";
String string = MALE;
string = "male"; // 열거형 이외의 값도 넣어짐.
```

## 현재 열거형
```java
enum Gender {
	MALE, FEMALE
};

Gender gender;
gender = Gender.MALE; // true
gender = Gender.FEMALE; // true
gender = "female"; // false(열거형 이외의 값을 넣을 수 없음.)
```
