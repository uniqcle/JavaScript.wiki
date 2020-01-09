### Создание объекта. Литеральная нотация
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
### Доступ к свойствам и методам 
```js
// Доступ к свойства или методам объекта осуществляется при помощи точечной нотации. 
var hotelName = hotel.name; 
var roomsFree = hotel.checkAvailability(); 

// Также доступ к свойства возможен при помощи квадратных скобок. 
var hotelName = hotel['name']; 
```
### Создание объектов при помощи литеральной нотации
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