* Asynchronous requests AJAX
  - Method ```GET```
  - Method ```POST```
* [Response Properties](https://github.com/uniqcle/JavaScript/wiki/Ajax-JavaScript#response-properties) ```status```, ```statusText```, ```response```, ```responseType```, ```timeout```, ```readyState```

* FormData

Ajax - способ загрузки данных в определенную часть страницы без ее полного обновления. 
Данные часто передаются в формате JSON (JavaScript Object Notation).
 
### Asynchronous requests

1. **Создаем объект** класса ```XMLHttpRequest``` (экземпляр запроса)

```var xhr = new XMLHttpRequest(); // у конструктора нет аргументов```

2. **Подготавливаем его** 

```xhr.open(method, URL, [async, user, password])```

Этот метод обычно вызывается сразу после new XMLHttpRequest. В него передаются основные параметры:

- ```method``` – HTTP-метод. Обычно это ```"GET"``` или ```"POST"```.
- ```URL``` – URL, куда отправляется запрос: строка, может быть и объект URL.
- ```async``` – ```true```, если указать ```false```, тогда запрос будет выполнен синхронно.
- ```user```, ```password``` – логин и пароль для базовой HTTP-авторизации (если требуется).

```open```, вопреки своему названию, не открывает соединение. Он лишь конфигурирует запрос. 

3. **Посылаем запрос** 

```xhr.send([body])```

Этот метод устанавливает соединение и отсылает запрос к серверу. Необязательный параметр ```body``` содержит тело запроса.

Некоторые типы запросов, такие как ```GET```, не имеют тела. А некоторые, как, например, ```POST```, используют ```body```, чтобы отправлять данные на сервер. 

4. **Слушаем события** на ```xhr```, чтобы получить ответ.

Три наиболее используемых события:

- ```load``` – происходит, когда получен какой-либо ответ, включая ответы с HTTP-ошибкой, например 404.
- ```error``` – когда запрос не может быть выполнен, например, нет соединения или невалидный URL.
- ```progress``` – происходит периодически во время загрузки ответа, сообщает о прогрессе. 
```js
xhr.onload = function() {  // Когда ответ загрузился
  alert(`Загружено: ${xhr.status} ${xhr.response}`);
};

xhr.onerror = function() { // происходит, только когда запрос совсем не получилось выполнить
  alert(`Ошибка соединения`);
};

xhr.onprogress = function(event) { // запускается периодически
  // event.loaded - количество загруженных байт
  // event.lengthComputable = равно true, если сервер присылает заголовок Content-Length
  // event.total - количество байт всего (только если lengthComputable равно true)
  alert(`Загружено ${event.loaded} из ${event.total}`);
};
```
Получив и обработав ответ сервера, браузер генерирует событие ```onload```, в результате чего срабатывает ф-ия (в данном случае анонимная).

Ф-ия проверяет свойство объекта ```status```, чтобы убедиться в корректности ответа. 
```js
xhr.onload = function(){
if(xhr.status === 200) {
//code to process the results from the server
}
}
```

<details> 
<summary> Пример кода Ajax </summary> 

```js
// 1. Создаём новый XMLHttpRequest-объект
let xhr = new XMLHttpRequest();

// 2. Настраиваем его: GET-запрос по URL /article/.../load
xhr.open('GET', '/article/xmlhttprequest/example/load');

// 3. Отсылаем запрос
xhr.send();

// 4. Этот код сработает после того, как мы получим ответ сервера
xhr.onload = function() {
  if (xhr.status != 200) { // анализируем HTTP-статус ответа, если статус не 200, то произошла ошибка
    alert(`Ошибка ${xhr.status}: ${xhr.statusText}`); // Например, 404: Not Found
  } else { // если всё прошло гладко, выводим результат
    alert(`Готово, получили ${xhr.response.length} байт`); // response -- это ответ сервера
  }
};

xhr.onprogress = function(event) {
  if (event.lengthComputable) {
    alert(`Получено ${event.loaded} из ${event.total} байт`);
  } else {
    alert(`Получено ${event.loaded} байт`); // если в ответе нет заголовка Content-Length
  }

};

xhr.onerror = function() {
  alert("Запрос не удался");
};
```
</details>



### Synchronous
Если в методе ```open``` третий параметр ```async``` установлен на ```false```, запрос выполняется синхронно.

Другими словами, выполнение JavaScript останавливается на ```send()``` и возобновляется после получения ответа. 