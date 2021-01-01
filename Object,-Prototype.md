## Creating Object 

### Literal Notation 

Простейший и наиболее популярный способ создания объектов. 

```js
var hotel = {
	name: 'Тула', 
	rooms: 42,
	booked: 12, 

	checkAvailability(){
		return this.rooms-this.booked; 
	}
}; 
```

<details>
<summary> Example Object Literals </summary>

```js
const circle = {
    radius: 1, 
    location: {
        x: 1, 
        y: 1
    }, 
    draw: function(){
        console.log('draw. Location ' + this.location.x )
    }
}

circle.draw(); 
```
</details>


<details>
<summary>Пример создание объектов при помощи литеральной нотации</summary>
 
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

</details>


### Factory Function

```js
function createCircle(radius){
    return { 
        radius,  
        draw: function(){
            console.log('draw'); 
        }
    }
 
}

const circle = createCircle(2); 
```

### Constructor 

```js
var hotel = new Object(); 

hotel.name = 'Пляж'; 
hotel.rooms = 70; 
hotel.booked = 12; 

hotel.checkAvailable = function(){
	return this.rooms-this.booked; 
}; 
```

### Constructor Function 

```js
function Circle(radius){
    this.radius = radius; 
    this.draw = function(){
        console.log('drawing...')
    }
}

const another = new Circle(3); 
```

<details>
<summary>Создание нескольких объектов с помощью функции конструктора </summary>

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

</details>

<details>
<summary>Пример создания объектов и доступ к ним при помощи нотации конструктора</summary>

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

</details>

### Class

```js
class Animal{
    static legs = 'ANIMAL'; 

    constructor(options){
        this.name = options.name, 
        this.age = options.age, 
        this.hasTail = options.hasTail
    }

    voice(){
        console.log('Im animal'); 
    }  
}

const animal = new Animal({
    name: 'Dog', 
    age: 2, 
    hasTail: true
}); 

```

<details>
<summary> class Cat extends Animal </summary>

```js
class Cat extends Animal{
    static type = "CAT"; 

    constructor(options){
        super(options); // Вызов родительского конструктора
        this.color = options.color; 
    }

    voice(){
        super.voice(); // Вызов родительского метода voice()
        console.log('Мяу'); 
    }

    get ageInfo() {
        return this.age * 7;
    }

    set ageInfo(newAge){
        return this.age = newAge; 
    }
}

const cat = new Cat({
    name: 'Vasya', 
    age: 7, 
    hasTail: true, 
    color: 'black'
}); 

cat.voice(); 
console.log(Cat.type);  
```

</details>

<details>
<summary> Class Component </summary>

```js
class Component{
    constructor(selector){
        this.$el = document.querySelector(selector)
    }

    hide(){
        this.$el.style.display = 'none'
    }

    show(){
        this.$el.style.display = 'block'
    }
}

class Box  extends Component{
    constructor(options){
        super(options.selector); 

        console.log(options)

        this.$el.style.width = this.$el.style.height = options.size + 'px'; 
        this.$el.style.background = options.color; 
    }


}

const box1 = new Box({
    selector: '#box1', 
    size: 100, 
    color: 'red'
}); 

const box2 = new Box(
    {
        selector: '#box2', 
        size: 200, 
        color: "blue"
    }
); 


class Circle extends Box{
    constructor(options){
        super(options); 

        this.$el.style.borderRadius = '50%'
    }
}

const c = new Circle({
    selector: '#circle', 
    size: 90, 
    color: 'green'
})
```

</details>

### ```Object.create()```

```js
const person = Object.create(
    { // Объект прототипа
        calculateAge(){
            console.log('Age: ', new Date().getFullYear() - this.birthYear )
        }
    }, 
    // Свой свойства
    {
        name: {
            value: 'Maks', 
            enumerable: true, 
            writable: true, 
            configurable: true // возможность удалять delete person.name

        }, 
        birthYear: {
            value: 1993, 
            enumerable: false,
            writable: false, 
            configurable: false
        }, 
        age: {
            get(){
                return new Date().getFullYear() - this.birthYear 
            }, 
            set(value){ 
                console.log('Set age ', value)
            }
        }
    }
); 

console.log(person.age); 

for(let key in person){
    if(person.hasOwnProperty(key)){  // Чтоб не пробегаться по прототипу
        console.log('Key: ', key, person[key])
    }
}
```


## Properties/Methods

```js
function Circle(radius){
    this.radius = radius; 
    this.draw = function(){
        console.log('I draw')
    }
}
let circle = new Circle(10); 
//adding/updating
circle.location = {value: 10}
circle['location'] = {value: 11}

propName = 'location'; 
circle[propName] = {value: 12}

delete circle.location; 


//enumarating properties in an object
for(let key in circle){
    if(typeof circle[key] !== 'function')
        console.log(key, circle[key])
}
//another way
let keys = Object.keys(circle); 
if('draw' in circle)
    console.log('Circle has a draw function')
```


<details>
<summary>Обновляем HTML</summary>

```js
var elName = document.getElementById('hotelName'); // Получаем элемент
elName.textContent = hotel.name;                   // Обновляем HTML со свойством объекта

var elPool = document.getElementById('pool');      // Получаем элемент
elPool.className = hotel.pool;                     // Обновляем HTML со свойством объекта

var elGym = document.getElementById('gym');        // Получаем элемент
elGym.className = hotel.gym;                       // Обновляем HTML со свойством объекта
```

</details>



<details>
<summary>Доступ к свойствам и методам</summary>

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

</details>



## Prototype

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
