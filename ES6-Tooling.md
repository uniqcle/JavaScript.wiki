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

