### Создание массива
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
### Методы работы с массивами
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