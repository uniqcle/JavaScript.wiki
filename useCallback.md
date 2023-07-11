Проблема запуска в ф-ии в родит. компоненте, при каждом рендере. 

> Родительский компонент

```js
// проблема
const [counter1, setCounter1] = useState(0)
const [counter2, setCounter2] = useState(10);

const increase1 = () => setCounter1(prev => prev + 1);
const increase2 = () => setCounter2(prev => prev + 1);

// ф-ия выполняется при каждом рендере и записывается в константу
const increaseOn100 = () => {
    return counter2 + 100
}

 return (<>
      <ChildComponent increaseOn100={increaseOn100} />
```

> Дочерний компонент 

```js
const ChildComponent = ({ increaseOn100 }) => {
    const [value, setValue] = useState(null)

    useEffect(() => {
        console.log('child component useEffect run')
        setValue(increaseOn100())
    }, [increaseOn100])

    return (<> {value} ...
```

<details>
<summary> Подробный код </summary> 

```js
import { useState, useCallback } from 'react'
import ChildComponent from './ChildComponent';

const UseCallback = () => {
    const [counter1, setCounter1] = useState(0)
    const [counter2, setCounter2] = useState(10);

    const increase1 = () => setCounter1(prev => prev + 1);
    const increase2 = () => setCounter2(prev => prev + 1);

    // как сделать так, чтобы ф-ия не запускалась тогда когда не нужно?
    const increaseOn100 = () => {
        return counter2 + 100
    }

    return (<>
        <div className="container">
            <h2>Counter 1: {counter1}</h2>
            <button onClick={increase1}>increase</button>

            <hr />
            <h2>Counter 2: {counter2}</h2>
            <button onClick={increase2}>increase</button>

            <hr />
            <h2>Counter 2: { } </h2>

            <ChildComponent increaseOn100={increaseOn100} />

        </div>
    </>);
}

export default UseCallback;
```

> ```ChildComponent```

```js
import { useState, useEffect } from 'react'

const ChildComponent = ({ increaseOn100 }) => {
    const [value, setValue] = useState(null)

    useEffect(() => {
        console.log('child component useEffect run')
        setValue(increaseOn100())
    }, [increaseOn100])

    return (<>
        <div>
            Child Component Counter2 + 100 = {value}
        </div>
    </>);
}

export default ChildComponent;
```

</details>

Для этого есть хук ```useCallback```. Он очень похож на ```useMemo```, но с разницей в том, что ```useMemo``` запоминает результат вычисления ф-ии и возвращает результат. А хук ```useCallback``` запоминает ф-ию. 

> родительский компонент 

```js
// с зависиомстью, когда эту ф-ию нужно воссоздавать снова. Т.е он видит, что 
// counter2 не поменялась и остается все той же. И не создается заного 
const increaseOn100 = useCallback(() => {
    return counter2 + 100
}, [counter2])
...
<ChildComponent increaseOn100={increaseOn100} />
```

> дочерний компонент 

```js
// и useEffect в дочернем комп. не реагирует на нее. 
useEffect(() => {
    console.log('child component useEffect run')
    setValue(increaseOn100())
}, [increaseOn100])
```

<details>
<summary> Подробный код с useCallback </summary> 

> ```index.jsx```

```js
import { useState, useCallback } from 'react'
import ChildComponent from './ChildComponent';

const UseCallback = () => {
    const [counter1, setCounter1] = useState(0)
    const [counter2, setCounter2] = useState(10);

    const increase1 = () => setCounter1(prev => prev + 1);
    const increase2 = () => setCounter2(prev => prev + 1);

    // решение
    // с зависиомстью, когда эту ф-ию нужно воссоздавать снова. Т.е он видит, что 
    // counter2 не поменялась и остается все той же. И не создается заного 
    const increaseOn100 = useCallback(() => {
        return counter2 + 100
    }, [counter2])

    return (<>
        <div className="container">
            <h2>Counter 1: {counter1}</h2>
            <button onClick={increase1}>increase</button>

            <hr />
            <h2>Counter 2: {counter2}</h2>
            <button onClick={increase2}>increase</button>

            <hr />
            <h2>Counter 2: { } </h2>

            <ChildComponent increaseOn100={increaseOn100} />

        </div>
    </>);
}

export default UseCallback;
```

> ```ChildComponent.js```

```js
import { useState, useEffect } from 'react'

const ChildComponent = ({ increaseOn100 }) => {
    const [value, setValue] = useState(null)
    // и useEffect в дочернем комп. не реагирует на нее. 
    useEffect(() => {
        console.log('child component useEffect run')
        setValue(increaseOn100())
    }, [increaseOn100])

    return (<>
        <div>
            Child Component Counter2 + 100 = {value}
        </div>
    </>);
}

export default ChildComponent;
```

</details>
