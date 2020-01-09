Типы данных: ```числовые```, ```строковые```, ```логические```, ```массивы```, ```объекты```, ```null```, ```undefined```

### Использование переменной для хранения числа
```javascript
// Создаем три переменные для хранения нужных данных.
var price;
var quantity;
var total;

// Присваиваем значения переменным price и quantity.
price = 5;
quantity = 14;
// Вычисляем стоимость, перемножая значения переменных price и quantity.
total = price * quantity;

// Берем элемент с идентификатором cost.
var el = document.getElementById('cost');
el.textContent = total + ' ₽';

/* 
ПРИМЕЧАНИЕ: textContent не работает в браузере IE8 и версии ниже
Вы можете использовать innerHTML, но возникает угроза безопасности сайта, как описано в книге:
el.innerHTML = '$' + total;
*/
```
### Использование переменной для хранения строки
```javascript
// Создаем переменные для хранения имени и текста сообщения.
var username;
var message;

// Присваиваем значения этим переменным.
username = 'Катерина';
message = 'Взгляни на мир';

// Получаем элемент с идентификатором name.
var elName = document.getElementById('name');
// Заменяем содержимое этого элемента.
elName.textContent = username;

// Получаем элемент с идентификатором note.
var elNote = document.getElementById('note');
// Заменяем содержимое этого элемента.
elNote.textContent = message;
```
### Использование кавычек внутри строки
```javascript
// Создаем переменные для хранения имени и текста сообщения.
var title; 
var message;

// Присваиваем значения этим переменным.
title = '"Специальное" предложение';
message = '<a href=\"sale.html\">25% скидка!</a>';

// Получаем элемент с идентификатором title.
var elTitle = document.getElementById('title');
// Заменяем содержимое этого элемента.
elTitle.textContent = title;

// Получаем элемент с идентификатором note.
var elNote = document.getElementById('note');
// Заменяем содержимое этого элемента.
elNote.innerHTML = message;

/* 
NOTE: textContent не работает в браузере IE8 и версии ниже
Вы можете использовать innerHTML, но возникает угроза безопасности сайта, как описано в книге:
elTitle.innerHTML = title;

innerHTML используется в строке 17 исключительно для добавления разметки (не просто текста)
*/
```
### Использование переменной для хранения логического значения
```javascript
// Создаем переменные и присваиваем им значения
var inStock;
var shipping;
inStock = true;
shipping = false;

// Получаем элемент с идентификатором stock
var elStock = document.getElementById('stock');
// Присваиваем классу имя - значение переменной inStock
elStock.className = inStock;

// Получаем элемент с идентификатором shipping
var elShip = document.getElementById('shipping');
// Присваиваем классу имя - значение переменной shipping
elShip.className = shipping;
```
### Сокращенная запись переменных
```javascript
// МЕТОД 1
var price = 5;
var quantity = 14;
var total = price * quantity;

// МЕТОД 2
var price, quantity, total;
price = 5;
quantity = 14;
total = price * quantity;
 

// МЕТОД 3
var price = 5, quantity = 14;
var total = price * quantity;
```
> Если ключ. слово ```var``` не используется, то переменная объявляется в глобальной области видимости. (Всегда следует использовать ```var```)

