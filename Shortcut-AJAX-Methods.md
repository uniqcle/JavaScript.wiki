- [Ajax Request](https://github.com/uniqcle/JavaScript/wiki/Shortcut-AJAX-Methods#ajax-request) ```.load()```, ```$.get()```, ```$.post()```, ```$.getJSON()```, ```$.getScript()``` 
- [```jqXHR``` Props](https://github.com/uniqcle/JavaScript/wiki/Shortcut-AJAX-Methods#jqxhr-props) ```responseText```, ```responseXML```, ```status```, ```statusText```
- [```jqXHR``` Methods](https://github.com/uniqcle/JavaScript/wiki/Shortcut-AJAX-Methods#jqxhr-methods) ```.done()```, ```.fail()```, ```.always()```, ```.abort()```

## Ajax Request

### ```.load()```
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

#### Загрузка фрагмента страницы
Метод ```.load()```, в отличии от функции ```$.get()```, позволяет определить часть удаленного документа, который должен быть вставлен. Это достигается с помощью специального синтаксиса, используемого в параметре url:
```$( selector ).load( "url selector" );```
```js
// в элемент с id="content" будет вставлен HTML с указанной страницы,
// но не весь, а только выбранный по указанному селектору id="wrapper"
$("#content").load("../code/html.example.html #intro");
```
По окончании загрузки мы можем вызвать произвольную функцию для обработки подгружаемого HTML. Вот только данная функция сработает лишь после того, как контент будет добавлен в целевой элемент

```js
$(document).ready(function(){               
    $('#example-1').click(function(){       
        // обрабатываем полученные данные
        $("#content").load("../code/html.example.html #intro", function(data) {
        alert("Мы загрузили HTML длиной в " + data.length + " символов");
});              
    }) 
}); 
```
Если вам надо передать на сервер какие-либо данные
```js
// передаём данные на сервер вторым параметром
// вот только сервер наш их никак не обрабатывает
// но вы можете увидеть данные в консоли, в отправленных запросах
$("#content").load("../code/html.example.html #intro", {id: 42});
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

### ```$.get()```
Предназначена для загрузки данных с сервера посредством HTTP GET запроса.

```js
$.get(url [,data] [,success] [,dataType]);
// назначение параметров url и data аналогичны тем, которые приведены в описании функции load
// success - функция обратного вызова
// Выполнится в случае успешного завершения запроса: function(data, textStatus, xhr):
    // data - ответ сервера
    // textStatus - статус ответа
    // xhr - XMLHTTPRequest объект
// dataType - принудительно указать тип данных, который должен прийти с сервера.
 
// 2 способ передачи параметров функции get (в формате объекта)
$.get({settings}); // аналогично $.ajax({});
```

```js
// Первая переменная определяет свойства футболок
var vote = '<div id="vote"><div class="third"><a href="http://example.org?tshirt=gray"><img src="img/t-gray.png" id="gray" alt="серого цвета" /></a></div><div class="third"><a href="http://example.org?tshirt=yellow" id="yellow"><img src="img/t-yellow.png" id="yellow" alt="желтого цвета" /></a></div><div class="third"><a href="http://example.org?tshirt=green"><img src="img/t-green.png" id="green" alt="зеленого цвета" /></a></div></div>';
$('#selector').append(vote);

$('#selector a').on('click', function(e){
	e.preventDefault();

	var queryString = 'vote=' + $(e.target).attr('id');

	$.get('data/votes.php', queryString, function(data){
		$('#selector').html(data);
	});
});
```

<details> 
<summary> Пример использования jQuery функции $.get() </summary> 

```html
<!DOCTYPE html>
<html>
	<head>
		<title>Пример использования jQuery функции $.get()</title>
		<script src = "https://ajax.googleapis.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>
		<script>
	$( document ).ready(function(){
	  $( "form" ).submit(function(){
	    event.preventDefault(); // отменяем действие события по умолчанию
	    var formData = $( this ).serialize(); // создаем переменную, которая содержит закодированный набор элементов формы в виде строки

	    $.get( "user2.php", formData, function( data ) { //  передаем и загружаем данные с сервера с помощью HTTP запроса методом GET
	      $( "div" ).html( data ); // вставляем в элемент <div> данные, полученные от сервера
	    })
	  });
	});
		</script>
	</head>
	<body>
		<form> <!-- метод GET по умолчанию -->
			<input type = "text" placeholder = "Имя" name = "firstName" required> <!-- поле обязательно к заполнению -->
			<input type = "text" placeholder = "Фамилия" name = "lastName" required> <!-- поле обязательно к заполнению -->
			<input type = "submit" value = "Добавить">
		</form>
		<div></div>
	</body>
</html>
```

```php
<?php
  $firstName = $_GET['firstName']; // создаем переменную firstName, которая содержит переданные скрипту через HTTP метод GET данные (с ключом firstName)
  $lastName = $_GET['lastName']; // создаем переменную lastName, которая содержит переданные скрипту через HTTP метод GET данные (с ключом lastName)
  echo "Пользователь ".$firstName." ".$lastName." добавлен"; // выводим текстовое содержимое (значение выше созданных переменных)
?>
```

</details>

<details> 
<summary> Загрузить JSON файл и выведем из него некоторую информацию </summary> 

```html
<!DOCTYPE html>
<html>
	<head>
		<title>Пример использования функции $.get (загрузка JSON файла)</title>
		<script src = "https://ajax.googleapis.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>
		<script>
	$( document ).ready(function(){
	    $.get( "test.json", function( data ) { //  загружаем данные с сервера с помощью HTTP запроса методом GET
	      $( "div" ).html( data.firstName + " " + data.age ); // вставляем в элемент <div> данные, полученные от сервера
	    })
	  });
	});
		</script>
	</head>
	<body>
		<div></div>
	</body>
</html>
```

```js
{
	"firstName": "Борис",
	"lastName": "Бритва",
	"age": 25,
	"phone": 88005553535
}
```

</details>

<details> 
<summary> Получение каждые 5 секунд нового изображения (URL) из определённой директории на сервере </summary> 

```html
<!-- Элемент, в который будем выводить картинку -->
<div id="random-image"></div>
...
<!-- После подключения библиотеки jQuery -->
<script>
// после загрузки
$(function(){
  // создадим функцию, которая будет выполнять AJAX-запрос на сервер
  var showRandomImage = function(){
    // контент функции
    $.get({
      url: 'random-image.php', // URL-запроса
      success: function(data) { // при успешном ответе 
        // если в элементе с id="random-image" нет элемента img
        if ($('#random-image').find('img').length===0) {
          // то добавим его и установим ему в качестве src полученное с сервера значения
          $('#random-image').append('<img src="' + data + '" style="max-width: 300px">');
        } else {
          // если элемент img есть, то просто ему установим значение src
          $('#random-image img').attr('src', data);        
        }
      };
    });
  };
  // выполним функцию 
  showRandomImage();
  // будем выполнять функцию каждые 5 секунд
  window.setInterval(showRandomImage,5000); 
});
</script>
```

```php
<?php
// находим изображения с расширением jpeg и png, расположенные в каталоге images относительно текущего пути
$images = glob(dirname(__FILE__).'/images/*.{jpeg,png}', GLOB_BRACE);
// получаем найденное количество файлов
$totalImg = count($images);
// возвращаем случайное число (изображение)
$randomImage = rand(0, $totalImg-1);
// получаем случайное изображение (URL)
$image = $images[$randomImage];
// заменяем обратный слэш на обычный
$imageUrl = str_replace('\\','/',$image); 
// удаляем из пути корневую директорию документа
$imageUrl = str_replace($_SERVER['DOCUMENT_ROOT'], '', $imageUrl);
// возвращаем URL картинки
echo $imageUrl;
// завершаем работу
exit();
```

</details>

<details> 
<summary> Загружаем данные с сервера и размещаем, возвращенный HTML </summary> 

```html
<!-- Элемент, в который будем загружать данные -->
<div id="contents"></div>
<!-- Кнопка для подгрузки данных в блок -->
<button class="load-ajax-content" data-content="content1">Ещё загрузить</button>
...
<!-- После подключения библиотеки jQuery -->
<script>
    // после загрузки
    $(function () {
        // количество элементов для загрузки
        var count = 2;
        // начальное смещение
        var offset = 0;
        // выполним AJAX-запрос на сервер, используя метод GET
        //   contents.php - URL запроса
        //   count и offset - данные, отправляемые на сервер 
        //   метод done - для обработки успешного ответа от сервера
        var getContents = function () {
            $.get({
                url: 'contents.php',
                data: {'count': count, 'offset': offset}
            })
                .done(function (data) { // при успешном ответе
                    if (data) {
                        var output = ''; // результат, который добавим в элемент
                        offset += count; // увеличиваем смещение
                        // если у объекта data есть свойство btn-more, то скрываем кнопку
                        if (data.hasOwnProperty('btn-more')) {
                            $('.load-ajax-content').hide();
                        }
                        // обрабатываем полученные данные
                        if (data.hasOwnProperty('result')) {
                            for (var content in data['result']) {
                                output += '<h2>' + data['result'][content]['pagetitle'] + '</h2>';
                                console.log(content);
                                output += '<p>' + data['result'][content]['introtext'] + '</p>';
                            }
                        }
                        // вставляем результат в элемент с id="contents"
                        $('#contents').append(output);
                    }
                });
        };
        // получаем первую порцию данных и вставляем их в страницу
        getContents();
        // добавляем контент на страницу при нажатии на кнопку "Ещё загрузить" 
        $('.load-ajax-content').click(function () {
            getContents();
        });
    });
</script>
```

```php
<?php
 
// набор данных
$contents = array(
  array(
    'pagetitle' => 'Заголовок_1',
    'introtext' => 'Описание_1...'
  ),
  array(
    'pagetitle' => 'Заголовок_2',
    'introtext' => 'Описание_2...'
  ),
  array(
    'pagetitle' => 'Заголовок_3',
    'introtext' => 'Описание_3...'
  ),  
  array(
    'pagetitle' => 'Заголовок_4',
    'introtext' => 'Описание_4...'
  ),  
  array(
    'pagetitle' => 'Заголовок_5',
    'introtext' => 'Описание_5...'
  ),  
  array(
    'pagetitle' => 'Заголовок_6',
    'introtext' => 'Описание_6...'
  ),    
);
 
// получаем значение ключа count из GET массива (+очищающий фильтр)
$count = filter_var($_GET['count'],FILTER_SANITIZE_NUMBER_INT);
// получаем значение ключа offset из GET массива (+очищающий фильтр)
$offset = filter_var($_GET['offset'],FILTER_SANITIZE_NUMBER_INT);
 
// добавляем порцию данных, соответствующую ключам, в переменную output
$output =  array('result' => array_slice($contents, $offset, $count));
 
// дополнительно добавляем в массив $output ключ btn-more, если больше нет данных 
if (($offset+$count)>=count($contents)) {
    $output['btn-more'] = 'hide';
}
 
// устанавливаем заголовок
header('Content-Type: application/json');
// кодируем массив $output в формате JSON
echo json_encode($output);
// завершаем работу скрипта
exit();
```

</details>

### ```$.post()```
Позволяет загрузить данные с сервера с помощью HTTP запроса методом ```POST```. 
```js
$.post(url [,data] [,success] [,dataType]);
// назначение параметров url, data, success, dataType аналогичны тем, которые приведены в описании функции get
 
// 2 способ передачи параметров функции post (в формате объекта)
$.post({settings});
```

<details> 
<summary> Отправка форм. Регистрация </summary> 

```html
<!DOCTYPE html>
<html>
  <head>
  <meta charset="UTF-8">
  <title>JavaScript и jQuery - Глава 8</title>
    <link rel="stylesheet" href="css/c08.css" />
  </head>
  <body>

    <header>
      <h1>МОЗГОВОЙ ШТУРМ</h1>
    </header>

    <section id="content">
      <div class="half">
        <img src="img/register-circuitboard.jpg" alt="печатная плата" />
      </div>
      <div class="half">
        <form id="register" action="http://xanadu.myjino.ru/example/php/register.php" method="post">
          <h2>Регистрация</h2>
          <label for="name">Логин</label><input type="text" id="name" name="name" />
          <label for="pwd">Пароль</label><input type="password" id="pwd" name="pwd" />
          <label for="email">E-mail</label><input type="email" id="email" name="email" />
          <input type="submit" value="Регистрация" />
        </form>
      </div>
    </section>

    <script src="js/jquery-1.11.0.min.js"></script>
    <script>
    $('#register').on('submit', function(e){
      e.preventDefault();

      var formData = $('#register').serialize();

      $.post('data/register.php', formData, function(data){
        $('#register').html(data);

      }); 
    });
    </script>

  </body>
</html>
```

```php
<?php 
	echo "Спасибо за регистрацию, " . $_POST["name"] . "!<br />";
	echo "Электронное письмо с ссылкой для подтверждения регистрации выслано по адресу " . $_POST["email"] . ".";
?>
```

</details>

<details> 
<summary> Пользователю предложим угадать наш цвет. </summary> 

```html
<div id="guess-color">
    <p>Угадайте наш любимый цвет:</p>
    <div>
        <input type="radio" name="color" value="orange">Оранжевый<br>
        <input type="radio" name="color" value="red">Красный<br>
        <input type="radio" name="color" value="green">Зелёный<br>
        <input type="radio" name="color" value="blue">Синий<br>
        <button id="guess" type="button">Угадать</button>
    </div>
    <p id="result" style="color: firebrick"></p>
</div>
...
<!-- После подключения библиотеки jQuery -->
<script>
    // после загрузки
    $(function () {
        // при нажатии на кнопку
        $('#guess').click(function () {
            // в переменную color запишем выбранный цвет
            // в переменную result элемент, имеющий id="result"
            var color = $('input[name="color"]:checked').val(),
                result = $('#result');
            // очистим содержимое элемента, имеющего id="result"
            result.empty();
            // если пользователь не выбрал цвет, то выведем соответствующее сообщение
            if (color === undefined) {
                result.text('Вы не выбрали цвет!');
                return;
            }
            // ajax-запрос с помощью jQuery-функции post
            // url - адрес запроса
            // data - отправляемые на сервер данные
            // done - Promise метод, с помощью которого будем осуществлять обработку успешнего ответа от сервера 
            $.post({
                url: 'guess-color.php',
                data: {'color': color}
            }).done(function (data) {
                if (data === 'success') {
                    $('#guess-color *').not('#result').hide();
                    result.text('Да, вы угадали наш цвет!');
                } else {
                    result.text('Нет, наш цвет другой!');
                }
            });
        });
    });
</script>
```

```php
<?php
 
// переменная, значение которой будем возвращать клиенту
$output = 'error';
// наш цвет
$ourColor = 'green';
// цвет, который выбрал пользователь
$color = $_POST['color'];
// запишем в переменную output строку success, если пользователь угадал цвет
if ($color == $ourColor) {
    $output = 'success';
}
// выводим ответ
echo $output;
```

</details>

<details> 
<summary> Реализуем систему приветствия пользователя.  </summary> 

Пока пользователь не введёт своё имя, будем приветствовать его как гостя. Определять имеет ли текущий пользователь имя, а также его отправку на сервер будем через AJAX (jQuery функцию post). На стороне сервера сохранять имя пользователя будем посредством ссесий.

```html
<div id="user">
    <p id="userinfo">Привет, <span id="username" style="font-weight: bold"></span>.</p>
    <input type="text" name="name" title="Имя пользователя">
    <input type="button" name="send" value="Отправить">
</div>
...
<!-- После подключения библиотеки jQuery -->
<script>
    // после загрузки
    $(function () {
        // функция для получения имени пользователя с помощью AJAX,
        // а также для отправки значения поля input с name="name" 
        var getUserName = function(){
            // получаем имя пользователя из поля input
            var user = $('input[name="name"]').val();
            // выполняем ajax-запрос на сервер
            $.post({
                url: 'username.php', // адрес зароса
                data: {username: user}, // отправляемые данные на сервер
                success: function (data) { // обработка данных при успешном ответе сервера
                    $('#username').text(data);  // добавляем в элемент (id="username") имя пользователя
                    if (data!=='гость') { // скрываем элементы input, если пользователь не гость
                        $('#user input').hide();
                    }
                }
            });
        };
        // выполнить функцию getUserName
        getUserName();
        // при нажатию на кнопку "Отправить"
        $('input[name="send"]').click(function(){
            // выполнить функцию getUserName
            getUserName();
        });
    });
</script>
```

```php
<?php
// стартуем новую сессию
session_start();
// создаём переменную $username и помещаем в неё строковое значение гость
$username = 'гость';
// если существует сессионная переменная username
if (isset($_SESSION['username'])) {
    // то присвоим переменной $username её значение
    $username = $_SESSION['username'];
}
// если в суперглобальном массиве POST значение ключа username не пустое значение, то
if (!empty($_POST['username'])) {
    // сохраним в переменную $username имя пользователя
    $username = $_POST['username'];
    // сохраним имя пользователя в сессионную переменную username
    $_SESSION['username'] = $username;
}
// выведем имя пользователя (ответ, который получит клиент)
echo $username;
```

</details>

<details> 
<summary> Пример использования jQuery функции $.post() </summary> 

```html
<!DOCTYPE html>
<html>
	<head>
		<title>Пример использования jQuery функции $.post()</title>
		<script src = "https://ajax.googleapis.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>
		<script>
	$( document ).ready(function(){
	  $( "form" ).submit(function(){
	    var formData = $( this ).serialize(); // создаем переменную, которая содержит закодированный набор элементов формы в виде строки

	    $.post( "user.php", formData, function( data ) { //  передаем и загружаем данные с сервера с помощью HTTP запроса методом POST
	      $( "div" ).html( data ); // вставляем в элемент <div> данные, полученные от сервера
	    })
	  });
	});
		</script>
	</head>
	<body>
		<form method = "post">
			<input type = "text" placeholder = "Имя" name = "firstName" required> <!-- поле обязательно к заполнению -->
			<input type = "text" placeholder = "Фамилия" name = "lastName" required> <!-- поле обязательно к заполнению -->
			<input type = "submit" value = "Добавить">
		</form>
		<div></div>
	</body>
</html>
```

```php
<?php
  $firstName = $_POST['firstName']; // создаем переменную firstName, которая содержит переданные скрипту через HTTP метод POST данные (с ключом firstName)
  $lastName = $_POST['lastName']; // создаем переменную lastName, которая содержит переданные скрипту через HTTP метод POST данные (с ключом lastName)
  echo "Пользователь ".$firstName." ".$lastName." добавлен"; // выводим текстовое содержимое (значение выше созданных переменных)
?>
```

</details>

### ```$.getJSON()```
Предназначена для загрузки JSON-кодированных данных с сервера посредством HTTP GET запроса. Идентична ```$.get()```, у которой в качестве значения параметра ```dataType``` установлено значение ```"json"```.
```js
$.getJSON(url [,data] [,success]);
// назначение параметров url, data и success аналогичны тем, которые приведены в описании функции get
```

<details> 
<summary> После загрузки страницы выведем список страниц </summary> 

```html
<ul id="pages"></ul>
...
<!-- После подключения библиотеки jQuery -->
<script>
    // после загрузки
    $(function () {
        // AJAX-запрос с помощью функции getJSON
        //   url - адрес запроса
        //   success - обработка данных при успешном ответе сервера
        $.getJSON({
            url: 'pages.json',
            success: function (data) {
                // переменная, для хранения результата
                var output = '';
                // переберём все страницы
                for (var i in data.pages) {
                    output += '<li><a href="' + data.pages[i].url + '">' + data.pages[i].title + "</a></li>";
                }
                // вставим список в элемент с id="pages"
                $('#pages').empty().append(output);
            }
        });
    });
</script> 
```

```json
{
  "pages": [
    {"title": "Название статьи 1", "url": "/pages/1.html"},
    {"title": "Название статьи 2", "url": "/pages/2.html"},
    {"title": "Название статьи 3", "url": "/pages/3.html"},
    {"title": "Название статьи 4", "url": "/pages/4.html"},
    {"title": "Название статьи 5", "url": "/pages/5.html"}
  ]
 
}  
```

</details>


<details> 
<summary> Использование метода .getJSON() </summary> 

```html
<!DOCTYPE html>
<html>
	<head>
		<title>Использование метода .getJSON()</title>
		<script src = "https://ajax.googleapis.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>
		<script>
	$( document ).ready(function() {
	  $( "button" ).click(function() { // задаем функцию при нажатиии на элемент <button>
	    $.getJSON( "test.json", function ( data, textStatus, jqXHR ) { // указываем url и функцию обратного вызова
	      var out = ""; // создаем пустую строковую переменную
	      for ( key in data ) { // создаем цикл for in
		out += ( key + ": " + data[key] + "<br>"); // добавляем в переменную все ключи объекта и их значения
	      };
	      $( "div" ).html( out ); // добавляем в элемент <div> значение переменной
	    })
	  })
	});
		</script>
	</head>
	<body>
		<button>About</button>
		<div></div>
	</body>
</html>
```

```json
{
	"firstName": "Борис",
	"lastName": "Бритва",
	"age": 25,
	"phone": 88005553535
}
```

</details>

<details> 
<summary> Загружаем данные с сервера котировки JSON</summary> 

```js
// ПРИМЕЧАНИЕ: Этот сценарий не работает в автономном режиме в Chrome / IE из-за кросс-доменных ограничений.
// Вы можете запустить данный сценарий на собственном сервере. 

$('#exchangerates').append('<div id="rates"></div><div id="reload"></div>');

function loadRates() {
  $.getJSON('data/rates.json')
  .done( function(data){                                 // СЕРВЕР ВОЗВРАЩАЕТ ДАННЫЕ
    var d = new Date();                                  // Создаем объект для данных
    var hrs = d.getHours();                              // Получаем часы
    var mins = d.getMinutes();                           // Получаем минуты
    var msg = '<h2>Стартовый пакет гика</h2>';                 // Начальное сообщение
    $.each(data, function(key, val) {                    // Добавляем каждый курс
      msg += '<div class="' + key + '">' + key + ': ' + val + '</div>';
    });
    msg += '<br>Последнее обновление: ' + hrs + ':' + mins + '<br>'; // Показываем время обновления
    $('#rates').html(msg);                               // Добавляем цены на страницу
  }).fail( function() {                                  // ПРОИЗОШЛА ОШИБКА
    $('#rates').text('Извините, не удалось загрузить актуальные цены.');   // Показываем сообщение об ошибке 
  }).always( function() {                                // ВЫПОЛНЯЕТСЯ ВСЕГДА
     var reload = '<a id="refresh" href="#">';           // Добавляем ссылку для обновления
     reload += '<img src="img/refresh.png" alt="refresh" /></a>';
     $('#reload').html(reload);                          // Добавляем ссылку для обновления
     $('#refresh').on('click', function(e) {             // Добавляем обработчик щелчка
       e.preventDefault();                               // Останавливаем переход
       loadRates();                                      // Вызываем loadRates()
     });
  }); 
}

loadRates();                                             // Вызываем loadRates()
```
</details>

### ```$.getScript()```

Предназначена для загрузки JavaScript файла с сервера посредством HTTP GET запроса и его последующего выполнения.
```js
$.getScript(url [,success]);
// url - URL-адрес скрипта
// success - функция Function(script, textStatus, xhr) будет выполнена после прихода успешного ответа от сервера
  // script - текст скрипта
  // textStatus - статус ответа
  // xhr - объект XMLHTTPRequest
```

<details> 
<summary> После загрузки страницы получим с помощью AJAX запроса скрипт и выполним его </summary> 

```html
<!-- После подключения библиотеки jQuery -->
<script>
    // после загрузки
    $(function () {
        $.getScript('script.js');
    });
</script>
```

```js
$('body').css('background-color', 'lime');
```

</details>

## ```jqXHR``` Props

| Свойства jqXHR  |     Описание    |   
|----------|:--------------|  
| ```responseText``` | Возвращает текстовые данные |
| ```responseXML``` | Возвращает XML данные |
| ```status``` | Код состояния |
| ```statusText``` | Описание состояния. Обычно выводится информации об ошибке  |

## ```jqXHR``` Methods

В jQuery обработать отложенные события AJAX можно также с помощью Promise методов ```.done()``` (при успешном ответе), ```.fail``` (при ошибке), ```.always()``` (при успешном ответе или при ошибке).
```js
var xhr = $.get({settings})
  .done(function() {
    // действия при успехе
  })
  .fail(function() {
    // действия при ошибке
  })
  .always(function() {
    // действия при успехе или при ошибке
  });
 
xhr.always(function() {
  // ещё одни действия при успехе или при ошибке  
});
```

> В старых сценариях вместо приведенных методов могут использоваться ```.success()```, ```.error()```, ```.complete()```. Но после выхода jQuery 1.8 предпочтительно использовать новые аналоги. 

```js
$.get('http://example.com/resource.json', {category:'client', type:'premium'})
     .done(function(response) {
           alert("success");
           $("#mypar").html(response.amount);
     })
     .fail(function(error) {
           alert("error");
           $("#mypar").html(error.statusText);
     });
```