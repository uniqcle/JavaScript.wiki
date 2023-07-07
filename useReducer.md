```js
// 3 отдельные ф-ии для работы с состоянием. ```useState``` хорош, для какого-то одного состояния. 
const [left, setLeft] = useState(0)
const [right, setRight] = useState(0)

const increaseLeft = () => setLeft(prev => prev + 1)
const increaseRight = () => setRight(prev => prev + 1)
const increaseBoth = () => {
    increaseLeft();
    increaseRight();
}
```

> ```useReducer``` полезен, когда при одном действии нужно изменять несколько элементов состояний (общее состояние), если есть действия, кот. меняют неск. состояний. В данном случае одна ф-я reducer, кот. в зависимости от того что нужно сделать будет изменять состояние. 

```js
import { useReducer } from 'react'

const UseReducer = () => {

    // 2. Описываем reducer
    // 1м агрументом ф-ия, кот. будет изменять наше состояние. 
    // 2м аргументом. Объект с первичным состоянием. 
    // state - состояние, кот. описали в useReducer
    // action - то действие, кот. будет присходить над состоянием
    const reducer = (state, action) => {
        switch (action.type) {
            case 'LEFT':
                // возвращаем новый объект состояния
                return {
                    ...state,
                    counterLeft: state.counterLeft + 1
                }

            case 'RIGHT':
                return {
                    ...state,
                    counterRight: state.counterRight + 1
                }

            case 'BOTH':
                return {
                    counterLeft: state.counterLeft + 1,
                    counterRight: state.counterRight + 1
                }

            default:
                return state
        }
    }

    // 1. Инициализируем useReducer
    // возвращает первонач. стейт
    // и dispatch ф-ия, для запуска reducer'а
    const [state, dispatch] = useReducer(reducer, {
        counterLeft: 0,
        counterRight: 20
    })

    return (<>
         <h5>{state.counterLeft}</h5>
         <h5>{state.counterRight}</h5>

         {/* 3. запускаем dispatch с объектом, кот. приходит как action в reducer */}
         <button onClick={() => { dispatch({ type: 'LEFT' }) }} >Left</button>
         <button onClick={() => { dispatch({ type: 'BOTH' }) }} >Both</button>
        <button onClick={() => { dispatch({ type: 'RIGHT' }) }} >Right</button>
    </>);
}

export default UseReducer;
```