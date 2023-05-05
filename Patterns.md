<details>
<summary> pattern module </summary>

```js
let counter = (function () {

    let counter = 0;

    function getCounter() {
        return counter;
    }

    function setCounter(num) {

        if (Number.isInteger(num)) {
            if (num > 0) {
                counter = num
            } else {
                alert('Число должно быть больше 0')
            }

        } else {
            alert('Введите число!')
        }

    }

    function increase() {
        counter++;
    }

    function decrease() {
        counter--
    }

    return {
        increase,
        decrease,
        getCounter,
        setCounter,
    }

})()

//let number = +prompt('Введите число', '')
counter.setCounter(10);
counter.increase();
counter.increase();
counter.increase();
counter.decrease();
counter.getCounter(); // 12

console.log(counter.getCounter())
```

</details>


<details>
<summary> pattern MVC </summary>

```html
<script src="./model.js" type="module"></script>
<script src="./view.js" type="module"></script>
<script src="./controller.js" type="module"></script>
```

> ```model.js```

```js
export default {
    counter: 0,
    increase: function () {
        this.counter += 1;
    },
    decrease: function () {
        this.counter -= 1;
    },
    reset: function () {
        this.counter = 0;
    }
}
```

> ```view.js```

```js
export default {
    input: document.querySelector('#input'),

    update: function (counter) {
        this.input.value = counter
    }
}
```

> ```controller.js```

```js
import model from './model.js'
import view from './view.js'

const btnMinus = document.querySelector('#btnMinus');
const btnReset = document.querySelector('#btnReset');
const btnPlus = document.querySelector('#btnPlus');

view.update(model.counter);

btnPlus.addEventListener('click', function () {
    model.increase();
    view.update(model.counter)
})

btnMinus.addEventListener('click', function () {
    model.decrease();
    view.update(model.counter)
})

btnReset.addEventListener('click', function () {
    model.reset();
    view.update(model.counter)
})
```

</details>

