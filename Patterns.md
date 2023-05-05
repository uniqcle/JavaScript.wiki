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

</detail>