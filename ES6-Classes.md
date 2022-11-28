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