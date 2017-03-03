##Forms
form 태그는 사용자가 입력한 데이터를 수집하기 위해 사용되며 input, textarea, button, select, checkbox, radio button, submit button 등의 _입력 양식 태그를 포함_할 수 있다.
```html
<form>
...
form elements (input, checkbox, radio button, submit button...)
...
</form>
```
- **action** URL 입력 데이터(form data)가 전송될 URL 지정
- **method** get / post 입력 데이터(form data) 전달 방식 지정
```html
<!DOCTYPE html>
<html>
  <body>
    <form action="demo_form.php" method="get">
      First name: <input type="text" name="FirstName" value="Mickey"><br>
      Last name: <input type="text" name="LastName" value="Mouse"><br>
      <input type="submit" value="Submit">
    </form>
  </body>
</html>
```
submit button이 클릭되면 input 태그에 입력된 데이터가 form 태그의 method 속성에 지정된 방식으로 action 속성에 지정된 서버측의 처리 로직에 전달된다.

##input
input 태그는 form 태그 중에서 가장 중요한 태그로 사용자로부터 데이터를 입력받기 위해 사용된다.

input 태그는 다양한 종류가 있는데 type 속성에 의해 구분된다. form 태그 내에 존재하여야 입력 데이터를 전송할 수 있으나 `ajax`를 사용할 시에는 form 태그 내에 존재하지 않아도 된다.

- ****
- ****
- ****
- ****
- ****
