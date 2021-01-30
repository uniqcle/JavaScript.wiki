* Object prototype
  - [Changing native prototypes](https://github.com/uniqcle/JavaScript/wiki/Prototypes#changing-native-prototypes) 
  - [Comparing prototypes of objects](https://github.com/uniqcle/JavaScript/wiki/Prototypes#comparing-prototypes-of-objects)
  - [Iterating Instance and Prototype Members](https://github.com/uniqcle/JavaScript/wiki/Prototypes#iterating-instance-and-prototype-members)
  - [Borrowing from prototypes](https://github.com/uniqcle/JavaScript/wiki/Prototypes#borrowing-from-prototypes)
* [Property Descriptors](https://github.com/uniqcle/JavaScript/wiki/Prototypes#property-descriptors)

## Object prototype

```js
// Every object (except the root object) has a prototype (parent). 
// To get the prototype of an object:
Object.getPrototypeOf(obj); 
```

```js
// Constructors have a "prototype" property. It returns the object 
// that will be used as the prototype for objects created by the constructor. 
Object.prototype === Object.getPrototypeOf({})
Array.prototype === Object.getPrototypeOf([])

// All objects created with the same constructor will have the same prototype. 
// A single instance of this prototype will be stored in the memory. 
const x = {};
const y = {};
Object.getPrototypeOf(x) === Object.getPrototypeOf(y); // returns true 

// Any changes to the prototype will be immediately visible to all objects 
// referencing this prototype. 

// When dealing with large number of objects, it's better to put their
// methods on their prototype. This way, a single instance of the methods
// will be in the memory. 
Circle.prototype.draw = function() {}
```

Методы хранятся в прототипах (```Array.prototype```, ```Object.prototype```, ```Date.prototype```, ```Function.prototype```, ```Promise.prototype``` и т.д.).

```js
let arr = [1,2,3]

arr.__proto__ === Array.prototype              // true
arr.__proto__.__proto__ === Object.prototype   // true
arr.__proto__.__proto__.__proto__              // null на вершине иерархии
```

> Chaining

```
arr->Array.prototype->Object.prototype
```

Примитивы также хранят свои методы в прототипах объектов-обёрток: ```Number.prototype```, ```String.prototype```, ```Boolean.prototype```. Только у значений ```undefined``` и ```null``` нет объектов-обёрток.

```
// In Chrome, you can inspect "__proto__" property. But you should 
// not use that in the code. 
```

### Changing native prototypes 

```js
const person = new Object({
    name: 'Andrey', 
    age: 25, 
    greet: function(){
        console.log('Hello'); 
    } 
}); 

Object.prototype.sayHello = function(){
    console.log('Hello, friend');
}

const lena = Object.create(person); 
lena.name = 'Elena'; 

const str = 'Im string'; // str = new String('Im string')
```

<details>
<summary> Circle </summary>

```js
function Circle(radius){
    //instance members
    this.radius = radius; 
    this.move = function(){
        console.log('move'); 
    }
 
}

//prototype members
Circle.prototype.draw = function(){
    this.move();
    console.log( 'draw ' + this.radius )
}

Circle.prototype.toString = function(){
    console.log('Overwrited string method ' + this.radius )
}

const circle1 = new Circle(3); 
const circle2 = new Circle(4); 

circle1.draw(); 
```

</details>

<details>
<summary> multiBy </summary>

```js
const array = [1, 2, 3, 4, 5];

// function multiBy(arr, n){
//     return arr.map(function(i){
//         return i*n; 
//     })
// }
// console.log(multiBy(array, 2)); 

// метод становится доступен для всех массивов
Array.prototype.mutliBy = function(n){
    return this.map(function(i){
        return i*n
    })
}
```

</details>

### Comparing prototypes of objects

```js
Object.getPrototypeOf(x) === Object.getPrototypeOf(y);  //true/false

//deprecated. Only for debugging
x.__proto__ === y.__proto__
```

### Iterating Instance and Prototype Members 

```js
//Iterating members props
console.log( Object.keys(circle) )

//Iterating prototype props
for( let prop in circle )
    console.log( prop )

console.log( circle.hasOwnProperty('radius') ); //true/false
```

### Borrowing from prototypes

```js
let obj = {
  0: "Hello",
  1: "world!",
  length: 2,
};

obj.join = Array.prototype.join;

alert( obj.join(',') ); // Hello,world!
```

## Property Descriptors 
```js
// To get the attributes of a property:
Object.getOwnPropertyDescriptor(obj, 'propertyName');
```

```js
let person = {name: 'Mosh'}; 
```

> None propps and methods defined in ObjectBase is visible. 

```js
for(let key in person)
    console.log( key )

console.log( Object.keys( person ) );  

let objectBase = Object.getPrototypeOf(person); //возвращает прототип
let descriptor = Object.getOwnPropertyDescriptor(objectBase, 'toString') //возвращает дескриптор св-ва

/*
console.log( descriptor )
configurable: true //can delete this member if we want
enumerable: false 
value: ƒ toString()
writable: true  //overwrite method
*/
```

> To set the attributes for a property

```js
Object.defineProperty(obj, 'propertyName', {
    configurable: false,    // cannot be deleted
    writable: false,
    enumerable: false
});
```

<details>
<summary>Set Property Descriptors </summary>

```js
Object.defineProperty(person, 'name', {
    writable: false, 
    enumarable: false, 
    configurable: false
})

person.name = 'John Doe'; 
delete person.name; 

console.log(person.name)
console.log( Object.keys(person) )
```

</details>