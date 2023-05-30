### ES6 Modules

> ```index.html```

```html
...
<script type = "module" src = "main.js"></script>
...
```

> ```user.js``` экспортируем

```js
// экспорт каждого метода
export default class User {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
}

export function printName(user) {
    console.log(`User's name is : ${user.name}`)
}

export function printAge(user) {
    console.log(`User's age is: ${user.age}`)
}

// или вариант экспорта в конце, по-дефолту класс. 
export default User; 
export {printName, printAge}
```

> ```main.js``` импортируем

> 1й вариант, с переименованием

```js
import User from './user.js'                     // импорт по дефолту
import { printName as justPrintName, printAge } from './user.js'

const user = new User('Bob', 33)

justPrintName(user);
printAge(user)
```

> 2й вариант. В одру строчку

```js
import User, { printName as justPrintName, printAge } from './user.js';
const user = new User('Bob', 33)

justPrintName(user);
printAge(user)
```

> 3й вариант. Если одни ф-ии, например

```js
import * as functions from './user.js';

const user = {
    name: 'Bob',
    age: 33
}

functions.printName(user);
functions.printAge(user)
```


<details>
<summary> CommonJS Modules </summary>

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

</details>

