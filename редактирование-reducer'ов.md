### Удаление

> ```App.js```

```js
const users = useSelector(state => state.users.users)
...
const deleteUser = (id) => {
  dispatch({ type: 'DELETE_USER', payload: id })
}

const showUsers = () => {
  return users.map(user => {
    return (
      <div key={user.id} onClick={() => { deleteUser(user.id) }}>{user.name}</div>
    )
  })
}

...
{users.length > 0 ? showUsers() : <h3>Нет пользователей</h3>}
```

> ```userReducer.js```

```js
const defaultState = {
    users: [
        { name: 'John', id: 1 },
        { name: 'Bob', id: 2 },
        { name: 'Peter', id: 3 }
    ]
}

export const usersReducer = (state = defaultState, action) => {
    switch (action.type) {
        case 'DELETE_USER': 
            return {
                ...state, 
                users: [...state.users.filter(user => {
                    return user.id !== action.payload
                })]
            }
        default:
            return state;
    }
}
```

<details>
<summary> полный код </summary> 

> ```index.js```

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

> ```App.js```

```js
import { useState } from 'react';
import './App.css';
import { useDispatch, useSelector } from 'react-redux'

function App() {
  // Достаем из состояние приложеня state.counter
  const counter = useSelector(state => {
    return state.count.counter
  })
  const users = useSelector(state => state.users.users)

  const dispatch = useDispatch();

  const increase = (value) => {
    dispatch({ type: 'INCREASE', payload: value })
  };

  const decrease = (value) => {
    dispatch({ type: 'DECREASE', payload: value })
  };

const deleteUser = (id) => {
  dispatch({ type: 'DELETE_USER', payload: id })
}

const showUsers = () => {
  return users.map(user => {
    return (
      <div key={user.id} onClick={() => { deleteUser(user.id) }}>{user.name}</div>
    )
  })
}

  return (
    <div className='App'>
      <h1>{counter}</h1>
      <button onClick={() => decrease(Number(prompt()))}>Уменьшить</button>
      <button onClick={() => increase(Number(prompt()))}>Увеличить</button>

      <hr />

      {users.length > 0 ? showUsers() : <h3>Нет пользователей</h3>}

    </div>
  );
}

export default App;
```

> ```store/counterReducer.js```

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

> ```store/usersReducer.js```

```js
const defaultState = {
    users: [
        { name: 'John', id: 1 },
        { name: 'Bob', id: 2 },
        { name: 'Peter', id: 3 }
    ]
}

export const usersReducer = (state = defaultState, action) => {
    switch (action.type) {
        case 'DELETE_USER': 
            return {
                ...state, 
                users: [...state.users.filter(user => {
                    return user.id !== action.payload
                })]
            }
        default:
            return state;
    }
}
```

> ```store/index.js```

```js
import { combineReducers, createStore } from 'redux'
import { counterReducer } from './counterReducer'
import { usersReducer } from './usersReducer'
import { composeWithDevTools } from 'redux-devtools-extension'

const rootReducer = combineReducers({
    count: counterReducer,
    users: usersReducer
})

export const store = createStore(rootReducer, composeWithDevTools())
```

</details>

### Добавление

> ```App.js```

```js
const addUser = (name) => {
    const user = {
      name: name,
      id: Date.now()
    }
    dispatch({ type: 'ADD_USER', payload: user })
  }
...
<button onClick={() => { addUser(prompt()) }}>Добавить пользователя</button>
```

> ```usersReducer.js```

```js
export const usersReducer = (state = defaultState, action) => {
    switch (action.type) {
    ...
        case 'ADD_USER':
            return {
                ...state,
                users: [...state.users, action.payload]
            }
        default:
            return state;
    }
}
```

<details>
<summary> полный код </summary> 

> ```index.js```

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

> ```App.js```

```js
import { useState } from 'react';
import './App.css';
import { useDispatch, useSelector } from 'react-redux'

function App() {
  // Достаем из состояние приложеня state.counter
  const counter = useSelector(state => {
    return state.count.counter
  })
  const users = useSelector(state => state.users.users)

  const dispatch = useDispatch();

  const increase = (value) => {
    dispatch({ type: 'INCREASE', payload: value })
  };

  const decrease = (value) => {
    dispatch({ type: 'DECREASE', payload: value })
  };


  /* users */

  const deleteUser = (id) => {
    dispatch({ type: 'DELETE_USER', payload: id })
  }

  const showUsers = () => {
    return users.map(user => {
      return (
        <div key={user.id} onClick={() => { deleteUser(user.id) }}>{user.name}</div>
      )
    })
  }

  const addUser = (name) => {
    const user = {
      name: name,
      id: Date.now()
    }
    dispatch({ type: 'ADD_USER', payload: user })
  }

  return (
    <div className='App'>
      <h1>{counter}</h1>
      <button onClick={() => decrease(Number(prompt()))}>Уменьшить</button>
      <button onClick={() => increase(Number(prompt()))}>Увеличить</button>

      <hr />

      <button onClick={() => { addUser(prompt()) }}>Добавить пользователя</button>

      {users.length > 0 ? showUsers() : <h3>Нет пользователей</h3>}

    </div>
  );
}

export default App;
```

> ```counterReducer.js```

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

> ```usersReducer.js```

```js
const defaultState = {
    users: [
        { name: 'John', id: 1 },
        { name: 'Bob', id: 2 },
        { name: 'Peter', id: 3 }
    ]
}

export const usersReducer = (state = defaultState, action) => {
    switch (action.type) {
        case 'DELETE_USER':
            return {
                ...state,
                users: [...state.users.filter(user => {
                    return user.id !== action.payload
                })]
            }

        case 'ADD_USER':
            return {
                ...state,
                users: [...state.users, action.payload]
            }
        default:
            return state;
    }
}
```

> ```store/index.js```

```js
import { combineReducers, createStore } from 'redux'
import { counterReducer } from './counterReducer'
import { usersReducer } from './usersReducer'
import { composeWithDevTools } from 'redux-devtools-extension'

const rootReducer = combineReducers({
    count: counterReducer,
    users: usersReducer
})

export const store = createStore(rootReducer, composeWithDevTools())
```


</details>