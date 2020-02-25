* Sequence of actions
* Method ```GET```
* Method ```POST```
 
Ajax - способ загрузки данных в определенную часть страницы без ее полного обновления. 
Данные часто передаются в формате JSON (JavaScript Object Notation).
 
## Sequence of actions

### 1. **Подготовим данные**, необходимые для выполнения запроса на сервере. 

Если для выполнения запроса на сервере данные никакие не нужны, то данный этап можно пропустить.

### 2. **Создаем объект** класса ```XMLHttpRequest``` (экземпляр запроса)

```var xhr = new XMLHttpRequest(); // у конструктора нет аргументов```

### 3. **Настроим запрос** с помощью метода ```open()```

```xhr.open(method, URL, [async, user, password])```

Этот метод обычно вызывается сразу после new XMLHttpRequest. В него передаются основные параметры:

- ```method``` – HTTP-метод. Обычно это ```"GET"``` или ```"POST"```.
- ```URL``` – URL, куда отправляется запрос: строка, может быть и объект URL.
- ```async``` - тип запроса: синхронный (false) или асинхронный (true)
- ```user```, ```password``` – логин и пароль для базовой HTTP-авторизации (если требуется).

```open```, вопреки своему названию, не открывает соединение. Он лишь конфигурирует запрос. 

### 4. **Подпишемся на событие** ```onreadystatechange``` объекта ```xhr``` 
и укажем обработчик в виде анонимной или именованной функции. После этого создадим код внутри этой функции, который будет проверять **состояние ответа**, и выполнять определённые действия на странице. Ответ, который приходит с сервера, всегда находится в свойстве ```responseText```.

```js
xhr.addEventListener('readystatechange', function() {
...
```

<details> 
<summary> Слушаем события на xhr c помощью события on </summary> 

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
 
</details>

Дополнительно с проверкой значения свойства ```readyState``` числу ```4```, можно проверять и значение свойства ```status```. Данное свойство определяет статус запроса. Если оно равно ```200```, то всё ```OK```. А иначе произошла ошибка (например, ```404``` – URL не найден).
```js
if ((request.readyState==4) && (request.status==200)) {
...
```

### 5. **Посылаем запрос** 

```xhr.send([body])```

Если используем для отправки запроса метод ```GET```, то передавать данные в параметр данного метода не надо. Они передаются в составе URL.

Если используем для отправки запроса метод ```POST```, то данные необходимо передать в качестве параметра методу ```send()```. Кроме этого, перед вызовом данного метода необходимо установить заголовок ```Content-Type```, чтобы сервер знал в какой кодировке пришёл к нему запрос и смог его расшифровать.

```index.html```
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <title>Пример работы AJAX</title>
</head>
<body>
  <h1>Пример работы AJAX</h1>

  <div id="welcome"></div>

<script>
window.addEventListener("load",function() {
// 2. Создание переменной request
var request = new XMLHttpRequest();
// 3. Настройка запроса
request.open('GET','processing.php',true);
// 4. Подписка на событие onreadystatechange и обработка его с помощью анонимной функции
request.addEventListener('readystatechange', function() {
  // если состояния запроса 4 и статус запроса 200 (OK)
  if ((request.readyState==4) && (request.status==200)) {
    // например, выведем объект XHR в консоль браузера
    console.log(request);
    // и ответ (текст), пришедший с сервера в окне alert
    console.log(request.responseText);
    // получить элемент c id = welcome
    var welcome = document.getElementById('welcome');
    // заменить содержимое элемента ответом, пришедшим с сервера
    welcome.innerHTML = request.responseText;
  }
}); 
// 5. Отправка запроса на сервер
request.send();
});
</script>

</body>
</html>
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


