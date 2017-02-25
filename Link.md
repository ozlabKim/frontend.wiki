#HTML의 핵심 개념인 Hyperlink

HyperText의 Hyper는 컴퓨터 용어로서 텍스트 등의 정보가 동일 선상에 있는 것이 아니라 다중으로 연결되어 있는 상태를 의미한다.

이것은 HTML의 가장 중요한 특징인 link의 개념과 연결되는데 기존 문서나 텍스트의 선형성, 고정성의 제약에서 벗어나 사용자가 원하는 순서대로 원하는 정보를 취득할 수 있는 기능을 제공한다. 한 텍스트에서 다른 텍스트로 건너뛰어 읽을 수 있는 이 기능을 `하이퍼링크(hyper link)`라 한다.

HTML link는 hyperlink를 의미하며 a tag가 그 역할을 담당한다.
```html
<!DOCTYPE html>
<html>
  <body>
    <a href="http://www.google.com">Visit google.com!</a>
  </body>
</html>
```

##href 속성
링크의 위치를 값으로 받는다. 사용 가능한 값은 아래와 같다.

- **절대 URL** 웹사이트 URL (href=”http://www.example.com/default.html”)
- **상대 URL** 자신의 위치를 기준으로한 대상의 URL (href=”html/default.html”)
- **fragment identifier** 페이지 내의 특정 id를 갖는 요소에의 링크 (href=”#top”)
- **기타 프로토콜** https://, ftp://, mailto:, file:, etc..
- **script** href=”javascript:alert(‘Hello’);”

```html
<a href="http://www.google.com">URL</a>
<a href="html/my.html">Local file</a>
<a href="#top">fragment identifier</a>
<a href="mailto:someone@example.com?Subject=Hello%20again">Send Mail</a>
```

##상대URL
- **동일한 폴더** `<a hefr="main.html"></a>`
- **자식 폴더** `<a hefr="main/main.html"></a>`
- **손자 폴더** `<a hefr="home/main/main.html"></a>`
- **부모 폴더** `<a hefr="../main.html"></a>`
- **할아버지 폴더** `<a hefr="../../main.html"></a>`
- **최상위 폴더** `<a hefr="/main.html"></a>`

##target 속성
- **_blank** 링크를 클릭했을 때 연결문서를 새로운 윈도우나 탭에서 오픈한다
- **_self** 링크를 클릭했을 때 연결문서를 현재 윈도우에서 오픈한다 (기본값)
- **_parent** 링크를 클릭했을 때 연결문서를 부모(상위레벨) 윈도우에서 오픈한다
- **_top** 링크를 클릭했을 때 연결문서를 최상위 윈도우에서 오픈한다.

##디렉터리 구조
대형 웹사이트의 경우 각 사이트의 페이지는 섹션 별로 별도 폴더에 관리하는 것이 좋다. 웹사이트에서 폴더는 디렉터리라고도 한다.

