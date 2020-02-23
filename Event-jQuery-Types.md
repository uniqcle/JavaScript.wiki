- Document Events ```ready```, ```load```, ```unload```
- Mouse Events 
```click```, ```dblclick```, ```mouseup```, ```mousedown```, ```mouseover```, ```mousemove```, ```mouseout```, ```hover```
- Keyboard Events ```input```, ```keydown```, ```keyup```, ```keypress```
- Form Events ```focus```, ```blur```, ```change```, ```submit```, ```select```, ```change```
- Browser Events ```scroll```, ```resize```, ```error```

### Document Events ```ready```, ```load```, ```unload```

#### ```ready```

```js
$(document).ready(function(){
  // действия, которые необходимо выполнить после загрузки документа...

});
```
Более короткая запись
```js
$(function(){
  // действия, которые необходимо выполнить после загрузки документа...
});
```
#### ```load```

Событие ```load``` генерирует элементы, когда он и все вложенные в него элементы были полностью загружены. Данное событие предназначено только для элементов, в которых присутствует ```URL```: ```image```, ```script```, ```iframe``` и ```window```.
```js
$(window).on('load', function() {
  // действия после полной загрузки страницы...
});
```

<details> 
<summary> Выведем сообщение в консоль, когда указанное изображение будет загружено </summary> 

```js
<img id="image" src="image.png">
...
<script>
$('#image').on('load', function() {
  console.log('Изображение загружено');
});
</script>
```

</details>

### Mouse Events 

#### ```click```

```js
$('.btn').on('click', function(){
  // код обработчика события нажатия кнопки
   ...
});
```
Краткая запись
```js
$('.btn').click(function(){
   ...
});
```

<details> 
<summary> Скрыть блок через некоторое время после события click </summary> 

```js
<div class="message">
  ...<a class="hide-message" href="#">Скрыть блок через 5 секунд</a>...
</div>
...
<script>
$('.hide-message').click(function(e){
  e.preventDefault();
  var _this = this;
  setTimeout(function(){
    $(_this).closest('.message').hide();
  }, 5000);
});
</script>
```

</details>

#### ```hover```
Событие при поднесении курсора является сложным и состоит из 2 событий:

- вхождения (mouseenter, mouseover);
- покидания (mouseleave, mouseout).

События ```mouseenter``` и ```mouseleave``` в jQuery отличаются от ```mouseover``` и ```mouseout``` только тем, что они не возникают когда курсор соответственно входит и покидает внутренние элементы прослушиваемого элемента. Другими словами события ```mouseover``` и ```mouseout``` всплывают, а ```mouseenter``` и ```mouseleave``` – нет.

<details> 
<summary> Изменим цвет элемента списка при поднесении к нему курсора </summary> 

```js
<ul id="list">
  <li>Ручка</li>
  <li>Карандаш</li>
  <li>Линейка</li>
</ul>
...
<script>
$('ul>li').
  mouseenter(function(){
    // при вхождении в элемент
    $(this).css('color','orange');
  }).
  mouseleave(function(){
    // при покидании элемента
    $(this).css('color','black');
  });
</script>
```

</details>

<details> 
<summary> Те же самые действия, но использованиям mouseover и mouseout </summary> 

```js
$('ul>li').
  mouseover(function(){
    // при вхождении в элемент
    $(this).css('color','orange');
  }).
  mouseout(function(){
    // при покидании элемента
    $(this).css('color','black');
  });
```

</details>

Вместо использования ```mouseenter``` и ```mouseleave``` можно использовать событие ```hover```.

<details> 
<summary> Перепишем вышеприведённый пример, используя hover </summary> 

```js
$('ul>li').hover(
  function(){
    // при вхождении в элемент
    $(this).css('color','orange');
  },
  function(){
    // при покидании элемента
    $(this).css('color','black');
  }
);
```

</details>

При использовании события ```hover``` в jQuery, первый обработчик используется для задания действий при вхождении курсора в элемент (```mouseenter```), а второй - при покидании (```mouseleave```).

Если указать событию ```hover``` один обработчик, то он будет выполняться как для обработки наведения мыши, так и для её покидания.

### Keyboard Events
При нажатии клавиши клавиатуры браузер генерирует события в следующем порядке:

```keydown -> keypress -> keyup```

- ```keydown``` (клавиша нажата, но ещё не отпущена);
- ```keypress``` (событие генерируется для букв, цифр и других клавиш, за исключением управляющих) – предназначено для того чтобы получить код символа (события keydown и keyup позволяют узнать только о коде клавиши, но не символа);
- ```keyup``` (генерируется браузером при отпускании клавиши).

<details> 
<summary> Прослушивание всех событий, которые происходят при нажатии клавиши </summary> 

```js
<input id="target" type="text" value="">
...
<script>
$('#target').on('keydown keypress keyup', function(e) {
   console.log('Тип события: ' + e.type); // keydown, keypress, keyup
   console.log('Код нажатой клавиши или символа: ' + e.which); // код символа позволяет получить только keypress
   console.log('Нажата клавиша Alt: ' + e.altKey);
   console.log('Нажата клавиша Ctrl: ' + e.ctrlKey);
   console.log('Нажата клавиша Shift: ' + e.shiftKey);
   console.log('Нажата клавиша Cmd (osMac): ' + e.metaKey);
});
</script>
```

</details>

<details> 
<summary> Прослушать событие keypress и узнать, нажато ли указанное сочетание клавиш </summary> 

```js
$(document).keypress("c",
  function(e) {
    if(e.ctrlKey) {
      console.log('Нажато сочетание клавиш Ctrl+c');
    }
});
```

</details>

<details> 
<summary> Пример, с использованием событий keydown и keyup  </summary> 

```js
<input id="name" type="text">
...
<script>
$('#name').
  keydown(function(){
    $(this).css('background-color', 'yellow');
  }).
  keyup(function(){
    $(this).css('background-color, 'pink');
  });
</script>
```

</details>

### Form Events

#### ```focus```, ```blur```

Событие ```focus``` посылается элементу, когда он получает фокус. Данное событие генерируется для элементов ```input```, ```select``` и ссылок (```a href="..."```), а также любых других элементов, у которых установлено свойство ```tabindex```. Получение элементом фокуса обычно осуществляется посредством клика или нажатия клавиши ```Tab``` на клавиатуре. Событие ```focus``` не всплывает.

> Кроме ```focus``` есть ещё похожее событие, называется оно ```focusin```. В отличие от ```focus``` данное событие всплывает, и оно может, например, использоваться для обнаружения события фокуса родительскими элементами.

Событие ```blur``` посылается элементу, когда он теряет фокус. Так же как и ```focus```, событие ```blur``` имеет похожее событие ```focusout```. Данное событие отличается от ```blur``` тем, что оно может всплывать. Это возможность можно использовать, например, для получения его на родительских элементах, а не только на том элементе, который его вызвал (```target```).

<details> 
<summary> Использование в качестве обработчика анонимной функции </summary> 

```js
<div id="demo"><input type="text"></div>
...
<script>
$('#demo').
  focusin(function(){
    $(this).css('background-color','orange');
  })
  .focusout(function(){
    $(this).css('background-color','inherit');
  });  
</script>
```

</details>

#### ```change```

Событие ```change``` предназначено для регистрации изменения значения элементов ```input```, ```textarea``` и ```select```. Для элементов ```select```, ```checkboxes```, и ```radio``` кнопок данное событие возникает сразу (т.е. как только пользователь делает какой-то выбор). Но для других элементов данное событие не будет происходить до тех пор, пока этот элемент не потеряет фокус.

<details> 
<summary>  События change для слежения за состоянием элемента checkbox </summary> 

```js
<input type="checkbox" id="agree">
<button type="submit" id="send" disabled>Отправить</button>
...
<script>
$(function() {
  $('#agree').on('change', function(){
    if (this.checked) {
      $('#send').prop('disabled',false);
    } else {
      $('#send').prop('disabled',true);
    } 
   });
});
</script>
```

</details>

<details> 
<summary> Пример, в котором рассмотрим, как получить значение элемента select при его изменении </summary> 

```js
<p id="result"></p>
<select id="list">
  <option value="1">Первое значение</option>
  <option value="2">Второе значение</option>
  <option value="3">Третье значение</option>
</select>
...
<script>
$(function() {
  $('#list').on('change', function(){
    var value = $(this).val();
    $('#result').text(value);
  });
});
</script>
```

</details>

<details> 
<summary> Пример, в котором рассмотрим, как получить все выбранные элементы select при его изменении </summary> 

```js
<select name="colors" multiple="multiple">
  <option>Зелёный</option>
  <option>Красный</option>
  <option>Синий</option>
  <option>Коричневый</option>
  <option>Фиолетовый</option>
  <option>Серый</option>
</select>
...
<script>
$('select[name="colors"]')
  .change(function () {
    var colors = [];
    $('select[name="colors"] option:selected').each(function() {
      colors.push($(this).text());
    });
    console.log('Выбранные цвета: ' + colors.join());
  })
  .change();  
</script>
```

</details>

<details> 
<summary> Пример использования события изменения change для получения значения элемента input </summary> 

```js
<input type="text" name="name">
...
<script>
$(function() {   
  // событие изменения значения input (возникает только после потери фокуса)
  $('input[name="name"]').on('change',   
    function(){
      var value = $(this).val();
      console.log(value);
    });
});
</script>

Но кроме события ```change``` есть ещё событие ```input``` для текстовых элементов. Данное событие в отличие от ```change``` генерируется сразу, а не после того как данный элемент потеряет фокус.
```

</details>

<details> 
<summary> Как с помощью события change получить значение выбранного элемента input с type, равным radio </summary> 

```js
<input type="radio" name="platform" checked="checked" value="windows">Windows
<input type="radio" name="platform" value="linux">Linux
<input type="radio" name="platform" value="macos">macOS
...
<script>
$(function() {
  $('input[name="platform"]').on('change', function(){
    var value = $(this).val();
    console.log(value);
  });
});
</script>
```

</details>

#### ```select```

Событие выбора ```select``` генерируется браузером, когда пользователь внутри элементов ```input``` с ```type="text"``` или ```textarea``` выделяет текст.

```js
$( "#target" ).select(function() {
  console.log('Вызван обработчик события select');
});
```

#### ```submit```
Событие ```submit``` возникает у элемента, когда пользователь пытается отправить форму. Данное событие может быть добавлено только к элементам form.

<details> 
<summary> Пример, использования события submit </summary> 

```js
<form id="feedback" action="action.php">
  ...
</form>
...
<script>
$('#feedback').submit(function(e) {
  // отменить отправку формы
  e.preventDefault();
  // другие действия, например, для отправки формы по ajax...

});  
</script>
```

</details>

### Browser Events 

#### ```scroll```

Отслеживания состояния скроллинга в jQuery используется событие ```scroll```.

Повесим на событие прокрутки страницы функцию, которая будет отображать элемент с классом scrollup, если величина прокрутки больше 200px и скрывать его, если значение прокрутки меньше этой величины.

```js
// краткая запись функции 
$(window).scroll(function() {
  // действия при скроллинге страницы...
  if ($(this).scrollTop()>200) {
    $('.scrollup').fadeIn();
  } else {
    $('.scrollup').fadeOut();
  }
});
```

#### ```resize```
Для прослушивания события изменения окна браузера используется resize:

Например, создадим обработчик, который будет при изменении окна браузера выводить в конец страницы её ширину и высоту:

```js
$(window).resize(function() {
  $('body').append('<p>Ширина x Высота = ' + window.innerWidth + ' x ' + window.innerHeight + '</p>');
});
```