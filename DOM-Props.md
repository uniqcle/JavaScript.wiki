Значения атрибутов (```disabled```, ```checked```, ```selected```, ```hidden```, ```readonly``` и т.п.) отличиаются от соответствующим им DOM-свойств. При этом значение атрибута - это всегда строка, а DOM-свойства - нет. Разные DOM-свойства могут иметь разные типы данных. Например, DOM-свойства ```disabled```, ```checked```, ```selected``` и другие, подобные этим, имеют логический тип.

Как в этом случае определяется значение этих DOM-свойств? Этот процесс описан в стандарте. В соответсвии с ним, значение этих DOM-свойств (```disabled```, ```checked``` и т.п.) равно ```true```, когда такой атрибут присутствует у тега и при этом не важно какое он имеет значение. В противном случае значения таких DOM-свойств равны false.

> ```attr()``` - работа с текстовыми атрибутами, ```prop()``` - булевые свойства. 

```js
// Get the value of a property:
$(selector).prop(property)

// Set the property and value:
$(selector).prop(property,value)

// Set property and value using a function:
$(selector).prop(property,function(index,currentvalue))

// Set multiple properties and values:
$(selector).prop({property:value, property:value,...})
```

### Get the value of a property

```js
<!DOCTYPE html>
<html>
	<head>
		<title>Сравнение методов .attr() и prop() при получении значения</title>
		<script src = "https://ajax.googleapis.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>
		<script>
	$( document ).ready(function(){
	  $( "input" ).change(function(){ // вызываем событие при изменении элемента
	    $( "div" ).html( // добавляем в элемент <div> содержимое
	      '<p>.attr( "checked" ) - <b>' + $( this ).attr( "checked" ) + "</b></p>" + // вызываем метод attr() на элементе <input>
	      '<p>.prop( "checked" ) - <b>' + $( this ).prop( "checked" ) + "</b></p>" // вызываем метод prop() на элементе <input>
	    );
	  }).change(); // вызываем событие change после загрузки документа
	});
		</script>
	</head>
	<body>
		<label><input type = "checkbox" checked = "checked"> Почувствуй разницу</label>
		<div></div>
	</body>
</html>
```
### Set the property and value
**To check a checkbox** on a button click pass ```true```
```js
$("#button4").click(function (e) {
    $("input[type='checkbox']").prop("checked", true);
});
```
**To uncheck the checkbox** pass ```false```
```js
$("#button5").click(function (e) {
    $("input[type='checkbox']").prop("checked", false);
});
```
```js
<input type="text" class="form-input" id="input-1" disabled>
<input type="text" class="form-input" id="input-2" disabled>

<script>
// получим элемент #input-1
var input1 = $('#input-1');

// Вариант №1
// изменим значение DOM-свойства type на file
input1.prop('type', 'file');
// изменим значение DOM-свойства disabled на false
input1.prop('disabled', false);

// Вариант №2
input1.prop({
  'type': 'file',
  'disabled': false
})
</script>
```