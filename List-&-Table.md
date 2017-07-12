# List & Table
목록(List)와 표(Table) 형식 표현을 위한 태그

## 목록 (List)
### 순서없는 목록 (Unordered List)
```html
<!DOCTYPE html>
<html>
  <body>
    <h2>Unordered List with Default Bullets</h2>

    <ul>
      <li>Coffee</li>
      <li>Tea</li>
      <li>Milk</li>
    </ul>  
  </body>
</html>
```

### 순서있는 목록 (Ordered List)
```html
<!DOCTYPE html>
<html>
  <body>
    <h2>Ordered List</h2>

    <ol>
      <li>Coffee</li>
      <li>Tea</li>
      <li>Milk</li>
    </ol>  
  </body>
</html>
```

type 속성을 사용하여 순서를 나타내는 문자를 조정할 수 있다

- **1** 숫자 (기본값)
- **A** 대문자 알파벳
- **a** 소문자 알파벳
- **I** 대문자 로마숫자
- **i** 소문자 로마숫자
```html
<ol type="I">
  <li value="2">Coffee</li>
  <li value="4">Tea</li>
  <li>Milk</li>
</ol>
```
start 속성으로 리스트의 시작값을 지정할 수 있다.
```html
<ol start="3">
  <li>Coffee</li>
  <li>Tea</li>
  <li>Milk</li>
</ol>
```
reversed 속성을 지정하면 리스트의 순서값을 역으로 표현한다.
```html
<ol reversed>
  <li>Coffee</li>
  <li>Tea</li>
  <li>Milk</li>
</ol>
```
### 정의 목록
- **dl** 정의 목록 표시
- **dt** 정의할 용어
- **dd** 정의할 설명
```html
<dl>
<!DOCTYPE html>
<html>
  <body>
    <dl>
      <dt>질문</dt>
      <dd>답</dd>
    </dl>
  </body>
</html>
```

### 중첩 목록
```html
<!DOCTYPE html>
<html>
  <body>
    <h2>A Nested List</h2>

    <ul>
      <li>Coffee</li>
      <li>Tea
        <ol>
          <li>Black tea</li>
          <li>Green tea</li>
        </ol>
      </li>
      <li>Milk</li>
    </ul>
  </body>
</html>
```
목록 태그는 네비게이션 메뉴를 만들 때 자주 사용된다.

## 테이블
표(table)을 만들 때 사용하는 태그이다. 과거에는 테이블 태그를 사용하여 레이아웃을 구성하기도 하였으나 모던 웹에서는 주로 공간 분할 태그인 div 태그를 사용하여 레이아웃을 구성한다.

- **tr** 표 내부의 행 (table row)
- **th** 행 내부의 제목 셀 (table heading)
- **td** 행 내부의 일반 셀 (table data)

![](http://poiemaweb.com/img/html_table_structure.gif)

```html
<!DOCTYPE html>
<html>
  <body>
    <table border="1">
      <tr>
        <th>First name</th>
        <th>Last name</th>		
        <th>Score</th>
      </tr>
      <tr>
        <td>Jill</td>
        <td>Smith</td>		
        <td>50</td>
      </tr>
      <tr>
        <td>Eve</td>
        <td>Jackson</td>		
        <td>94</td>
      </tr>
      <tr>
        <td>John</td>
        <td>Doe</td>		
        <td>80</td>
      </tr>
    </table>
  </body>
</html>
```
테이블 태그의 속성은 아래와 같다.
- **border** 표 테두리 두께 지정. (CSS border property를 사용하는 것이 더 나은 방법이다.)
- **rowspan** 해당 셀이 점유하는 행의 수 지정
- **colspan** 해당 셀이 점유하는 열의 수 지정
- **colgroup** 셀의 넓이 지정

### thead
테이블의 머리말은 <thead>요소 안에 배치한다.

### tbody
본문은 <tbody> 요소 안에 배치한다.

### tfoot
꼬리말은 <tfoot> 요소 안에 배치한다
```html
<!DOCTYPE html>
<html>
  <head>
    <style>
      table, th, td {
        border: 1px solid black;
        border-collapse: collapse;
      }
      th, td {
        padding: 5px;
        text-align: left;    
      }
    </style>
  </head>
  <body>
	<h2>Cell that spans two columns:</h2>
	<table>
		<colgroup>
			<col width="20%">
			<col width="30%">
			<col width="*">
		</colgroup>
	
		<tr>
			<th>Name</th>
			<th colspan="2">Telephone</th>
		</tr>
		<tr>
			<td>Bill Gates</td>
			<td>555 77 854</td>
			<td>555 77 855</td>
		</tr>
	</table>
	
	<h2>Cell that spans two rows:</h2>
	<table>
		<tr>
			<th>Name:</th>
			<td>Bill Gates</td>
		</tr>
		<tr>
			<th rowspan="2">Telephone:</th>
			<td>555 77 854</td>
		</tr>
		<tr>
			<td>555 77 855</td>
		</tr>
		</table>

	<table>
		<colgroup>
			<col width="20%">
			<col width="30%">
			<col width="*">
		</colgroup>
		
		<thead>
			<tr>
				<th>제목</th>
				<th>제목</th>	
				<th>제목</th>							
			</tr>
		</thead>
		<tbody>
			<tr>
				<td>본문</td>
				<td>본문</td>
				<td>본문</td>
			</tr>
		</tbody>
		<tfoot>
			<tr>
				<td>푸터</td>
				<td>푸터</td>
				<td>푸터</td>
			</tr>
		</tfoot>
	</table>
  </body>
</html>

