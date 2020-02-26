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
$(document).ready(function(){              // по окончанию загрузки страницы
    $('#example-1').click(function(){      // вешаем на клик по элементу с id = example-1
        $(this).load('ajax/example.html'); // загрузку HTML кода из файла example.html               
    }) 
}); 
```

## ```jqXHR``` Props

## ```jqXHR``` Mehtods