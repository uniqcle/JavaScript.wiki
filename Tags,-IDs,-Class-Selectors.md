В jQuery поиск элементов осуществляется очень просто. Для этого достаточно в функцию jQuery передать в качестве аргумента строку, содержащий CSS селектор, т.е. шаблон для выбора нужных элементов.
```js
jQuery ('selector')
// или с помощью псевдонима
$('selector')
```
> При этом важно понимать, что функция ```jQuery('selector')``` и «родные» JavaScript-методы (```querySelector```, ```querySelectorAll``` и др.) возвращают совсем разные вещи. «Родные» методы возвращают **DOM-элемент** или HTML-коллекцию, состоящую из DOM-элементов. А функция jQuery возвращает **объект jQuery**.

> В связи с этим вы, конечно, не можете напрямую применить какие-либо «родные» свойства или методы JavaScript к результату, который вернула функция ```jQuery('selector')```. И наоборот, не можете напрямую использовать свойства и методы jQuery к результату, которые вернули «родные» JavaScript-методы для выбора элементов (```querySelector```, ```querySelectorAll``` и др.).
```js
// 1. Получим DOM-элемент body
var body = document.body;
// или так
// var body = document.querySelector('body');
// 2. Установим фон элементу body
body.style.backgroundColor = '#eee';
// 3. Чтобы поместить DOM-элемент в объект jQuery, данный элемент нужно передать в качестве аргумента функции jQuery
// document.body (DOM-элемент body) -> $(document.body) (объект jQuery, содержащий DOM-элемент body)
$(body).css("background-color","#eee");     
```

### Basic Selectors
Все элементы на странице
```js
$('*') 
```
Поиск элементов **по тегу**
```js
$('p');    //параграф
$('span'); // по тегу span
```
Поиск элементов **по классу**
```js
$('.btn') // все элементы с классом btn
```
Поиск элемента **по id**
```js
$('#carousel')  // поиск элемента по id="carousel".
```
Используя несколько шаблонов
```js
$('nav,.menu') //Выберим все элементы nav и элементы с классом menu
```
Имеющий определённый тег и класс 
```js
$('nav.menu') // выберем все элементы nav с классом .menu
```

### Children Nodes
```js
$('#div_for_img p');   //Все элементы в блоке   
$('#div_for_img > p'); //Элемент с 1м уровнем вложенности
```

<details> 
<summary> Выберем все элементы li, расположенные в #topnav </summary> 

```js
<ul id="topnav">
  <li></li> <!-- 1 -->
  <li> <!-- 2 -->
    <ul>
      <li></li> <!-- 3 -->
      <li></li> <!-- 4 -->
    </ul>
  </li>
  <li></li> <!-- 5 -->
</ul>

<script>
$('#topnav li') // веберет 1, 2, 3, 4 и 5 элемент
$('#topnav>li') // веберет 1, 2, 5 элемент
</script>
```
</details>


### Sibling Nodes
(рядом стоящие)

```js
$('#div_for_img + p'); //Соседний элемент
$('#div_for_img ~ p'); //Все соседние элементы
```
<details> 
<summary> Найдём все элементы .alert-warning, расположенные непосредственно после элементов .alert-danger </summary> 

```js
<section>
  <div class="alert-warning"></div> <!-- 1 -->
  <div class="alert-danger"></div>
  <div class="alert-warning"></div> <!-- 2 -->
  <div>
    <div class="alert-warning"></div> <!-- 3 -->
  </div>
  <div class="alert-warning"></div> <!-- 4 -->
  <div>
    <div class="alert-danger"></div> <!-- 5 -->
    <div class="alert-warning"></div> <!-- 6 -->
  </div>
</section>

<script>
$('.alert-danger + .alert-warning') // выберет 2 и 6 элемент
$('.alert-danger ~ .alert-warning') // выберет 2, 4 и 6 элемент
</script>
```
</details>
 

