```js
const inputRub = document.querySelector('#rub'),
    inputUsd = document.querySelector('#usd');

inputRub.addEventListener('input', () => {
    const request = new XMLHttpRequest();   //экземпляр запроса. Нет аргументов

    // xhr.open(method, URL, [async, user, password])
    request.open('GET', 'http://localhost:8000/current');  // собирает настройки для запроса
    request.setRequestHeader('Content-type', 'application/json; charset=utf-8');
    request.send() // отправляем запрос. 

    request.addEventListener('load', () => {
        if (request.status === 200) {
            const data = JSON.parse(request.response)
            inputUsd.value = (+inputRub.value / data.usd).toFixed(2)
        } else {
            inputUsd.value = 'Что-то пошло не так...'
        }
    })

    /*
    // или такой вариант
    request.addEventListener('readystatechange', () => {
        if (request.readyState === 4 && request.status == 200) {

            const data = JSON.parse(request.response)
            inputUsd.value = (+inputRub.value / data.usd).toFixed(2)
        } else {
            inputUsd.value = 'Что-то пошло не так...'
        }
    })
    */
})
```

> свойства ответа

```
  status - статус запроса (200, 404, 503)
   statusText - текст. описание ответа от сервера (OK, Not Found)
   repsonse - данные от сервера
   readyState - текущ. состояние запроса (0 - UNSET, 1 - OPENED, 3 - LOADING, 4 - DONE)
```

> события запроса

```
   readystatechange - отслеживает статус готовности нашего запроса в данный момент. 
   load - когда запрос полностью загрузился
```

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
if ((xhr.readyState==4) && (xhr.status==200)) {
...
```

### 5. **Посылаем запрос** 

```xhr.send([body])```

Если используем для отправки запроса метод ```GET```, то передавать данные в параметр данного метода не надо. Они передаются в составе URL.

Если используем для отправки запроса метод ```POST```, то данные необходимо передать в качестве параметра методу ```send()```. Кроме этого, перед вызовом данного метода необходимо установить заголовок ```Content-Type```, чтобы сервер знал в какой кодировке пришёл к нему запрос и смог его расшифровать.

### Method ```GET```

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
На сервере (с помощью php):

- Получим данные. Если данные посланы через метод ```GET```, то из глобального массива ```$_GET['имя']```. А если данные переданы с помощью метода ```POST```, то из глобального массива ```$_POST['имя']```.
- Используя эти данные, выполним некоторые действия на сервере. В результате которых получим некоторый ответ. Выведем его с помощью ```echo```.

```php
<?php
$output = 'Здравствуйте, пользователь! ';
if ($_SERVER['REMOTE_ADDR']) {
  $output .= 'Ваш IP адрес: '. $_SERVER['REMOTE_ADDR'];
}
else {
 $output .= 'Ваш IP адрес неизвестен.';
}
echo $output;
```
### Method ```POST```

Изменим вышеприведённый пример. Теперь AJAX запрос к серверу будет выполняться после нажатию на кнопку. Он будет получать имя, которое ввёл пользователь в элемент ```input``` и отправлять его посредством метода ```POST``` на сервер. После получения ответа с сервера, заменим им содержимое элемента ```div``` на странице.
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <title>Пример работы AJAX</title>
</head>
<body>
  <h1>Пример работы AJAX</h1>

  <div id="welcome">
    <label for="name">Имя:</label>
    <input type="text" id="name" placeholder="Например, Иван">
    <button id="send">Отправить</button>
  </div>

<script>
//после загрузки DOM-дерева страницы
document.addEventListener("DOMContentLoaded",function() {
  //получить кнопку
  var mybutton = document.getElementById('send');
  //подписаться на событие click по кнопке и назначить обработчик, который будет выполнять действия, указанные в безымянной функции
  mybutton.addEventListener("click", function(){
    //1. Сбор данных, необходимых для выполнения запроса на сервере
    var name = document.getElementById('name').value;
    //Подготовка данных для отправки на сервер
    //т.е. кодирование с помощью метода encodeURIComponent
    name = 'nameUser=' + encodeURIComponent(name);
    // 2. Создание переменной request
    var request = new XMLHttpRequest();
    // 3. Настройка запроса
    request.open('POST','processing.php',true);
    // 4. Подписка на событие onreadystatechange и обработка его с помощью анонимной функции
    request.addEventListener('readystatechange', function() {
      //если запрос пришёл и статус запроса 200 (OK)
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
    // Устанавливаем заголовок Content-Type(обязательно для метода POST). Он предназначен для указания кодировки, с помощью которой зашифрован запрос. Это необходимо для того, чтобы сервер знал как его раскодировать.
    request.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded')
    // 5. Отправка запроса на сервер. В качестве параметра указываем данные, которые необходимо передать (необходимо для POST)
    request.send(name);
  });
});
</script>

</body>
</html>
```
php
```php
<?php
// создадим переменную для формирования ответа
$output ='';
// если в массиве пост есть ключ nameUser, то
if (isset($_POST['nameUser'])) {
  // в переменную name помещаем переданное с помощью запроса имя
  $name = $_POST['nameUser'];
  // добавляем в переменную output строку приветствия с именем
  $output .= 'Здравствуйте, '.$name.'! ';
  // добавляем в переменную output IP-адрес пользователя
  if ($_SERVER['REMOTE_ADDR']) {
    $output .= 'Ваш IP адрес: '. $_SERVER['REMOTE_ADDR'];
  }
  else {
   $output .= 'Ваш IP адрес неизвестен.';
  }
  // выводим ответ
  echo $output;
}
```

### Response Properties

После ответа сервера мы можем получить результат запроса в следующих свойствах ```xhr```:

#### ```status```
Код состояния HTTP (число): 

- ```200``` сервер ответил и все прошло удачно
 
- ```404``` страница не найдена
 
- ```304``` данные не изменились

- ```500``` Внутренняя ошибка сервера

- может быть ```0``` в случае, если ошибка не связана с HTTP.

#### ```statusText```

Сообщение о состоянии ответа HTTP (строка): обычно ```OK``` для ```200```, ```Not Found``` для ```404```, ```Forbidden``` для ```403```, и так далее.

#### ```response```

Тело ответа сервера (в старом коде **может встречаться** как ```responseText```) 

#### ```responseXML```

```js
var response = xhr.responseXML;     
```

#### ```timeout```

Таймаут (промежуток времени, который мы готовы ждать ответ) ```xhr.timeout = 10000; // таймаут указывается в миллисекундах, т.е. 10 секунд```

Если запрос не успевает выполниться в установленное время, то он прерывается, и происходит событие ```timeout```.

#### ```readyState```
У ```XMLHttpRequest``` есть состояния, которые меняются по мере выполнения запроса. 
```
UNSENT = 0; // исходное состояние
OPENED = 1; // вызван метод open
HEADERS_RECEIVED = 2; // получены заголовки ответа
LOADING = 3; // ответ в процессе передачи (данные частично получены)
DONE = 4; // запрос завершён
```
Состояния объекта ```XMLHttpRequest``` меняются в таком порядке: ```0 → 1 → 2 → 3 → … → 3 → 4```. Состояние ```3``` повторяется каждый раз, когда получена часть данных.
```js
  if (xhr.readyState == 3) {
    // загрузка
  }
  if (xhr.readyState == 4) {
    // запрос завершён
  }
```


## Examples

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

<details> 
<summary> С использованием атрибута событий onclick при нажатии на кнопку вызываем функцию getPhone </summary> 

```html
<!DOCTYPE html>
<html>
	<head>
		<title>Использование JavaScript методов open() и send() объекта XMLHttpRequest</title>
	</head>
	<body>
		<button onclick = "getPhone()">Запросить телефон</button> <!-- добавляем атрибут событий onclick -->
		<div id = "demo"></div>
		<script>
	function getPhone() {
	  let xhr = new XMLHttpRequest(); // инициализируем переменную новым объектом XMLHttpRequest
	  xhr.open("GET", "user.json"); // определяем параметры для запроса 
	  xhr.send(); // отправляем запрос на сервер

	  xhr.onreadystatechange = function() {
	    // проверяем состояние запроса и числовой код состояния HTTP ответа
	    if (this.readyState == 4 && this.status == 200) {
	      const data = JSON.parse(this.responseText); // анализируем строку в формате JSON и инициализируем переменную значением, полученным в ходе анализа
	      document.getElementById("demo").innerHTML = "Телефон пользователя: " + data.phone; // находим элемент по id и изменяем его содержимое значением ключа объекта, содержащегося в переменной
	    }
	  }; 
	}
		</script>
	</body>
</html>
```
</details>

<details> 
<summary> Загрузка JSON с помощью Ajax </summary> 

```html
<!DOCTYPE html>
<html>
  <head>
  <meta charset="UTF-8">    <meta charset="UTF-8">
    <title>JavaScript и jQuery - Глава 8</title>
    <link rel="stylesheet" href="css/c08.css" />
  </head>
  <body>

    <header><h1>МОЗГОВОЙ ШТУРМ1</h1></header>
    <h2>Штурм произойдет в городах1:</h2>
    <section id="content"></section>

    <script src="js/data-json.js"></script>

  </body>
</html>
```

```js
var xhr = new XMLHttpRequest();                 // Создаем объект XMLHttpRequest

xhr.onload = function() {                       // Если состояние сервера подходящее
  // Следующая условная проверка не работает в автономном режиме - только на сервере
  //if(xhr.status === 200) {                      // Если от сервера получен статус OK
    responseObject = JSON.parse(xhr.responseText);

    // ФОРМИРУЕМ СТРОКУ С НОВЫМ КОНТЕНТОМ (можно было бы также использовать работу с деревом DOM)
    var newContent = '';
    for (var i = 0; i < responseObject.events.length; i++) { // Перебираем объекты
      newContent += '<div class="event">';
      newContent += '<img src="' + responseObject.events[i].map + '" ';
      newContent += 'alt="' + responseObject.events[i].location + '" />';
      newContent += '<p><b>' + responseObject.events[i].location + '</b><br>';
      newContent += responseObject.events[i].date + '</p>';
      newContent += '</div>';
    }

    // Обновляем страницу с новым контентом
    document.getElementById('content').innerHTML = newContent;

  //}
};

xhr.open('GET', 'data/data.json', true);        // Подготавливаем запрос
xhr.send(null);                                 // Отправляем запрос
```

```json
{
  "events": [
    {
      "location": "Москва, Россия",
      "date": "1 июля",
      "map": "img/map-ca.png"
    },
    {
      "location": "Пекин, Китай",
      "date": "15 июля",
      "map": "img/map-tx.png"
    },
    {
      "location": "Анкара, Турция",
      "date": "30 июля",
      "map": "img/map-ny.png"
    }
  ]
}
```

</details>

<details> 
<summary> Загрузка XML с помощью Ajax </summary> 

```html
<!DOCTYPE html>
<html>
  <head>
  <meta charset="UTF-8">    <meta charset="UTF-8">
    <title>JavaScript и jQuery - Глава 8</title>
    <link rel="stylesheet" href="css/c08.css" />
  </head>
  <body>

    <header><h1>МОЗГОВОЙ ШТУРМ</h1></header>
    <h2>Штурм произойдет в городах:</h2>
    <section id="content"></section>

    <script src="js/data-xml.js"></script>

  </body>
</html>
```

```js
// ПРИМЕЧАНИЕ: Если вы запустите сценарий в автономном режиме,
// статус сервера не будет присвоен и пример выполнен не будет.
// Закомментируйте строки 9 и 35, если вы работаете в автономном режиме

var xhr = new XMLHttpRequest();        // Создаем объект XMLHttpRequest

xhr.onload = function() {              // Когда ответ загрузился
 // Следующая условная проверка не работает в автономном режиме - только на сервере
 // if (xhr.status === 200) {             // Если от сервера получен статус OK

  // ЭТА ЧАСТЬ ОТЛИЧАЕТСЯ, ПОСКОЛЬКУ ОНА ОБРАБАТЫВАЕТ XML, А НЕ HTML
  var response = xhr.responseXML;                      // Получаем XML с сервера
  var events = response.getElementsByTagName('event'); // Находим узлы event

  for (var i = 0; i < events.length; i++) {            // Перебираем их в цикле
    var container, image, location, city, newline;      // Объявляем переменные
    container = document.createElement('div');          // Создаем контейнер div
    container.className = 'event';                      // Добавляем атрибут class

    image = document.createElement('img');              // Добавляем изображения карты
    image.setAttribute('src', getNodeValue(events[i], 'map'));
    container.appendChild(image);

    location = document.createElement('p');             // Добавляем данные о местоположении
    city = document.createElement('b');
    newline = document.createElement('br');
    city.appendChild(document.createTextNode(getNodeValue(events[i], 'location')));
    location.appendChild(newline);
    location.insertBefore(city, newline);
    location.appendChild(document.createTextNode(getNodeValue(events[i], 'date')));
    container.appendChild(location);

    document.getElementById('content').appendChild(container);
  }
// }

  function getNodeValue(obj, tag) {                   // Получаем содержимое из XML
    return obj.getElementsByTagName(tag)[0].firstChild.nodeValue;
  }

 // ПОСЛЕДНЯЯ ЧАСТЬ ОСТАЕТСЯ ТАКОЙ ЖЕ, КАК И В ПРИМЕРЕ С HTML, НО ТЕПЕРЬ ЗАПРАШИВАЕТСЯ XML-ФАЙЛ
};

xhr.open('GET', 'data/data.xml', true);             // Подготавливаем запрос
xhr.send(null);                                     // Отправляем запрос
```

```xml
<?xml version="1.0" encoding="utf-8" ?>
<events>
  <event>
    <location>Москва, Россия</location>
    <date>1 июля</date>
    <map>img/map-ca.png</map>
  </event>
  <event>
    <location>Пекин, Китай</location>
    <date>15 июля</date>
    <map>img/map-tx.png</map>
  </event>
  <event>
    <location>Анкара, Турция</location>
    <date>30 июля</date>
    <map>img/map-ny.png</map>
  </event>
</events>
```

</details>