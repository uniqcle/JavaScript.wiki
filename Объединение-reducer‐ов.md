<details>
<summary> src/store/counterReducer.js </summary>

```js
//1. Default state
const defaultState = {
    counter: 1
}

//2. Ф-ия reducer. Ф-ия, кот. меняет объект состояния. 
// state - состояние
// action = {type: 'название действия', payload: 'к-л данные'} то действие, кот. хотим совершить
export const counterReducer = (state = defaultState, action) => {

    switch (action.type) {
        case 'INCREASE':
            return { ...state, counter: state.counter + action.payload }
        case 'DECREASE':
            return { ...state, counter: state.counter - action.payload }
        default:
            return state
    }
}
```

</details>

<details>
<summary> src/store/usersReducer.js </summary>

```js
const defaultState = {
    users: []
}

export const usersReducer = (state = defaultState, action) => {
    switch (action.type) {
        default:
            return state;
    }
}
```

</details>

<details>
<summary> src/store/index.js </summary>

```js
import { combineReducers, createStore } from 'redux'
import { counterReducer } from './counterReducer'
import { usersReducer } from './usersReducer'

const rootReducer = combineReducers({
    count: counterReducer,
    users: usersReducer
})

export const store = createStore(rootReducer)
```

</details>

<details>
<summary> src/index.js </summary>

```js
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import { createStore } from 'redux'
import { Provider } from 'react-redux'
import { store } from './store'

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(

    <Provider store={store}>
        <App />
    </Provider>
);
```

</details>

<details>
<summary> src/App.js </summary>

```js
import { useState } from 'react';
import './App.css';
import { useDispatch, useSelector } from 'react-redux'

function App() {
  // Достаем из состояние приложеня state.counter
  const counter = useSelector(state => {
    console.log(state)
    return state.count.counter
  })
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
    </div>
  );
}

export default App;
```

</details>