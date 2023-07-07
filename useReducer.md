```js
// 3 отдельные ф-ии для работы с состоянием. 
const [left, setLeft] = useState(0)
const [right, setRight] = useState(0)

const increaseLeft = () => setLeft(prev => prev + 1)
const increaseRight = () => setRight(prev => prev + 1)
const increaseBoth = () => {
    increaseLeft();
    increaseRight();
}
```

> ```useReducer``` полезен, когда при одном действии нужно изменять несколько элементов состояний. Упорядочивание состояния. В данном случае одна ф-я reducer, кот. в зависимости от того что нужно сделать будет изменять состояние. 