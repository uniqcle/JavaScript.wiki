- Ajax Request ```.load()```, ```$.get()```, ```$.post()```, ```$.getJSON()```, ```$.getScript()``` 
- ```jqXHR``` Props ```responseText```, ```responseXML```, ```status```, ```statusText```
- ```jqXHR``` Mehtods ```.done()```, ```.fail()```, ```.always()```, ```.abort()```

## Ajax Request

#### ```.load()```
Загрузка HTML кода в необходимый DOM элемент на странице.
```js
.load(url [,data] [,complete])
//url - строка, содержащая URL адрес, на который необходимо отправить запрос
//data данные (в формате строки или объекта)
//complete – указываются посредством функции Function(responseText, textStatus, xhr)
     // responseText - ответ сервера
     // textStatus - статус ответа
     // xhr - XMLHTTPRequest объект
```

Метод ```.load()``` является самым простым способом для получения данных с сервера, он эквивалентен ```$.get( url, data, success )```, за исключением того, что он **является методом**, а не глобальной функцией и имеет неявную функцию обратного вызова. 

При обнаружении успешного ответа от сервера (когда свойство ```textStatus``` имеет значение ```"success"```, или ```"notmodified"```), метод ```.load()``` задает возвращаемые от сервера данные (HTML содержимое) соответствующему элементу, или элементам. 

```js
$(document).ready(function(){               
    $('#example-1').click(function(){       
        $(this).load('ajax/example.html');               
    }) 
}); 
```

<details> 
<summary> Загружаем данные с сервера и размещаем, возвращенный HTML </summary> 

```html
<!DOCTYPE html>
<html>
	<head>
		<title>Использование метода .load()</title>
		<script src = "https://ajax.googleapis.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>
		<script>
	$( document ).ready(function() {
	  $( "button" ).click(function() { // задаем функцию при нажатиии на элемент <button>
	    $( "div" ).load( "test.php", function( response, status, xhr ) { // с использованием AJAX запроса загружаем данные с сервера и размещаем, возвращенный HTML код внутри элемента <div>, и вызываем функцию обратного вызова
	      console.log( response ); // строка соответствующая данным, присланным от сервера
	      console.log( status ); // строка соответствующая статусу запроса
	      console.log( xhr.status ); // числовой код состояния ответа от сервера
	      console.log( xhr.statusText ); // сообщение о состоянии ответа
	    })
	  })
	});
		</script>
	</head>
	<body>
		<button>Клик</button>
		<br><br>
		<div></div>
	</body>
</html>
```
</details>

## ```jqXHR``` Props

## ```jqXHR``` Mehtods