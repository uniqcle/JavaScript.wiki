* [```class```](https://github.com/uniqcle/JavaScript/wiki/ES6-Classes#class)
* [Static methods](https://github.com/uniqcle/JavaScript/wiki/ES6-Classes#static-methods)
* [Private members using ```Symbol()```](https://github.com/uniqcle/JavaScript/wiki/ES6-Classes#private-members-using-symbol)
* [Private members using ```new WeakMap()```](https://github.com/uniqcle/JavaScript/wiki/ES6-Classes#private-members-using-new-weakmap)
* [Getters/Setters in ES6](https://github.com/uniqcle/JavaScript/wiki/ES6-Classes#getterssetters-in-es6)
* [Inheritance](https://github.com/uniqcle/JavaScript/wiki/ES6-Classes#inheritance)
* [Method Overriding](https://github.com/uniqcle/JavaScript/wiki/ES6-Classes#method-overriding)
* [CommonJS Modules](https://github.com/uniqcle/JavaScript/wiki/ES6-Classes#commonjs-modules)
* [ES6 Modules](https://github.com/uniqcle/JavaScript/wiki/ES6-Classes#es6-modules)

### ```class```

```js
class Animal{
    static legs = 'ANIMAL'; 

    constructor(options){
        this.name = options.name, 
        this.age = options.age, 
        this.hasTail = options.hasTail, 
        this.draw = function(){}
    }
    // These methods will be added to the prototype. 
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

### Static methods

```js
class Circle{
    constructor(radius){
        this.radius = radius
    }

    draw(){
        console.log('draw')
    }

    static parse(str){
        const radius = JSON.parse(str).radius; 
        return new Circle(radius)
    }
}

const circle = Circle.parse('{"radius": 1}'); 
//const c = new Circle(3)
console.log( circle ); 
```

### Private members using ```Symbol()```

```js
// Using symbols to implement private properties and methods
const _power = Symbol(); 
const _getPower = Symbol(); 

class CoffeeMachine{

    constructor(power){
        // "Kind of" private property
        this[_power] = power; 
        console.log('Создана кофемашина с мощностью ' + this[_power] )
    }

    // "Kind of" private method 
    [_getPower](){
        return this[_power]; 
    }

    cfpower() {
        console.log('Мощность кофемашины ' + this[_getPower]() )
    }
}


const cf = new CoffeeMachine(200); 
```

> Не наследуются скрытые свойства 

```js
class SuperCoffeeMachine extends CoffeeMachine{
    power(){
        console.log( [_hide]() )
    }
}

const cf = new CoffeeMachine(200)
const scf = new SuperCoffeeMachine(300)
```

### Private members using ```new WeakMap()```

```js
// using WeakMaps to implement private properties and methods
const _power = new WeakMap(); 
const _hide = new WeakMap();

class CoffeeMachine{
    
    constructor(power){
        //member
        _power.set(this, power); 
        // method
        _hide.set(this, ()=>{
            console.log('hiding...', this)
        });
    }

    power(){
        console.log( _power.get(this) )
        //Вызов private метода
        _hide.get(this)(); 
    }
}

const cf = new CoffeeMachine(200)
```

> Setting some props and methods

```js
const _privateProps = new WeakMap(); 

class CoffeeMachine{
    
    constructor(power){
        // set props and methods 
        _privateProps.set(this, {
            power: power, 
            hide: ()=> {
                console.log('hiding...')
            }
        }); 
    }

    power(){
        //call private prop
        return _privateProps.get(this).power;
    }

    show(){
        //call private method
        _privateProps.get(this).hide()
    }
}

const cm = new CoffeeMachine(500)
```

> WeakMaps give us better protection than symbols. There is no way to access private members implemented using WeakMaps from the outside of an object. 

### Getters/Setters in ES6

```js
const _power = new WeakMap(); 

class CoffeeMachine{

    constructor(watt){
        _power.set(this, watt)
    }

    get power(){
        return  _power.get(this); 
    }

    set power(watt){
        if(watt < 0 ) throw new Error('Invalid value'); 
        _power.set(this, watt)
    }
 
}

const cm = new CoffeeMachine(500); 
cm.power; 
```

### Inheritance
```js
class Shape{
    constructor(color){
        this.color = color; 
    }

    draw(){
        console.log('draw')
    }
}

class Circle extends Shape{
    constructor(color, radius){
        // To call the base constructor 
        super(color);   
        this.radius = radius;
    }

    move(){
        this.draw(); 
    }
}

c = new Circle('black', 5); 
```

### Method Overriding

```js
class Shape{
    move(){
        console.log('move shape')
    }
}

class Circle extends Shape{
    move(){
        // Call the base method 
        super.move(); 
        console.log('move circle')
    }
}

const c = new Circle(); 
```

<details>
<summary> Stack </summary>

```js
const _items = new WeakMap();

class Stack {
    constructor() {
        _items.set(this, []);
    }

    push(value){
        let items = _items.get(this)
        items.push(value);
    }

    pop(){
        let items = _items.get(this)
        items.pop();
    }

    peep(){
        let items = _items.get(this)
        return items[ items.length - 1 ];
    }

    get count(){
        let items = _items.get(this)
        return items.length;
    }

}

const stack = new Stack();
```

</details>

### CommonJS Modules

> Module

```js
const _radius = new WeakMap();

class Circle{
    constructor(radius){
        _radius.set(this, radius)
    }

    get radius() {
        return _radius.get(this);
    }

    draw(){
        console.log( `Радиус окружности ${_radius.get(this)}` )
    }
}

module.exports = Circle;
//module.exports.Circle = Circle;
//module.exports.Square = Square;
```

> require module

```js
 //Common JS format is used in Node
const Circle = require('./circle')

const circle = new Circle(34);
circle.draw();
```

### ES6 Modules

> ```index.html```

```html
...
<script type = "module" src = "script.js"></script>
...
```

> ```circle.js```

```js
const _radius = new WeakMap();

export class Circle{
    constructor(radius){
        _radius.set(this, radius)
    }

    get radius() {
        return _radius.get(this);
    }

    draw(){
        console.log( `Радиус окружности ${_radius.get(this)}` )
    }
}
```

> ```script.js```

```js
import {Circle} from './circle.js';

const circle = new Circle(10)
circle.draw();
```