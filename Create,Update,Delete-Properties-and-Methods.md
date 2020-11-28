### Литеральная нотация
Литеральная нотация - простейший и наиболее популярный способ создания объектов. 
```js
// Создаем объект
var hotel = {
	name: 'Тула', 
	rooms: 42,
	booked: 12, 

	checkAvailability(){
		return this.rooms-this.booked; 
	}
}; 
```
> В методе checkAvailability ключевое слово ```this``` применяется для указания того, что метод использует свойство rooms и books этого объекта. 

**Доступ к свойствам и методам**
> Такой синтаксис можно использовать для добавления свойств и методов к любому созданному вами объекту. Вне зависимости как он создан
```js
// Доступ к свойства или методам объекта осуществляется при помощи точечной нотации. 
var hotelName = hotel.name; 
var roomsFree = hotel.checkAvailability(); 

// Также доступ к свойства возможен при помощи квадратных скобок. 
var hotelName = hotel['name']; 

//Добавление или обновление
hotel.name = 'Наутилус';
// или
hotel['name'] = 'Пляж';

//Удаление свойств
delete hotel.name; 

//Очистка свойств
hotel.name = '';

//Добавление метода
hotel.checkAvailable = function(){
   return this.rooms-this.booked;
};
``` 
#### Пример создание объектов при помощи литеральной нотации
```js
// Создаем объект
var hotel = {
  name : 'Тула',
  rooms : 40,
  booked : 25,
  checkAvailability : function() {
    return this.rooms - this.booked; // Указываем слово "this", так как внутри функции
	}
};

// Обновляем HTML
var elName = document.getElementById('hotelName'); // Получаем элемент
elName.textContent = hotel.name;                   // Обновляем HTML со свойством объекта

var elRooms = document.getElementById('rooms');    // Получаем элемент
elRooms.textContent = hotel.checkAvailability();   // Обновляем HTML со свойством объект
```
### Нотация конструктора
```js
var hotel = new Object(); 

hotel.name = 'Пляж'; 
hotel.rooms = 70; 
hotel.booked = 12; 

hotel.checkAvailable = function(){
	return this.rooms-this.booked; 
}; 
```

### Создание нескольких объектов с помощью функции конструктора 

Функция в качестве шаблона для создания объектов
```js
function Hotel(hotel, rooms, booked){
	this.name = hotel;
	this.rooms = rooms; 
	this.booked = booked; 

	this.checkAvailable = function(){
		return this.rooms - this.booked; 
	}
}
```
Создание экземпляра объекта с помощью функции конструктора
```js
var quayHotel = Hotel('Тула', 50, 20);
var parkHotel = Hotel('Пляж', 45, 15);  
```
#### Пример создания объектов и доступ к ним при помощи нотации конструктора
```js
// Создаем шаблон для объектов отелей
function Hotel(name, rooms, booked) {
  this.name = name;
  this.rooms = rooms;
  this.booked = booked;
  this.checkAvailability = function() {
    return this.rooms - this.booked;
  };
}


// Создаем два объекта отелей
var quayHotel = new Hotel('Тула', 40, 25);
var parkHotel = new Hotel('Пляж', 120, 77);


// Обновляем HTML-контент страницы
var details1 = quayHotel.name + ', свободно номеров: ';
    details1 += quayHotel.checkAvailability();
var elHotel1 = document.getElementById('hotel1');
elHotel1.textContent = details1;

var details2 = parkHotel.name + ', свободно номеров: ';
    details2 += parkHotel.checkAvailability();
var elHotel2 = document.getElementById('hotel2');
elHotel2.textContent = details2;
```
### Добавление и удаление свойств
```js
// Создаем объект
var hotel = {
  name : 'Пляж',
  rooms : 120,
  booked : 77
};

hotel.gym = true;
hotel.pool = false;
delete hotel.booked;

// Обновляем HTML
var elName = document.getElementById('hotelName'); // Получаем элемент
elName.textContent = hotel.name;                   // Обновляем HTML со свойством объекта

var elPool = document.getElementById('pool');      // Получаем элемент
elPool.className = hotel.pool;                     // Обновляем HTML со свойством объекта

var elGym = document.getElementById('gym');        // Получаем элемент
elGym.className = hotel.gym;                       // Обновляем HTML со свойством объекта
```

### Prototype

С помощью него мы расширяем объекты

```js
const person = new Object({
    name: 'Andrey', 
    age: 25, 
    greet: function(){
        console.log('Hello'); 
    } 
}); 
// Создание прототипа
Object.prototype.sayHello = function(){
    console.log('Hello, friend');
}

const lena = Object.create(person); 
lena.name = 'Elena'; 

const str = 'Im string'; // str = new String('Im string')
```

```js
//Пример
const array = [1, 2, 3, 4, 5];

// function multiBy(arr, n){
//     return arr.map(function(i){
//         return i*n; 
//     })
// }
// console.log(multiBy(array, 2)); 

Array.prototype.mutliBy = function(n){
    return this.map(function(i){
        return i*n
    })
}
```
