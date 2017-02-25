#Introduction
[HTML (HyperText Markup Language)](https://ko.wikipedia.org/wiki/HTML)은 웹페이지를 기술하기 위한 [마크업 언어](https://ko.wikipedia.org/wiki/%EB%A7%88%ED%81%AC%EC%97%85_%EC%96%B8%EC%96%B4)이다. 조금 더 자세히 말하면 웹페이지의 `내용(content)`과 `구조(structure)`을 담당하는 언어로써 HTML 태그를 통해 정보를 구조화하는 것이다.

![](http://poiemaweb.com/img/html5.png)

* HTML5 문서는 반드시 `<!DOCTYPE html>`으로 시작하여 문서 형식(document type)을 HTML5로 지정한다.
* 실제적인 HTML document은 2행부터 시작되는데 `<html>`과 `</html>` 사이에 기술한다.
* `<head>`와 `</head>` 사이에는 document title, 외부파일의 참조, [metadata](https://ko.wikipedia.org/wiki/%EB%A9%94%ED%83%80%EB%8D%B0%EC%9D%B4%ED%84%B0)의 설정 등이 위치하며 이 정보들은 브라우저에 표시되지 않는다.
* 웹브라우저에 출력되는 모든 요소는 `<body>`와 `</body>` 사이에 위치한다.

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>Hello World</title>
  </head>
  <body>
    <h1>Hello World</h1>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.</p>
  </body>
</html>
```

HTML document는 .html 확장자를 갖는 순수한 텍스트 파일이다. 따라서 메모장 등으로도 편집할 수 있으나 다양한 편의 기능을 제공하는 editor 또는 IDE(Integrated Development Environment)를 사용하는 것이 일반적이다.

* Atom
* Sublime text
* Brackets
* webStorm
* EditPlus
* coda

##요소 (Element)
HTML 요소는 시작 태그(start tag)와 종료 태그(end tag) 그리고 태그 사이에 위치한 content로 구성된다.
![](http://poiemaweb.com/img/tag.png)

HTML document는 요소(Element)들의 집합으로 이루어진다.

태그는 대소문자를 구별하지 않으나 W3C: World Wide Web Consortium에서는 HTML4의 경우 소문자를 추천하고 있으므로 HTML5에서도 소문자를 사용하는 것이 일반적이다.

###요소의 중첩 (Nested Element)
요소는 중첩될 수 있다. 즉, 요소는 다른 요소를 포함할 수 있다. 이때 부자관계가 성립된다. 이러한 부자관계로 정보를 구조화하는 것이다.

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
  </head>
  <body>
    <h1>안녕하세요</h1>
    <p>반갑습니다!</p>
  </body>
</html>
```

html 요소는 웹페이지를 구성하는 모든 요소들을 포함한다. 위 예제를 보면 html 요소는 body 요소를 포함하며 body 요소는 h1, p 요소를 포함한다. 이 중첩 관계(부자 관계)로 웹페이지의 구조(structure)를 표현한다.

이런 중첩 관계(부자 관계)를 시각적으로 파악하기 쉽게 indent(들여쓰기)를 활용한다. 보기좋은 코드는 읽기 쉬우며 읽기 쉬운 코드는 좋은 코드이다.


###빈 요소 (Empty Element)
content를 가질 수 없는 요소를 빈 요소(Empty element or Self-Closing element)라 한다. 아래의 예와 같이 빈 요소는 content가 없으며(필요가 없다) 속성(Attribute)만을 가질 수 있다.

```html
<meta charset="utf-8">
```

빈 요소 중 대표적인 요소는 아래와 같다.
* br
* hr
* img
* input
* link
* meta

##속성 (Attribute)
속성이란 요소의 성질, 특징을 정의하는 명세이다. 요소는 속성을 가질 수 있으며 속성은 요소에 추가적 정보(예를 들어 이미지 파일의 경로, 크기 등)를 제공한다. 속성은 시작 태그에 위치해야 하며 속성명과 속성값의 쌍을 이룬다. (e.g. name=”value”)

![](http://poiemaweb.com/img/html-attribute.png)

```html
<img src="html.jpg" width="104" height="142">
```

위의 예에서 속성 src는 이미지 파일의 경로와 파일명, width는 이미지의 너비, height는 이미지의 높이 정보를 브라우저에 알려준다. 이 정보들을 사용하여 브라우저는 img 요소를 화면에 출력한다.

###글로벌 속성 (HTML Global Attributes)
글로벌 속성은 모든 HTML 요소의 공통 속성이다. 몇몇 요소에는 효과가 적용되지 않을 수 있지만, 글로벌 속성은 대체로 모든 요소에 사용될 수 있다.

자주 사용되는 글로벌 속성은 아래와 같다.
**id** 유일한 식별자(id)를 요소에 지정한다. 중복 지정이 불가하다.
**class** 스타일시트에 정의된 class를 요소에 지정한다. 중복 지정이 가능하다.
**hidden** css의 hidden과는 다르게 의미상으로도 브라우저에 노출되지 않게 된다.
**lang** 지정된 요소의 언어를 지정한다. 검색엔진의 크롤링 시 웹페이지의 언어를 인식할 수 있게 한다.
**style** 요소에 인라인 스타일을 지정한다.
**tabindex** 사용자가 키보드로 페이지를 내비게이션 시 이동 순서를 지정한다.
**title** 요소에 관한 제목을 지정한다.

##주석 (Comments)

주석(comment)는 주로 코드를 설명하기 위해 사용되며 브라우저는 주석을 화면에 표시하지 않는다.
```html
<!-- html 주석 -->
/* css 주석 */
// javascript 한줄 주석
/* javascript 여러줄 주석 */
```

##HTML Versions
**HTML5** 2014
**XHTML** 2000
**HTML 4.01** 1999
**HTML 3.2** 1997
**HTML 2.0** 1995
**HTML 1991








##문서 형식 정의
###HTML5
```html
<!DOCTYPE html>
```
br
hr
img
input
link
meta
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

###meta
meta 요소는 description, keywords, viewport,  등 기타 메타데이터 정의에 사용된다. 메터데이터는 브라우저, 검색엔진(keywords) 등에에 의해 사용된다. (예: 페이스북, 카카오톡 링크, 모바일웹 등)

브라우저가 사용할 문자셋을 정의한다.
```html
<meta charset="UTF-8">
```

SEO(검색엔진 최적화)를 위해 검색엔진이 사용할 keywords을 정의한다.
```html
<meta name="keywords" content="HTML, CSS, XML, XHTML, JavaScript">
```

웹페이지의 설명을 정의한다.
```html
<meta name="description" content="Web tutorials on HTML and CSS">
```

웹페이지의 저자을 명기한다.
```html
<meta name="author" content="John Doe">
```

웹페이지를 30초 마다 Refresh한다.
```html
<meta http-equiv="refresh" content="30">
```

###title
title 요소는 문서의 제목을 정의한다. 정의된 제목은 브라우저의 탭에 표시된다.
```html
<title>Title</title>
```

###link
link 요소에는 외부 리소스와의 연계 정보를 정의한다. 주로 HTML과 외부 CSS 파일을 연계에 사용된다.
```html
<link rel="stylesheet" href="/assets/css/common.css" />
```

###script
script 요소에는 client-side JavaScript를 정의한다. 외부 js파일을 연계한다.
```html
<script type="text/javascript" src="/assets/js/jquery-1.11.0.min.js"></script>
<script>
document.addEventListener('click', function() {
   alert('Clicked!');
});
</script>
```

###style
style 요소에는 css를 정의한다.
```css
<style>
* {
    margin: 0;
    padding: 0;
}
</style>
```