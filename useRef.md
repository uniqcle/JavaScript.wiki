> ```useRef``` Используют для доступа к дом элементам

```js
const Component = () => {
    //1. назначаем имя для input
    const nameRef = useRef(null); 

    // 3. Начинаем работать с ним
    const selectName = () => {
        nameRef.current.focus();
        nameRef.current.value = "some..."
    }

    return (<>
            {/* // 2. Привязываем nameRef к input */}
            <input ref={nameRef} type="text" />
            <button onClick={selectName} className="btn btn-primary">select name</button>
    </>);
}

export default Component;
```

>  Когда меняем значение useRef ререндер не происходит. Например, нужно посчитать кол-во rerender'ов

```js
const [name, setName] = useState('');
const renderCount = useRef(1);

const changeName = e => {
    setName(e.target.value)
}

useEffect(() => {
    renderCount.current = renderCount.current + 1
})

return (<>
    {name}
    <input onChange={e => { changeName(e) }} />
    <p>{renderCount.current}</p>
</>);
```

> Также можно хранить предыдущее значение состояния. ```useRef``` не перерисовывает компонент при привязке значений. 

```js
...
const prevName = useRef('')

const changeName = e => {
    prevName.current = name; 
    setName(e.target.value)
}
...
```

### ```forwardRef```

```js
import { useEffect, useRef } from 'react'
import Input from '../Input'


const UseRef = () => {

    const firstInput = useRef(null)
    const secondInput = useRef(null)
    const buttonRef = useRef(null)

    useEffect(() => {
        //firstInput.current.focus();

    }, [])


    const firstKeyDown = e => {
        if (e.key === 'Enter') secondInput.current.focus();
    }

    const secondKeyDown = e => {
        if (e.key === 'Enter') buttonRef.current.focus();
    }


    return (<>

        <Input ref={firstInput} onKeyDown={firstKeyDown} placeholder="first input..." />
        <Input ref={secondInput} onKeyDown={secondKeyDown} placeholder="second input..." />

        <button ref={buttonRef} className="btn btn-primary">Submit</button>
    </>);
}

export default UseRef;
```

> ```Input```

```js
import React from 'react';

// оборачиваем в React.forwardRef и 2м аргументом передаем ref
const Input = React.forwardRef(({ onKeyDown, placeholder }, ref) => {
    return (<>
        <input
            ref={ref}
            onKeyDown={onKeyDown}
            type="text"
            placeholder={placeholder} />
    </>);
})

export default Input;
```

> или короткий вариант

```js
import { forwardRef } from 'react'


const Input = ({ onKeyDown, placeholder }, ref) => {
    return (<>
        <input
            ref={ref}
            onKeyDown={onKeyDown}
            type="text"
            placeholder={placeholder} />
    </>);
}


const forwardedRef = forwardRef(Input)

export default forwardedRef;
```
