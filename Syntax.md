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