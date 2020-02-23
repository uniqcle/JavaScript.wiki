- [Get](https://github.com/uniqcle/JavaScript/wiki/Get-Set-Content#get-html-content)/[Set](https://github.com/uniqcle/JavaScript/wiki/Get-Set-Content#set-html-content) HTML Content ```html()```
- [Get](https://github.com/uniqcle/JavaScript/wiki/Get-Set-Content#get-text-content)/[Set](https://github.com/uniqcle/JavaScript/wiki/Get-Set-Content#set-text-content) Text Content ```text()```
- [Deleting Content](https://github.com/uniqcle/JavaScript/wiki/Get-Set-Content#deleting-content) ```empty()```
- [Get](https://github.com/uniqcle/JavaScript/wiki/Get-Set-Content#get-value-of-elements-form)/[Set](https://github.com/uniqcle/JavaScript/wiki/Get-Set-Content#set-value-of-elements-form-val) Value Of Element's Form ```val()```

В jQuery имеются три метода, которые позволяют напрямую работать с контентом элемента:

- ```html``` – для чтения и изменения HTML содержимого элемента;
- ```text``` – для чтения и изменения текстового содержимого элемента;
- ```val``` – для чтения и изменения значения элементов формы ```input```, ```textarea```

### Get HTML Content
```js
// сохраним HTML контент элемента в переменную contactHTML
var contactHTML = $('#contact').html();  
```
Чтобы получить HTML контент всех найденных элементов необходимо воспользоваться циклом ```each```
```js
$('p').each(function(){
  // выведем содержимое текущего элемента в консоль
  console.log($(this).html());
});
```
### Set HTML Content

<details> 
<summary> Заменим содержимое элемента ul </summary> 

```js
<ul>
  <li>молоко 1 литр</li>
  <li>яйца 2 шт.</li>
  <li>мука  270 гр.</li>
</ul>
...
<script>
  $('ul').html('<li>молоко 500 мл литр</li><li>яйца 3 шт.</li><li>мука  200 гр.</li>');
</script>
```

</details>


<details> 
<summary>  Использование функции для замены HTML контента элемента </summary> 

```js
<h2>Название 1...</h2>
<h2>Название 2...</h2>
<h2>Название 3...</h2>  
...
<script>  
$('h2').html(function(index, oldhtml) {
  // index – индекс элемента в выборке
  // oldhtml – контент элемента
  var newhtml = (index+1) + '. ' + oldhtml;
  return newhtml;
});
</script>
```

</details>

### Get Text Content

В jQuery получение содержимого элемента в виде обычного текста осуществляется с помощью метода ```text```. При этом все HTML теги, если они присутствуют в контенте, будут вырезаны.

<details> 
<summary> Получим текстовое содержимое элемента p и выведем его в контент другого элемента </summary> 

```js
<p id="output"></p>
<button id="get-text">Получить текстовый контент элемента p</button>
<p id="text">Этот параграф содержит <a href="#">ссылку</a>.</p>
...
<script>  
$('#get-text').click(function() {
  var textContent = $('#text').text();
  $('#output').text(textContent);
});
</script>
```

</details>

> Метод ```text``` также как и ```html``` возвращает содержимое только первого элемента выборки (если в ней присутствуют несколько элементов).

### Set Text Content
Метод ```text``` может использоваться не только для чтения, но и для изменения содержимого указанного элемента. При этом HTML теги (если они присутствуют в тексте) будут закодированы с помощью спецсимволов.
```js
<div id="info">
  Некоторый контент...
</div>
...
<script>  
  $('#info').text('<p>Другой контент...</p>');
</script>
```
Если в выборке присутствует несколько элементов, то метод text заменит содержимое каждого из них. 
```js
<p>Контент 1 ...</p>
<p>Контент 2 ...</p>
<p>Контент 3 ...</p>
...
<script>  
  $('p').text('Новый контент...');
</script>
```
<details> 
<summary> Использование в качестве параметра метода text функции </summary> 

```js
<p class="text">Некоторое содержимое...</p>
<p class="text">Ещё некоторый контент...</p>
...
<script>
$('.text').text(function(index,text) {
  // параметры функции: index (порядковый номер элемента в выборке), text (его текущее содержимое)
  var textLength = text.length;
  return text + ' ('+ text.length +')';
});
</script>
```

</details>

### Deleting Content
В jQuery для удаления содержимого элемента имеется метод ```empty```. Данный метод не только удаляет элементы, но и другие его дочерние узлы, включая текст.

<details> 
<summary> Удалим содержимое всех элементов с классом </summary> 

```js
<div class="vote">Контент...</div>
...
<script>
  $('.vote').empty();
</script>
```

</details>

### Get Value Of Element's Form
В jQuery чтение значений элементов ```input```, ```select``` и ```textarea``` осуществляется посредством метода ```val```.

<details> 
<summary> Получим значение элемента input </summary> 

```js
<input type="text" id="quantity" name="quantity" value="3" />
...
<script>
// сохраним значение в переменную quantity
var quantity = $('#quantity').val();
// выведем значение переменной quantity в консоль
console.log(quantity);
</script>
```

</details>

<details> 
<summary> Метод val, если в коллекции присутствует несколько элементов, вернёт значение только первого из них.  </summary> 

```js
<input name="color" type="radio" value="white"> Белый<br>
<input name="color" type="radio" value="green" checked> Зелёный<br>
<input name="color" type="radio" value="brown"> Коричневый<br>
...
<script>
  // получим значение первого элемента в коллекции
  var valColor = $('input[name="color"]').val();
  console.log(valColor); // white
  // получим значение выбранной (checked) радиокнопки
  var valCheckedColor = $( "input[type=radio][name=color]:checked" ).val();
  console.log(valCheckedColor); // green
</script>
```

</details>

Для получения значения выбранного элемента (select, checkbox, или radio кнопок) используйте :checked.
```js
// получить значение выбранной опции select
$('select.color option:checked').val();
// получить значение выбранного select
$('select.size').val();
// получить значение отмеченного (checked) checkbox
$('input[type="checkbox"][name="answers"]:checked').val();
// получить значение установленной радиокнопки
$('input[type="radio"][name="rating"]:checked').val();
```

<details> 
<summary> Получим значение элемента select </summary> 

```js
<select id="volume">
  <option>16Gb</option>
  <option>32Gb</option>
</select>
...
<script>
// получим значение выбранной опции элемента select
var volume = $('#volume').val();
// выведем это значение в консоль
console.log(volume);
// выведем значение в консоль при изменении select
$('#volume').change(function(){
  var volume = $(this).val();
  console.log(volume);  
});
</script>
```

</details>

### Set Value Of Element's Form ```val()```
<details> 
<summary> При клике на кнопку установим элементу input её текст </summary> 

```js
<div>
  <button>Кнопка 1</button>
  <button>Кнопка 2</button>
  <button>Кнопка 3</button>
</div>
<input type="text" value="Нажмите на кнопку!">
...
<script>
$('button').click(function() {
  var text = $(this).text();
  $('input').val(text);
});
</script>
```

</details>

<details> 
<summary> Поменяем значение элемента select </summary> 

```js
<select name="color">
  <option value="red">Красный</option>
  <option value="green" selected>Зелёный</option>
  <option value="blue">Синий</option>
</select>

<script>
// 1 вариант (установим в качестве значения select значение опции blue)
$('select[name="color"] option[value="blue"]').attr('selected', 'selected');
// 2 вариант
$('select[name="color"]').val('blue');
</script>
```

</details>

<details> 
<summary> Изменим значение checkbox </summary> 

```js
<input type="checkbox" name="language" value="english"> Вы знаете английский
...
<script>
  $('input[name="language"]').val('en');
</script>
```

</details>