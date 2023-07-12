```useMemo``` используется для того, чтобы запомнить к-л высчитываемое значение, кот. высчитывать очень долго, ресурсоемкое. И чтобы каждый раз эту ф-ию не вычислять. Можно вопспользоаться ```useMemo```. Он запомнит результат вычисления ф-ии и будет его отдавать не запуская ф-ию. 

```useMemo``` запомнит возвращаемое значение и будет его возращать, а не рассчитывать его занаго. 

Используется очень похоже на ```useEffect```

```js
// только 1 раз, при первичном рендере
const counter2x2 = useMemo(() => {
    // то значение, кот. вернет ф-ия будет момоизировано (запомнено)
    // и не будет расчитываться повторно
    // useMemo запомнил то значение, кот. здесь
    return multiply(counter2);
}, []);
```

```js
// каждый раз при рендере компонента
const counter2x2 = useMemo(() => {
    return multiply(counter2);
});
```

```js
// 1й раз при рендере, а также при изминении зависимости
const counter2x2 = useMemo(() => {
    return multiply(counter2);
}, [counter2]); // Используй useMemo, но при 1м рендере и при изменении только counter2, возвращай результат ф-ии
```

```js
import { useState, useMemo } from 'react'

function multiply(num) {
    console.log('multiply...')
    for (let i = 0; i <= 10000000; i++) { }
    return num * 2
}

const UseMemo = () => {
    const [counter1, setCounter1] = useState(0)
    const [counter2, setCounter2] = useState(10);

// 1й раз при рендере, а также при изминении зависимости
const counter2x2 = useMemo(() => {
// то значение, кот. вернет ф-ия будет момоизировано (запомнено)
// и не будет расчитываться повторно
// useMemo запомнил то значение, кот. здесь
    return multiply(counter2);
}, [counter2]);

    const increase1 = () => setCounter1(prev => prev + 1);
    const increase2 = () => setCounter2(prev => prev + 1);

    return (<>
        <div className="container">
            <h2>Counter 1: {counter1}</h2>
            <button onClick={increase1}>increase</button>

            <hr />
            <h2>Counter 2: {counter2}</h2>
            <button onClick={increase2}>increase</button>

            <hr />
            <h2>Counter 2x2: {counter2x2} </h2>

        </div>
    </>);
}

export default UseMemo;
```