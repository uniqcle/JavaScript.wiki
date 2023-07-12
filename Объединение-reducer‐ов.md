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