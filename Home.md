# Today I Learned

배운 것을 기록하고, 공유하자

<!--## Menu

- [Software](Software-Overview)-->

## 작성 규칙

>- [snowplow Wiki](https://github.com/snowplow/snowplow/wiki)의 메뉴 구조와 네이밍 룰을 참고함.
>- [마크다운문법 모음 블로그](http://blog.kalkin7.com/2014/02/05/wordpress-markdown-quick-reference-for-koreans/)

### 위키 구조

- 폴더(메뉴)는 Root의 `_Sidebar.md`에서 관리하며, `폴더이름-Overview.md`가 해당 폴더(메뉴)의 메인 페이지가 된다.

### 폴더 및 파일 네이밍 룰

- 폴더는 소문자, 파일은 첫글자만 대문자, 띄어쓰기는 `-`로 사용
    - 예제) 
        - 폴더 : javascript
        - 파일 : Javascript-Overview.md, 해당 주제 prefix 붙이는게 좋을 듯(파일이름 중복 방지)
            - 예제) Java-Array.md

### 링크

- 위키 링크는 `[설명](파일이름)`으로 사용. (.md) 붙이지 않음. 파일 이름과 설명이 같은 경우`[[파일이름]]`으로도 사용 가능.
- 폴더에 있는 파일도 이름이 겹치지 않으면 경로에 무관하게 `[설명](파일이름)` 혹은 `[[파일이름]]` 문법 사용 가능.
    - 예제)
        - `[[Home]]` 혹은 `[Javascript](Javascript-Overview)`

### 책갈피

```
<a name="top" />
<a name="overview" />

[Back to top](#top)
[Overview](#overview)
```