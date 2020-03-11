## Creating Array
Литеральный способ
```javascript
// Создаем массив и присваиваем значения.
var colors; 
colors = ['белый', 'черный', 'пользовательский'];

// Отображаем первый элемент массива.
var el = document.getElementById('colors');
el.textContent = colors[0];

/* 
NOTE: textContent не работает в браузере IE8 и версии ниже
Вы можете использовать innerHTML, но возникает угроза безопасности сайта, как описано в книге:

el.textContent = colors[0];
*/
```
Конструктор массива
```javascript
// Создаем переменную и присваиваем ей имя.
// Сообщаем интерпретатору о создании массива.
// Указываем значения массива внутри скобок.
var colors = new Array('белый', 
                       'черный',
                       'пользовательский');

// Выводим первый элемент массива.
var el = document.getElementById('colors');
el.textContent = colors[0];

/* 
ПРИМЕЧАНИЕ: textContent не работает в браузере IE8 и версии ниже
Вы можете использовать innerHTML в строке 10, но возникает угроза безопасности сайта, как описано в книге:

el.innerHTML = colors[0];
*/
```
### Arrays of Objects and Objects in Arrays

Массивы - это особый тип объектов. Массив содержит множество взаимосвязанных пар "имя/значение" (как и любой обект), но ключом к каждому значению служит индекс. 

**Объект**

| Свойство  |     Значение    |   
|----------|:-------------:|  
| room1 :	| 420 |
| room2 :	| 460 |
| room3 :	| 230 |
| room4 :	| 620 |

```js
//В объекте сохраняется стоимость номеров в отеле. 
//Стоимость каждого является свойстовом объекта
costs = {
	room1: 420,
	room2: 460,
	room3: 230, 
	room4: 620
}; 
```

**Массив**

| Индекс  |     Значение    |   
|----------|:-------------:|  
| 0	| 420 |
| 1	| 460 |
| 2	| 230 |
| 3	| 620 |

```js
//Вместо имен свойств используются индексы
costs = [420, 460, 230, 620];
```
Допускается комбинировать объекты и массивы для создания сложных структур данных.

В массиве может храниться ряд объектов (причем массив запомнит порядок их следования). 

Объекты также способны содержать массивы, в качестве значений свойств. 

**Массивы в объекте**

Свойство любого объекта может содержать массив. Каждый элемент из гостиничного счета хранится в массиве отдельно. 
Для доступа к первой стоимости из room1 используется такой код
```costs.room1.items[0];```

| Свойство  |     Значение    |   
|----------|:-------------:|  
| room1 :	| 420 |
| room2 :	| 460 |
| room3 :	| 230 |
| room4 :	| 620 |

**Объекты в массиве**

Значением элемента в массиве может быть объект. 
```costs[2].phone```

| Индекс  |     Значение    |   
|----------|:-------------:|  
| 0	| {accom: 420, food: 40, phone: 10} |
| 1	| {accom: 460, food: 20, phone: 20} |
| 2	| {accom: 230, food: 0, phone: 0} |
| 3	| {accom: 620, food: 150, phone: 60} |

### Array Methods
```javascript
//length - кол-во элементов в массиве
var myArray = [34, 23, 54, 99]; 
var countArray = myArray.length;
document.write("Кол-во элементов на массиве "+countArray); 

//Метод добавления элементов в массив
var myArray = ["Андрей", "Кирилл", "Ксения", "Ирина"]; 
	myArray.push("Виктор"); //добавление в конец
	myArray.unshift("Алина");//добавление в начало
	myArray.pop();           //Удаление послед. элемента
	myArray.shift();         //Удаление элемента сначала
document.write("Имя последнего студента "+ myArray[myArray.length-1]); 

//Метод splice. Добавление, удаление, замена элементов в массиве
var myArray = ["Андрей", "Кирилл", "Ксения", "Ирина"]; 
	myArray.splice(2,1); //Удаление. 2 - с какого эл-та, 1 - кол-во элементов
	myArray.splice(2, 0, "Алина"); //Добавление. 2 - с какого эл-та, 0 - ничего не удаляем, что добавляем
	myArray.splice(3, 3, "Кирилл"); //Замена элементов 
document.write(myArray); 

//reverse() - реверс
var Names = ["Andrey", "Kirill", "Ksenya", "Alina", "Irina"]; 
document.write(Names.reverse()); 

//sort() - сортировка. Лучше для строк
var Names = ["Andrey", "Kirill", "Ksenya", "Alina", "Irina"]; 
document.write(Names.sort()); 

//join() - замена разделителя
var Names = ["Andrey", "Kirill", "Ksenya", "Alina", "Irina"]; 
document.write(Names.join(".")); 

//concat() - соединение массивов
var Names = ["Andrey", "Kirill", "Ksenya", "Alina", "Irina"]; 
var Surname = ["Anuchkin", "Klemenkova"]; 
var total = Names.concat(Surname); 
document.write(total); 

//slice() - вырезка из массива. Параметры (Start, [End]) (не включительно)
var Names = ["Andrey", "Kirill", "Ksenya", "Alina", "Irina"]; 
var happyNames = Names.slice(0,2); 
document.write(happyNames); 
```
Callback функции в работе с массивами
```javascript
var arr = [1, 2, 3, 4, 5];

arr.pop(); //Удаляет с конца
arr.push(6); //Добавляет в конец
arr.shift(); //Удаляет с начала
arr.unshift(0); //Добавляет в начало

// for(var i = 0; i< arr.length; i++){
//     console.log(arr[i]);
// }
//console.log(arr); 

arr.forEach(function(item, i, arr){
    console.log('Элемент ' + i + ' в массиве ('+ arr + ' )' + ' равен ' + item); 
}); 

let massive = [11, 12, 13, 14, 15]; 
for(let key in massive){
    console.log(key); 
}

let massive = [11, 12, 13, 14, 15]; 
for(let key of massive){
    console.log(key); 
}
```
## Object Map
```https://itchief.ru/javascript/associative-arrays```