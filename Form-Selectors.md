Выбор элементов в зависимости от:

- **значения атрибута type** - 
[```:button```](), 
[```:checkbox```](),
[ ```:file```](),
[ ```:image```](),
 [```:password```](),
 [```:radio```](),
 [```:reset```](), 
[```:submit```](), 
[```:text```]().
- **тега** [```input```]() (включая ```textarea``` 
```select``` и ```button```).
- **в фокусе или нет** - [```:focus```]().
- **в активном состоянии** 
[```:enabled```]() или 
**не активном** [```:disabled```]().
- элементы ```option``` в **выбранном состоянии** [```:selected```]() или **нет**.
- элементы ```checkbox``` и ```radio``` в **выбранном состоянии** [```:checked```]() или нет.

### ```:button```
```:button``` - выбирает все элементы ```button``` и элементы с ```type="button"```. Селектор ```$(":button")``` эквивалентен ```$("button, input[type='button']")```.

> Селектор ```:button``` не является частью спецификации CSS, он реализован исключительно в jQuery. Поэтому когда Вы используете его в селекторе для фильтрации элементов, увеличение производительности, которая обеспечивается нативным DOM-методом ```querySelectorAll()```, получена не будет. Для увеличения производительности запроса в современных браузерах, используйте следующую конструкцию: ```$("селектор").filter(":button");```

```js
$('input:button').css('border', '1px solid red');     //Кнопка button
```

<details> 
<summary> Выбрать все элементы button или элементы с type="button", которые расположены внутри формы  </summary> 

```html
<input type="button" value="Введите имя"><!--Этот элемент не будет выбран, т.к. он не расположен в элементе form-->
<form><!--Этот элемент не будет выбран, т.к. он не является элементом button и не является элементом с type="button"-->
  <input type="button" value="Введите значение"><!--Этот элемент будет выбран, т.к. он расположен в элементе form и является элементом с type="button"-->
  <button>Обновить данные</button><!--Этот элемент будет выбран, т.к. он расположен в элементе form и является элементом button-->
  <input type="file"><!--Этот элемент не будет выбран, т.к. он не является элементом button и не является элементом с type="button"-->
</form>
```

 ```js
<script>
  $("form :button");
  //или с помощью метода filter
  $("form *").filter(":button");
</script>
```
</details>


### ```:checkbox``` 
Выбирает все элементы с ```type="checkbox"```. Селектор ```$(":checkbox")``` эквивалентен ```$("[type=checkbox]")```.

> Перед селектором ```:checkbox``` как и перед селекторами псевдоклассов (т.е. теми которые начинаются со знака ```":"```) рекомендуется указывать тег или другой селектор (например, имя класса). Если перед знаком ```":"``` ничего не указывать, то подразумевается использование универсального селектора ```*```. Другими словами, ```$(":checkbox")``` эквивалент ```$("*:checkbox")```. Но более правильно в этом случае вместо ```*``` использовать тег ```input: $("input:checkbox")```.

```js
$('input:checkbox').css('display', 'block');          //Чек-боксы
```

<details> 
<summary> Выбрать все элементы input, которые имеют атрибут type="checkbox" </summary> 

```js
<input type="checkbox"><!--Этот элемент будет выбран, т.к. он является элементом input и имеет атрибут type="checkbox"-->
<form><!--Этот элемент не будет выбран, т.к. он является элементом input-->
  <input type="button" value="Введите значение"><!--Этот элемент не будет выбран, т.к. он не имеет атрибут type="checkbox"-->
  <input type="checkbox"><!--Этот элемент будет выбран, т.к. он является элементом input и имеет атрибут type="checkbox"-->
</form>
 
<script>
  $("input:checkbox");
  //или с помощью селектора атрибута
  $('input[type="checkbox"]');
</script>
```

</details>

### ```:file``` 
Выбирает все элементы с ```type="file"```. Селектор ```:file``` эквивалентен ```[type="file"]```.

```js
$('input:file').css('border', '1px solid green');     // Поле для загрузки файла
```

<details> 
<summary> Выбор элемента по селектору file </summary> 

```html
<form>
  <input type="button" value="Обновить информацию">
  <input type="checkbox">
  <input type="file">
</form>
```

```js 
  $("input:file");
  //
  $('input[type="file"]');
```
</details>

### ```:image``` 
Выбирает все элементы с ```type="image"```. Селектор ```:image``` эквивалентен ```[type="image"]```.

```js
$('input:image').css('border', '1px solid red');      // Кнопка-картинка 
```

<details> 
<summary>  Перебор всех свойств объекта </summary> 

```html
<form>
  <input type="file">
  <input type="hidden">
  <input type="image">
  <input type="password">
</form>
 ```
```js
  $("input:image");
  //
  $('input[type="image"]');
```
</details>


### ```:password``` 
Выбирает все элементы с ```type="password"```. Селектор ```:password"``` эквивалентен ```[type=password]```.
```js
$('input:password').css('border', '1px solid black'); // Поле для ввода пароля
```

<details> 
<summary> Выбор элемента по :password </summary> 

```html
<form>
  <input type="file">
  <input type="password">
  <input type="text">
  <input type="submit">
</form>
```
```js
  $("*:password");
  //
  $('[type="password"]');
```

</details>

### ```:radio``` 
Выбирает все элементы с ```type="radio"```. Селектор ```:radio``` эквивалентен ```[type=radio]```.
```js
$('input:radio').css('display', 'block');             //Радио-кнопка
```

<details> 
<summary>  Выбор элемента по :radio </summary> 

```html
<form>
  <input type="text">
  <input type="image">
  <input type="radio" name="myradio">
  <input type="radio" name="myradio">
  <input type="reset">
  <input type="submit">
</form>
```
```js 
  $(":radio");
  //
  $('[type="radio"]');
```
</details>

### ```:reset``` 
Выбирает все элементы с ```type="reset"```. Селектор ```:reset``` эквивалентен ```[type="reset"]```.
```js
$('input:reset').css('border', '1px solid green');    // Кнопка "Сбросить"
```

<details> 
<summary>  Выбор элемента по :reset </summary> 

```html
<form>
  <input type="text">
  <input type="image">
  <input type="radio" name="myradio">
  <input type="radio" name="myradio">
  <input type="reset">
  <input type="submit">
</form>
```

```js
  $(":reset");
  //
  $('[type="reset"]');
</script>
```

</details>

### ```:submit``` 
Выбирает все элементы с ```type="submit"```. Селектор ```:submit``` предназначен для элементов ```button``` или ```input```.
```js
$('input:submit').css('border', '1px solid red');     // Input типа текст
```

<details> 
<summary> Выбор элемента по :submit </summary> 

```html
<form>
  <input type="text">
  <input type="image">
  <input type="radio" name="myradio">
  <input type="radio" name="myradio">
  <input type="reset">
  <input type="submit">
</form>
```
```js
  $(":submit");
  //
  $('input[type="submit"],button[type="submit"]');
```
</details>

### ```:text``` 
Выбирает все элементы с ```type="text"```.
```js
$('input:text').css('border', '1px solid green');     // Input типа текст
```

> Начиная с версии jQuery 1.5.2, селектор ```:input``` также выбирает элементы ```input```, у которых не указан атрибут ```type``` (в этом случае подразумевается, что элемент имеет type="text").

Разницу между $(":text") и $("[type=text]" ) продемонстрируем на следующем примере:
```js
$("<input>").is("[type=text]"); // false
$("<input>").is(":text"); // true
```

<details> 
<summary> Выбор элемента по :text </summary> 

```
<form>
  <input type="text">
  <input type="image">
  <input type="radio" name="myradio">
  <input type="radio" name="myradio">
  <input type="reset">
  <input type="submit">
</form>

```js 
  $(":text");
  //
  $('input[type="text"]');
```

</details>

### ```:input```

Выбирает все элементы управления формы c ```input```, ```textarea```, ```select``` и ```button```. 
```js
$('input').css('border', '1px solid red');            //Все поля input, textarea, select, button
```

<details> 
<summary> Выбор элементов форм </summary> 

```html
<form>
  <input type="text">
  <textarea></textarea>
  <select>
    <option>Параметр 1</option>
    <option>Параметр 2</option>
  </select>
  <input type="reset">
  <input type="submit">
</form>
```

```js
  $("*:input");
  //
  $("form *).filter(":input");
```

</details>


### ```:focus``` 
Выбирает элемент, находящийся в фокусе. ```$(":focus")``` эквивалентен ```$("*:focus")```. Если Вам необходимо получить текущий элемент, находящийся в фокусе, то воспользуйтесь следующим кодом: ```$(document.activeElement)```. Данный способ получает элемент, минуя его поиск в DOM-дереве.

```js
$('input:focus').css('display', 'block');             // Выбранное поле (состояние фокус)
```

### ```:enabled``` 
Выбирает все элементы, которые включены ```enabled```. 

Селектор ```:enabled``` можно использовать только для выбора HTML-элементов, которые поддерживают атрибут ```disabled```: ```<button>```, ```<input>```, ```<optgroup>```, ```<option>```, ```<select>```, и ```<textarea>```.

> Селектор ```:enabled``` отличается от ```:not([disabled])```. Селектор ```:enabled``` выбирает элементы, у которых логическое свойство ```disabled``` имеет значение ```false```. В то время как ```:not([disabled])``` выбирает элементы, у которых атрибут ```disabled``` не установлен.

```js
$('input:enabled').css('border', '1px solid red');    // Доступное поле
```

<details> 
<summary>  Выбор элемента по :enabled </summary> 

```html
<form>
  <input name="id">
  <input name="email" disabled="disabled">
</form>
```
```js 
  $("input:enabled");
```
</details>


### ```:disabled```
Выбирает все элементы, которые отключены ```disabled```.

Селектор ```:disabled``` можно использовать только для выбора HTML-элементов, которые поддерживают атрибут ```disabled```: ```<button>```, ```<input>```,  ```<optgroup>```, ```<option>```, ```<select>``` и ```<textarea>```.

> Селектор ```:disabled``` отличается от селектора атрибута ```[disabled]```. Селектор ```:disabled``` проверяет логическое значение (**истина/ложь**) свойства ```disabled``` элемента, в то время как селектор атрибута ```[disabled]``` просто проверяет **наличие атрибута disabled** у элемента.

```js
$('input:disabled').css('border', '1px solid red');   // Недоступное поле
```

<details> 
<summary>  Выбор элемента disabled </summary> 

```html
<form>
  <input name="id">
  <input name="email" disabled="disabled">
</form>
```

```js
  $("input:disabled");
```

</details>

### ```:selected``` 
Выбирает все элементы, которые находятся в состоянии ```selected```. 

Селектор ```:selected``` работает только с элементами ```option``` и не работает с элементами ```checkbox``` и ```radio```. Для работы с последними используйте селектор ```:checked```.

<details> 
<summary>  Выбор элемента по :selected </summary> 

```html
<select name="garden" multiple="multiple">
  <option>Цветы</option>
  <option selected="selected">Кустарники</option>
  <option>Деревья</option>
  <option selected="selected">Земля</option>
  <option>Трава</option>
</select>
```

```js 
  $(":selected");
  //
  $("*").filter(":selected");
```
</details>


### ```:checked```
Выбирает все элементы с состоянием ```checked``` или ```selected```. 

Селектор ```:checked``` предназначен для элементов ```checkbox```, ```select``` и кнопок ```radio```.

```js
$('input:checked').css('border', '1px solid red');    // Выбранный чекбокс или радио-кнопка
```

<details> 
<summary>  Выбор элемента по :checked </summary> 

```html
<input type="checkbox" checked="checked">Linux<!--Этот элемент будет выбран, т.к. он находится в состоянии checked-->
<input type="checkbox">Windows<!--Этот элемент не будет выбран, т.к. он не находится в состоянии checked-->
 
<input type="radio" name="radio">Chrome<!--Этот элемент не будет выбран, т.к. он не находится в состоянии checked-->
<input type="radio" name="radio" checked="checked">Firefox<!--Этот элемент будет выбран, т.к. он находится в состоянии checked-->
 
<select name="select"><!--Этот элемент не будет выбран, т.к. он не находится в состоянии checked-->
  <option value="value1">Значение 1</option><!--Этот элемент не будет выбран, т.к. он не находится в состоянии checked-->
  <option value="value2" selected="selected">Значение 2</option><!--Этот элемент будет выбран, т.к. он находится в состоянии selected-->
  <option value="value3">Значение 3</option><!--Этот элемент не будет выбран, т.к. он не находится в состоянии checked-->
</select>

```

</details>



 