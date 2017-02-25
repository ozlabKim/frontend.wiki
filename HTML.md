# Front End Develop

문서 형식 정의(Document Type Definition, DTD) 태그는 출력할 웹 페이지의 형식을 브라우저에게 전달한다. 문서의 최상위에 위치해야 하며 대소문자를 구별하지 않는다. 문서별 기술 양식은 아래와 같다.

##문서 형식 정의
###HTML5
```html
<!DOCTYPE html>
```

###html4.01
```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
```

XHTML 1.0
```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
```

##HTML tag
html 태그는 모든 HTML 요소의 부모 요소이다. 즉 모든 요소는 html 요소의 자식 요소이며 html 요소 내부에 기술해야 한다. 단 `<!DOCTYPE>`는 예외이다.

```html
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Document</title>
</head>
<body>
	
</body>
</html>
```

##head tag
head 요소는 메타데이터를 포함하기 위한 요소이다. 메타데이터는 HTML 문서의 'meta' `title`, `style`, `link`, `script`에 대한 데이터로 화면에 표시되지 않는다.
head 요소에는 메타데이터 이외의 화면에 표시되는 일체의 요소를 포함시킬 수 없다.

**meta**
meta 요소는 description, keywords, viewport,  등 기타 메타데이터 정의에 사용된다. 메터데이터는 브라우저, 검색엔진(keywords) 등에에 의해 사용된다. (예: 페이스북, 카카오톡 링크, 모바일웹 등)

브라우저가 사용할 문자셋을 정의한다.
```html
<meta charset="UTF-8">
```

**title**
```html
<title>Title</title>
```

**link**
```html
<link rel="stylesheet" href="/assets/css/common.css" />
```

**script**
```html
<script type="text/javascript" src="/assets/js/jquery-1.11.0.min.js"></script>
```

****
<style></style>
<script></script>
```

- 텍스트
- 목록
- 링크
- 이미지
- 테이블
- 폼
- 추가마크업
````
- 레이어 개념과 박스모델


##CSS
###CSS기초
- 기초문법
- 선택자
- 상속
- 표현
```
- 색상
- 텍스트
- 박스
```
- 레이아웃
- 목록, 테이블, 폼


##HTML & CSS 활용
- 웹레이아웃 제작


##반응형웹사이트
- 가변그리드 & 새로운 레이아웃
- 미디어쿼리
- 반응형 레이아웃


##버전관리
- git
- [github](github.com)


##emmet
###에밋 [emmet](http://docs.emmet.io)
**변환 전**
```html
ul>li*3>a
```
**변환 후**
```html
<ul>
	<li><a href=""></a></li>
	<li><a href=""></a></li>
	<li><a href=""></a></li>
</ul>

```


##CSS전처리기
### LESS
**css**
```css
div {background-color: red;}
div span {color: red;}
```
**Less**
```css
@color

div {
  background-color: @color;
  span {
    color: @color;
  }
}
```
- SASS/SCSS


##JAVASCRIPT
- Javascript
- Jquery


##프로그램
- [coda2](https://panic.com/coda/)
맥에서 사용하는 대표적인 에디터

- [sourceTree](https://www.atlassian.com/software/sourcetree)
UI형태의 버전관리프로그램

- [MAMP](https://www.mamp.info/en)
로컬서버를 웹서버처럼 변환해주는 프로그램

- [webStorm](https://www.jetbrains.com/webstorm/)
웹프론트개발 IDC

###기타프로그램
- [Dash](https://kapeli.com/dash) 
코딩가이드