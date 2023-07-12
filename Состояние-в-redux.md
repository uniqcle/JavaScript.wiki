### Базовая работа

> ```index.jsx```

```js
import { createStore } from 'redux'
import { Provider } from 'react-redux'

//1. Default state
const defaultState = {
    counter: 1
}

//2. Ф-ия reducer. Ф-ия, кот. меняет объект состояния. 
// state - состояние
// action = {type: 'название действия', payload: 'к-л данные'} то действие, кот. хотим совершить
const reducer = (state = defaultState, action) => {

    switch (action.type) {
        case 'INCREASE':
            return { ...state, counter: state.counter + action.payload }
        case 'DECREASE':
            return { ...state, counter: state.counter - action.payload }
        default:
            return state
    }
}

//3. Создаем store
const store = createStore(reducer);

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(

    <Provider store={store}>
        <App />
    </Provider>
```

> ```App.js```

```js
import { useDispatch, useSelector } from 'react-redux'

function App() {
  // Достаем из состояние приложеня state.counter
  const counter = useSelector(state => state.counter)
  const dispatch = useDispatch();

  const increase = (value) => {
    dispatch({ type: 'INCREASE', payload: value })
  };

  const decrease = (value) => {
    dispatch({ type: 'DECREASE', payload: value })
  };

  return (
    <div className='App'>
      <h1>{counter}</h1>
      <button onClick={() => decrease(Number(prompt()))}>Уменьшить</button>
      <button onClick={() => increase(Number(prompt()))}>Увеличить</button>
...
```