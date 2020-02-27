- [JSON Structure](https://github.com/uniqcle/JavaScript/wiki/JSON#json-structure)
- [JSON Methods](https://github.com/uniqcle/JavaScript/wiki/JSON#json-methods) ```JSON.parse()```, ```JSON.stringify()``` 
- JSONP
 

## JSON Structure

```JSON Placeholder```   ```https://jsonplaceholder.typicode.com/```

JSON (JavaScript Object Notation) - это текстовый формат представления данных в нотации объекта JavaScript.

Более просто представить себе JSON можно как контейнер, состоящий из элементов. Каждый элемент в таком контейнере - это некоторая структурная единица, состоящая из ключа и значения.

```
"ключ" : значение
```

Ключ отделяется от значения с помощью знака двоеточия (:). При этом **ключ в объекте JSON обязательно должен быть заключен в двойные кавычки**. Это первая особенность JSON, которая его отличает от объекта JavaScript. Т.к. в объекте JavaScript ключ (свойство объекта) не обязательно должен быть заключён в двойные кавычки.
```js
{
   "id": 500,
   "single": false,
   "firstName": "Иван",
   "lastName": "Иванов",
   "address": {
       "streetAddress": "Садовая ул., д.1, кв.1",
       "city": "Санкт-Петербург",
       "postalCode": 100000
   },
   "phoneNumbers": [
       88000001111,
       88000001112
   ]
}
```

Например, структура объекта, которая является валидной с точки зрения JavaScript и не валидной с точки зрения JSON:

```js
var person = {
  name : "Иван";
} // объект JavaScript
```

Второе ограничение в JSON, т.к. **объект JavaScript может содержать любой тип данных, включая функцию.**

```js
var person = {
  "name" : "Иван";
  "setName": function() {
    console.log(this.name);
  }
} // объект JavaScript
```

## JSON Methods
В отличие от объекта JavaScript JSON представляет собой строку.

```js
// например переменная personData, содержит строку, которая представляет из себя JSON
var personData = '{"name":"Иван","age":37,"mother":{"name":"Ольга","age":58},"children":["Маша","Игорь","Таня"],"married": true,"dog": null}';
```

Работа с JSON обычно ведётся в двух направлениях:

- Парсинг - это перевод строки, содержащей JSON, в объект JavaScript.
- Конвертирование объекта JavaScript в строку JSON. 

####  ```JSON.parse()```

```js
// переменная person - это объект JavaScript, который получен путём парсинга строки JSON
var person = JSON.parse(personData);
```
Работа с данными JSON после парсинга осуществляется как с объектом JavaScript.

#### ```JSON.stringify()```

Перевод объекта JavaScript в строку JSON осуществляется с помощью метода ```JSON.stringify()```

```js
var personString = JSON.strigify(person);
```

## JSONP
JSONP означает "JSON with padding" (JSON с набивкой) и является дополнением к формату JSON.

Запрос данных с сервера, находящегося в другом домене, может вызвать определенные проблемы из-за политики ограничения домена.

Запрос же внешних скриптов с сервера, находящегося в другом домене, не вызывает таких проблем.

JSONP пользуется этим преимущество, запрашивая файлы при помощи тега <script> вместо объекта XMLHttpRequest.

для нормальных браузеров придумали и используют CORS (Cross-origin resource sharing), который стандартизирован, хорошо и няшно работает и легко прикручивается к проекту. Но если у вас заявлена поддержка IE9 или более старых версий, то там все это работать не будет и приходится опять ваять кастыли с jsonp.