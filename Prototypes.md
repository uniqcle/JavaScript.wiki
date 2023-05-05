* [```{}.prototype.function```](https://github.com/uniqcle/JavaScript/wiki/Prototypes#prototypefunction)
* [Own Prototypical Inheritance](https://github.com/uniqcle/JavaScript/wiki/Inheritance#own-prototypical-inheritance)
* [Calling the Super Constructor](https://github.com/uniqcle/JavaScript/wiki/Inheritance#calling-the-super-constructor)
* [Intermediate Function Inheritance](https://github.com/uniqcle/JavaScript/wiki/Inheritance#intermediate-function-inheritance)
* [Overwriting](https://github.com/uniqcle/JavaScript/wiki/Inheritance#overwriting)
* [Polymorphism](https://github.com/uniqcle/JavaScript/wiki/Inheritance#polymorphism)
* [Composition](https://github.com/uniqcle/JavaScript/wiki/Inheritance#composition)
* [Mixins](https://github.com/uniqcle/JavaScript/wiki/Inheritance#mixins)

### ```{}.prototype.function```

> фабричная ф-ия

```js
let Person = function (name, age, job) {
    this.name = name;
    this.age = age;
    this.job = job;
}

Person.prototype.calculateAge = function () {
    console.log(2022 - this.age)
}

let john = new Person('John', 22, 'programmer')
```

> через ```Object.create()```

```js
const protoPerson = {
    calculateAge: function () {
        console.log(2022 - this.age)
    }
}

const john = Object.create(protoPerson, {
    age: { value: 22 }
});
```


<details>
<summary> Некоторые примеры </summary>

```js
//объект прототипа
const employeeProto = {
    strah: true,
    raiseSalary(addition) {
        this.salary = this.salary + addition;
    }
}

function createEmployee(name, salary) {
    const res = { name, salary }
    //привязка объекта к прототипу
    Object.setPrototypeOf(res, employeeProto);
    return res;
}


const and = createEmployee('Andrey', 100)
const kir = createEmployee('Kirill', 200)
```

</details>

### Own Prototypical Inheritance

> Circle->Shape->Object  

```js
function Shape(){}

Shape.prototype.duplicate = function(){
    console.log('duplicate')
}

//Circle.prototype = Object.create( Object.prototype ); //Object base
//Circle.prototype.constructor = Circle
//new Circle.prototype.constructor() = new Circle()
Circle.prototype = Object.create( Shape.prototype ); 
Circle.prototype.constructor = Circle; 

function Circle(radius){
    this.radius = radius; 
}

Circle.prototype.draw = function(){
    console.log('draw')
}

 
const s = new Shape(); 
const c = new Circle(2); 
```


### Calling the Super Constructor

```js
function Shape(color){
    this.color = color; 
}

Shape.prototype.duplicate = function(){
    console.log('duplicate')
}

Circle.prototype = Object.create( Shape.prototype ); 
Circle.prototype.constructor = Circle; 


function Circle(radius, color){
    
    Shape.call(this, color); 
    this.radius = radius; 

}

Circle.prototype.draw = function(){
    console.log('draw')
}

const c = new Circle(5, 'black'); 
```

### Intermediate Function Inheritance 

```js
//expending objects
function expend(Child, Parent){
    Child.prototype = Object.create( Parent.prototype ); 
    Child.prototype.constructor = Circle; 
}

//Parent Object
function Shape(color){
    this.color = color; 
}

Shape.prototype.duplicate = function(){
    console.log('duplicate')
}

//Expending Circle to Shape
expend(Circle, Shape); 

//Child Object
function Circle(radius, color){
    Shape.call( this, color )
    this.radius = radius; 
}

Circle.prototype.draw = function(){
    console.log('draw')
}

const c = new Circle(5, 'black')


//Child Object 
function Square(size, color){
    Shape.call(this, color); 
    this.size = size; 
}

expend(Square, Shape); 

const s = new Square(4, 'green')
```

### Overwriting

```js
function expend(Child, Parent){
    Child.prototype = Object.create( Parent.prototype ); 
    Child.prototype.constructor = Child; 
}

function Shape(color){
    this.color = color; 
}

Shape.prototype.duplicate = function(){
    console.log('duplicate shape')
}; 


function Circle(radius, color){
    this.radius = radius;

    Shape.call(this, color); 
}

Circle.prototype.draw = function(){
    console.log('draw')
}

expend(Circle, Shape); //first, circle inherites from shape

Circle.prototype.duplicate = function(){  //then, overwrite
    Shape.prototype.duplicate.call(this); //if wanna inherites code from shape...
    console.log('duplicate circle')
}


const c = new Circle(5, 'black')
```

<details>
<summary> HtmlElement->HtmlSelectElement </summary>

```js
function HtmlElement(){
    this.click = function(){
        console.log('clicked')
    }
}

HtmlElement.prototype.focus = function(){
    console.log('focused')
}

function HtmlSelectElement(elems = []){
    this.elems = elems; 

    this.addItem = function(elem){
        this.elems.push(elem)
    }

    this.removeItem = function(elem){
        this.elems.splice( this.elems.indexOf(elem), 1); 
    }
}

//HtmlSelectElement.prototype = Object.create( HtmlElement.prototype );
HtmlSelectElement.prototype = new HtmlElement(); 
HtmlSelectElement.prototype.constructor = HtmlSelectElement; 

const elem = new HtmlElement(); 
const sel = new HtmlSelectElement(); 
```

</details>

### Polymorphism

```js
function expend(Child, Parent){
    Child.prototype = Object.create( Parent.prototype ); 
    Child.prototype.constructor = Circle; 
}

function Shape(color){
    this.color = color; 
}

Shape.prototype.duplicate = function(){
    console.log('duplicate')
}

function Circle(radius, color){
    Shape.call(this, color)
    this.radius = radius; 
}

expend(Circle, Shape)

Circle.prototype.duplicate = function(){
    console.log('duplicate circle')
}


function Square(size, color){
    Shape.call(this, color); 
    this.size = size; 
}

Square.prototype.duplicate = function(){
    console.log('duplicate square')
}

const c = new Circle(4, 'black'); 
const s = new Square(5, 'red')

const forms = [
    new Circle(), 
    new Square()
]; 

//Polymorphism 
for(let form of forms ){
    form.duplicate(); 
}
```

<details>
<summary> HtmlElement, HtmlSelectElement, HtmlImageElement  </summary>

```js
function HtmlElement(){
    this.click = function(){
        console.log('clicked')
    }
}

HtmlElement.prototype.focus = function(){
    console.log('focused')
}

function HtmlSelectElement(items = []){
    this.items = items; 

    this.render = function(){

        return `<select>${this.items.map(item => {
                        return '<option>' + item + '</option>';
                    }).join('')}</select>`; 
    }
}

HtmlSelectElement.prototype = new HtmlElement(); 
HtmlSelectElement.prototype.constructor = HtmlElement; 

function HtmlImageElement(ref = ''){
    this.ref = ref; 

    this.render = function(){
        return `<img src = ${this.ref}>`
    }
}

HtmlImageElement.prototype = new HtmlElement();
HtmlImageElement.prototype.constructor = HtmlImageElement; 

const sel = new HtmlSelectElement([1,2,3,4,5]); 
const img = new HtmlImageElement('http://');

const elems = [
    console.log( new HtmlSelectElement([1, 2, 3, 4, 5]).render() ),
    console.log( new HtmlImageElement('http://').render() )
]; 
```

</details>

### Composition

<details>
<summary> Problem of multi inheritance </summary>

```js
class Programmer {
    
    constructor(name){
        this.name = name; 
    }

    code(){
        console.log(`${this.name} is coding...`)
    }
}

class Frontend extends Programmer {

    angular(){
        console.log(`${this.name} is coding angular...`)
    }
}

class Backend extends Programmer {
    nodejs(){
        console.log(`${this.name} is coding node js`)
    }
}

class FullStack extends Programmer{
    //...???
}

const prog = new Programmer('Alex'); 
const front = new Frontend('Max'); 
const back = new Backend('Mosh'); 
```

</details>

```js
//Base Class Programmer
function createProgrammer(name){
    const prog = {name}
    return {
        ...prog, 
        ...canCode(prog)
    }
}

function canCode({name}){
    return {
        code: () => console.log( `${name}  is coding...`)
    }
}

// Frontend
function createFrontend(name){
    const programmer = createProgrammer(name); 
    return {
        ...programmer, 
        ...canAngular(programmer), 
    }
}

function canAngular({name}){
    return {
        angular: ()=>console.log(`${name} is angular...`)
    }
}

//Backend
function createBackend(name){
    const programmer = createProgrammer(name); 
    return {
        ...programmer, 
        ...canNodeJs(programmer)
    }
}

function canNodeJs({name}){
    return {
        nodejs: () => console.log(`${name} is node js`)
    }
}

//FullStack 
function createFullStack(name){
    const programmer = createProgrammer(name); 
    return {
        ...programmer,
        ...canAngular(programmer), 
        ...canNodeJs(programmer)
    }
}


const programmer = createProgrammer('Alex'); 
const front = createFrontend('Max'); 
const back = createBackend('Mosh'); 
const full = createFullStack('Andrey'); 
```

### Mixins


> Don't create large inheritance hierarchies. 
> One level of inheritance is fine. 

> Use mixins to combine multiple objects 
>  and implement composition in JavaScript. 

```js
function mixin(target, ...sourse){
    // Copies all the properties from all the source objects 
    // to the target object. 
    Object.assign(target, ...sourse); 
}

const canEat = {
    eat: () => console.log('eating...')
}

const canWalk = {
    walk: ()=> console.log('walking...')
}

const canSwim = {
    swim: ()=>console.log('swimming...')
}

function Person(){}

function Fish(){}

// const p = Object.assign(Person.prototype, canEat, canWalk); 
// const f = Object.assign(Fish.prototype, canSwim, canEat )

mixin(Person.prototype, canEat, canWalk); 
mixin(Fish.prototype, canEat, canSwim)

const p = new Person(); 
const f = new Fish(); 
```
