* Creating Object ([```Literal Notation```](https://github.com/uniqcle/JavaScript/wiki/Object#literal-notation), [```Factory Function```](https://github.com/uniqcle/JavaScript/wiki/Object#factory-function), [```Constructor```](https://github.com/uniqcle/JavaScript/wiki/Object#constructor) )
* [Class](https://github.com/uniqcle/JavaScript/wiki/Object#class)
* [```Object.create()```](https://github.com/uniqcle/JavaScript/wiki/Object#objectcreate)
* Properties/Methods
  - [Adding/Updating/Deleting Props](https://github.com/uniqcle/JavaScript/wiki/Object#addingupdatingdeleting-props)
  - [Enumarating props in an object](https://github.com/uniqcle/JavaScript/wiki/Object#enumarating-props-in-an-object)
  - [Cloning an object](https://github.com/uniqcle/JavaScript/wiki/Object#cloning-an-object)
  - [Private Props/Methods](https://github.com/uniqcle/JavaScript/wiki/Object#private-propsmethods)
  - [Getters/Setters](https://github.com/uniqcle/JavaScript/wiki/Object#getterssetters)
  - [Setting the attributes](https://github.com/uniqcle/JavaScript/wiki/Object#setting-the-attributes)
  - [Iterating Instance and Prototype Members](https://github.com/uniqcle/JavaScript/wiki/Object#iterating-instance-and-prototype-members)  

## Creating Object 

### Literal Notation 

> The simplest way to create an object

```js
const circle = {
    radius: 1, 
    location: {
        x: 1, 
        y: 2
    }, 
    draw: function(){
        console.log('draw')
    }, 
    draw_es6(){    //ES 6
        return this.radius - this.location.y
    }
}; 

circle.draw_es6(); 
```
 
<details>
<summary>Literal Notation Example </summary>
 
```js
var hotel = {
  name : 'Тула',
  rooms : 40,
  booked : 25,
  checkAvailability : function() {
    return this.rooms - this.booked; // Указываем слово "this", так как внутри функции
	}
};

// Update HTML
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
        location: {
            x: 1, 
            y: 2
        }, 
        draw: function(){
            console.log('draw')
        }, 
        draw_es6(){     //ES6
            return this.radius + this.location.x; 
        }
    }
}

const circle = createCircle(1); 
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
<summary> Creating objects with Contructor Function </summary>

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

> Functions are Objects

```js
const Circle1 = new Function('radius', `
this.radius = radius; 
this.draw = function(){
    console.log('drawing')
}
`); 

const circle1 = new Circle1(1); 

console.log(circle1)
```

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

> In JavaScript, functions are objects. They have properties and methods. 

```js
Circle.name; 
Circle.length;
Circle.constructor; // returns Function()
Circle.call({}, 1); // to call the Circle function 
Circle.apply({}, [1]);
```

```
// Value types are copied by their value, reference types are copied by their reference. 
// Value types in JavaScript are: String, Number, Boolean, Symbol, undefined and null
// Reference types are: Object, Function and Array 
```

### Adding/Updating/Deleting Props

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
```

### Enumarating props in an object

```js
// for in
for(let key in circle){
    if(typeof circle[key] !== 'function')
        console.log(key, circle[key])
}

//for of for iterable array
for(let key of Object.keys(circle)){
    console.log(circle[key])
}

//for of, entry. key - value
for(let entry of Object.entries(circle)){
    console.log(entry)
}
// exists in an object
if('radius' in circle) console.log('yes')

let keys = Object.keys(circle); 
if('draw' in circle)
    console.log('Circle has a draw function')
```

### Cloning an object

> deprecated

```js
const circle = new Circle(2);
const another = {}

for(let key in circle){
    another[key] = circle[key]
}
```

> Object.assing(target, source) копирование значений всех собственных перечисляемых свойств из исходных объектов в целевой объект.

```js
const circle = new Circle(2); 
 
const another = Object.assign({}, circle); 

//adding props
const another = Object.assign({
    color: 'yellow'
}, circle); 
```

> spread operator
```js
const another = {...circle}; 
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

### Private Props/Methods

```js
function Circle(radius){
    let color = 'red';         //private variable
    
    let compute = function(){ //private function
        return color;         // use private varilable
    }; 

    this.draw = function(){
        return compute();            //call private function
    }
}

const circle = new Circle(1); 

 console.log(circle.draw()); 
```

### Getters/Setters

> To define a getter/setter use ```Object.defineProperty()``` (with Object function)

```js
function Circle(radius){
    let color = 'green'; 

    let computeValue = function(){   //private function
        return color;               //call private variable
    }

    this.defaultLocation = { x: 1, y: 2 }; 
    this.draw = function(){
        console.log( computeValue() )   //call private function
    }; 

    Object.defineProperty(this, 'defaultLocation', {
        get: function(){
            return defaultLocation; 
        }, 
        set: function(value){
            if( (value.x !== 1) || (value.y !== 2) )
                throw new Error('Invalid defaultLocation')
            defaultLocation = value; 
        }
    }); 

}

const circle = new Circle(1)
//circle.defaultLocation = { x: 3, y: 4}  //Invalid defaultLocation
circle.defaultLocation = {x : 1, y: 2}    // { x: 1, y: 2 }

console.log( circle.defaultLocation )
```

> Keyword ```get```/```set``` with literal notation

```js
const person = {
    name: 'Andrey', 
    lastName: 'Anuchkin', 
    fullName: function(){
        return this.name + ' ' + this.lastName
    }, 
    get fullNameSample() { //ES 6
        return this.name + ' ' + this.lastName; 
    }, 
    set fullNameSample(value){
        const parts = value.split(' '); 
        this.name = parts[0]; 
        this.lastName = parts[1]
    }
}; 

console.log( `${person.name} ${person.lastName}`); 

person.fullNameSample = 'John Doe'; // set

console.log (person.fullNameSample );  // get
```

<details>
<summary>Stopwatch</summary>

```js
function Stopwatch(){
    let startTime, endTime, running, duration = 0; 
    
    this.start = function(){
        if( running ) 
            throw new Error('Stopwatch has already started')

        running = true; 
        startTime = new Date(); 

    }
    this.stop = function(){
        if(!running)
            throw new Error('Stopwatch has not been started' ); 

        running = false; 
        endTime = new Date(); 
        const seconds = ( endTime.getTime() - startTime.getTime() ) / 1000;
        duration += seconds;          
    }
    this.reset = function(){
        duration = 0; 
        startTime = null; 
        endTime = null; 
        running = false; 
    }

    Object.defineProperty(this, 'duration', {
        get: function(){
            return duration; 
        }
    }); 
}
 
    const sw = new Stopwatch(); 
    sw.start()
```

</details>

### Setting the attributes 

```js
// To get the attributes of a property:
Object.getOwnPropertyDescriptor(obj, 'propertyName');

configurable: true //can delete this member if we want
enumerable: false 
value: ƒ toString()
writable: true
```
> To set the attributes for a property

```js
Object.defineProperty(obj, 'propertyName', {
    configurable: false,    // cannot be deleted
    writable: false,
    enumerable: false
});

person.name = 'John Doe'; //false
delete person.name;       //false
Object.keys(person)       //false
```


### Iterating Instance and Prototype Members 

```js
// To get the own/instance properties:
Object.keys(obj);

// To get all the properties (own + prototype): 
for (let key in obj) {}

circle.hasOwnProperty('radius'); //true/false
```
