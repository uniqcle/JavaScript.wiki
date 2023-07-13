```npm i @reduxjs/toolkit```

> ```toolkitRedux/counterReducer.js```

```js
import { createReducer, createAction } from '@reduxjs/toolkit'

const defaultState = {
    counter: 100
}

export const increaseAction = createAction('INCREASE')
export const decreaseAction = createAction('DECREASE')

export default createReducer(defaultState, {
    [increaseAction]: function (state, action) {
        state.counter = state.counter + action.payload
    },
    [decreaseAction]: function (state, action) {
        state.counter = state.counter - action.payload
    }
})
```

> ```toolkitRedux/usersReducer.js```

```js
import { createReducer, createAction } from '@reduxjs/toolkit'

const defaultState = {
    users: [
        { name: 'John', id: 1 },
        { name: 'Bob', id: 2 },
        { name: 'Peter', id: 3 }
    ]
}

export const addUserAction = createAction('ADD_USER')
export const deleteUserAction = createAction('DELETE_USER')
export const addManyUsersAction = createAction('ADD_MANY_USERS')

export default createReducer(defaultState, {
    [addUserAction]: function (state, action) {
        state.users.push(action.payload)
    },
    [deleteUserAction]: function (state, action) {
        const index = state.users.findIndex(user => user.id === action.payload)
        state.users.splice(index, 1)
    },
    [addManyUsersAction]: function (state, action) {
        state.users = [...state.users, ...action.payload]
    }
})
```

> ```toolkitRedux/index.js```

```js
import { combineReducers, configureStore } from '@reduxjs/toolkit'
import counterReducer from './counterReducer'
import usersReducer from './usersReducer'

const rootReducer = combineReducers({
    counter: counterReducer,
    users: usersReducer
})

export const store = configureStore({
    reducer: rootReducer
})
```

