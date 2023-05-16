* [объявление класса](https://github.com/uniqcle/JavaScript/wiki/ES6-Classes#%D0%BE%D0%B1%D1%8A%D1%8F%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D0%B0)
* [наследование](https://github.com/uniqcle/JavaScript/wiki/ES6-Classes#%D0%BD%D0%B0%D1%81%D0%BB%D0%B5%D0%B4%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5)
* [class expressions](https://github.com/uniqcle/JavaScript/wiki/ES6-Classes#class-expressions)
* [```module.exports```](https://github.com/uniqcle/JavaScript/wiki/ES6-Classes#commonjs-modules)
* [ES6 Modules](https://github.com/uniqcle/JavaScript/wiki/ES6-Classes#es6-modules)

### Объявление класса

<details>
<summary>ES5</summary>

```js
function PersonES5(name, yearOfBirth, job){
    this.name = name;
    this.yearOfBirth = yearOfBirth;
    this.job = job;
}

PersonES5.prototype.calculateAge = function(){
    var age = new Date().getFullYear() - this.yearOfBirth;
    console.log(age);
}

var johnES5 = new PersonES5("John", 1992, "Designer");
console.log(johnES5);
johnES5.calculateAge();
```

</details>

```js
//ES6
class PersonES6 {
    constructor(name, yearOfBirth, job){
        this.name = name;
        this.yearOfBirth = yearOfBirth;
        this.job = job;
    }
    // без запятых и без ";"

    calculateAge(){
        const age = new Date().getFullYear() - this.yearOfBirth;
        console.log(age);
    }

    static greeting(){
        console.log("Hello! How are you?");
    }
}

PersonES6.greeting();

const johnES6 = new PersonES6("John", 1992, "Designer");
console.log(johnES6);
johnES6.calculateAge();

// Для объявления классов не работает hoisting
// Классы могут содержать только методы, но не свойства
```

<details>
<summary> передача в конструктор объекта </summary>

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

</details>



### Наследование

<details>
<summary> ES5 </summary>

```js
// Сделаем наследование.
// Создаем класс Person.
// Далее создаем класс Athlete и наследуем его от класса Person.
// Создаем объект с помощью класса Athelete.

// ------------------------- ES5 --------------------------
function PersonES5 (name, yearOfBirth, job) {
    this.name = name;
    this.yearOfBirth = yearOfBirth;
    this.job = job;
}

PersonES5.prototype.calculateAge = function () {
    var age = new Date().getFullYear() - this.yearOfBirth;
    console.log(age);
}

function AthleteES5(name, yearOfBirth, job, olympicGames, medals){
    // Вызываем конструктор родительского класса
    // чтобы он сработал для нового объекта класса Athlete,
    // а не для класса Person
    PersonES5.call(this, name, yearOfBirth, job);

    this.olympicGames = olympicGames;
    this.medals = medals;
}

// Чтобы создать корректную цепочку прототипирования,
// необходимо использовать Object.create()
// Object.create позволяет нам вручную задать протип
// для создаваемого объекта
// И нам нужно в прототипе у класса AthleteES5
// установить прототип класса PersonES5. Чтобы они были соединены.
AthleteES5.prototype = Object.create(PersonES5.prototype);

AthleteES5.prototype.wonMedal = function(){
    this.medals++;
    console.log(this.medals);
}

var johnAthleteES5 = new AthleteES5("John", 1992, "athlete", "swimming", 10);
console.log(johnAthleteES5);

johnAthleteES5.calculateAge();
johnAthleteES5.wonMedal();
```

</details>

```js
// ES6
class PersonES6 {
    constructor(name, yearOfBirth, job) {
        this.name = name;
        this.yearOfBirth = yearOfBirth;
        this.job = job;
    }
    calculateAge() {
        const age = new Date().getFullYear() - this.yearOfBirth;
        console.log(age);
    }
}

class AthleteES6 extends PersonES6 {
    constructor(name, yearOfBirth, job, olympicGames, medals){
        super(name, yearOfBirth, job);
        this.olympicGames = olympicGames;
        this.medals = medals;
    }
    wonMedal() {
        this.medals++;
        console.log(this.medals);
    }
}

const johnAthleteES6 = new AthleteES6("John", 1992, "athlete", "swimming", 10);
console.log(johnAthleteES6);

johnAthleteES6.calculateAge();
johnAthleteES6.wonMedal();
```

<details>
<summary> расширение стандартных классов Array </summary>

```js
class ExtArray extends Array {
  clear() {
    return this.filter((el) => el);
  }
}
const arr = new ExtArray(3, null, 7, undefined, '');
console.log(arr.clear()); // [3, 7]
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


### class expressions

> "подмешиваем" функциональность в класс

```js
//Вовзращает ф-ию конструктор
const Employee = class {
    constructor(name, salary) {
        this.name = name;
        this.salary = salary;
    }

    raise(addition) {
        this.salary = this.salary + addition;
    }
}

const manager = new Employee('alex', 100)

//Можно написать методы, которые "подмешивают" некот. функциональность в класс. 
const withToString = Base => {
    return class extends Base {
        toString() {
            return `to string...`
        }
    }
}

//Вызовем, передав класс
const PersonStringEmployee = withToString(Employee)//новый класс
let person = new PersonStringEmployee('Andrey', 300)
```

<details>
<summary> возвращаем новый класс, расширенный от Base с указанной скидкой </summary>

```js
// класс присвоили переменной Drink
const Drink = class {
  constructor(price, discount = 1) {
    // округлим до двух знаков после запятой
    this.price = Math.round(price * discount * 100) / 100;
  }
}
// присвоим переменной juice созданный объект класса Drink
const juice = new Drink(1.25);
// функция, в которую будем передавать класс и скидку
const drinkWithDiscount = (Base, discount) => {
  // в качестве результата возвращаем новый класс, расширенный от Base с указанной скидкой
  return class extends Base {
    constructor(price) {
      super(price, discount);
    }
  }
}
// переменной Tea присвоим класс, который будет возвращать функция drinkWithDiscount
const Tea = drinkWithDiscount(Drink, 0.8);
// создадим объекты, являющиеся экземплярами класса Tea
const greenTea = new Tea(2);
const blackTea = new Tea(1.5);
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