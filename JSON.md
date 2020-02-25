- JSON Structure
- JSON Methods ```JSON.stringify()```, ```JSON.parse()```
- JSON Placeholder 

### JSON Structure
JSON (JavaScript Object Notation) - это текстовый формат представления данных в нотации объекта JavaScript.

Более просто представить себе JSON можно как контейнер, состоящий из элементов. Каждый элемент в таком контейнере - это некоторая структурная единица, состоящая из ключа и значения.

```
"ключ" : значение
```

Ключ отделяется от значения с помощью знака двоеточия (:). При этом **ключ в объекте JSON обязательно должен быть заключен в двойные кавычки**. Это первая особенность JSON, которая его отличает от объекта JavaScript. Т.к. в объекте JavaScript ключ (свойство объекта) не обязательно должен быть заключён в двойные кавычки.

Например, структура объекта, которая является валидной с точки зрения JavaScript и не валидной с точки зрения JSON:

```js
var person = {
  name : "Иван";
} // объект JavaScript
```




### JSON Methods

```JSON.stringify()```

 ```JSON.parse()```


### JSON Placeholder
```https://jsonplaceholder.typicode.com/```

```js
var options = {

	width: 1356, 
	height: 960, 
	background: '#fff',
	font: {
		size: 16, 
		color: 'blue', 
	}
}

//Преобразовали объект в JSON формат
serverSide = JSON.stringify(options); 

//Обратно получили из JSON формата объект
clientSide = JSON.parse(serverSide); 
```