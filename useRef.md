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