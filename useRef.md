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
