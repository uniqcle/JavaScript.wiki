- Methods of FormData Object

Назначение объекта FormData
Объект FormData предназначен для кодирования данных, которые необходимо отправить на сервер посредством технологии AJAX (XMLHttpRequest).

Для кодирования данных метод ```FormData``` использует формат ```"multipart/form-data"```. Это означает то, что он позволяет подготовить для отправки по AJAX не только текстовые данные, но и файлы (```input type= "file"```).

## Methods of FormData Object

Работа с объектом FormData начинается с его создания:
```js
// создание объекта FormData
var formData = new FormData();
```

