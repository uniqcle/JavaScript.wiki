```npm i @reduxjs/toolkit```

> ```reduxToolkitSlice\tableNameReducer.js```

```js
import { createSlice } from '@reduxjs/toolkit'

const tableNameSlice = createSlice({
    name: 'tableName',
    initialState: {
        tableName: ''
    },
    reducers: {
        setTableNameAction(state, action) {
            state.tableName = action.payload
        }
    }
})

export default tableNameSlice.reducer;
export const { setTableNameAction } = tableNameSlice.actions; 
```

> ```reduxToolkitSlice\usersReducer.js```

```js
import { createSlice } from '@reduxjs/toolkit';

const usersSlice = createSlice({
    name: 'users',
    initialState: {
        users: []
    },
    reducers: {
        getUsersAction(state, action) {
            state.users = [...state.users, ...action.payload]
        },

        addUserAction(state, action) {
            state.users.push(action.payload)
        },

        deleteUserAction(state, action) {
            const index = state.users.findIndex(user => user.id === action.payload)
            state.users.splice(index, 1)
        }
    }
})

export default usersSlice.reducer;
export const { getUsersAction, addUserAction, deleteUserAction } = usersSlice.actions;
```

> ```reduxToolkitSlice\index.js```

```js
import { combineReducers, configureStore } from '@reduxjs/toolkit';
import tableNameReducer from './tableNameReducer';
import usersReducer from './usersReducer'

const rootReducer = combineReducers({
    tableName: tableNameReducer,
    users: usersReducer
})

export const store = configureStore({
    reducer: rootReducer
})
```

> ```index.js```

```js
...
import { Provider } from 'react-redux';
import { store } from './reduxToolkitSlice'

import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(

  <Provider store={store}>
    <App />
  </Provider>
```

> ```App.js```

```js
...

import { useDispatch, useSelector } from 'react-redux';
import { setTableNameAction } from './reduxToolkitSlice/tableNameReducer'
import { getUsersAction, addUserAction, deleteUserAction } from './reduxToolkitSlice/usersReducer'

function App() {
  const dispatch = useDispatch();

  /* table name */
  const tableName = useSelector(state => {
    return state.tableName.tableName
  })

  const setTableName = (name) => {
    dispatch(setTableNameAction(name))
  }

  /* users */
  const users = useSelector(state => state.users.users)

  const getUsers = (e) => {
    e.preventDefault();
    return function (dispatch) {
      fetch('https://jsonplaceholder.typicode.com/users')
        .then(res => {
          return res.json()
        })
        .then(data => dispatch(getUsersAction(data)))
    }
  }

  const addUser = (e) => {
    e.preventDefault();

    return function (dispatch) {
      fetch('https://jsonplaceholder.typicode.com/users/1')
        .then(res => {
          return res.json()
        })
        .then(data => {
          const user = {
            ...data,
            id: Date.now()
          }
          dispatch(addUserAction(user))
        })
    }
  }

  const deleteUser = (id) => {
    dispatch(deleteUserAction(id))
  }


  return (
    <>

      <div className="container">
        <Router>
          <Nav />

          <div className="App">
            <Routes>
              <Route path="/" element={<Main
                tableName={tableName}
                setTableName={setTableName}
                getUsers={getUsers}
                addUser={addUser}
              />} />
              <Route path="/table" element={
                <Table
                  tableName={tableName}
                  users={users}
                  deleteUser={deleteUser}
                />} />

            </Routes>
          </div>
        </Router>
...
```

> ```Main.js```

```js
...
const Main = ({ tableName, setTableName, getUsers, addUser }) => {
    const dispatch = useDispatch();

    return (<>
        <form >

            <div className="mb-3">
                <label htmlFor="exampleInputEmail1" className="form-label">Название таблицы</label>
                <input onChange={e => setTableName(e.target.value)} value={tableName} type="text"
...
            <button onClick={e => dispatch(addUser(e))} className="btn btn-primary">Добавить 1 пользователя</button>
            <button onClick={e => dispatch(getUsers(e))} className="btn btn-primary">Добавить пользователей</button>
        </form>
...
```

> ```Table.js```

```js
const Table = ({ tableName, users, deleteUser }) => {
    const showUsers = () => {
        return users.map(user => {
            return (
                <tr key={user.id} onClick={() => deleteUser(user.id)}>
                    <th scope="row">1</th>
                    <td>{user.name}</td>
                    <td>{user.email}</td>
                    <td>{user.id}</td>
                </tr>
            )
        })
    }

    return (<>

        <table className="table">
            <caption>{tableName}</caption>
...
```

<details>
<summary> полный код </summary> 

> ```index.js```

```js
import React from 'react';
import ReactDOM from 'react-dom/client';

import { Provider } from 'react-redux';
import { store } from './reduxToolkitSlice'

import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(

  <Provider store={store}>
    <App />
  </Provider>

);
```

> ```reduxToolkitSlice/tableNameReducer.js```

```js
import { createSlice } from '@reduxjs/toolkit'

const tableNameSlice = createSlice({
    name: 'tableName',
    initialState: {
        tableName: ''
    },
    reducers: {
        setTableNameAction(state, action) {
            state.tableName = action.payload
        }
    }
})

export default tableNameSlice.reducer;
export const { setTableNameAction } = tableNameSlice.actions; 
```

> ```reduxToolkitSlice/usersReducer.js```

```js
import { createSlice } from '@reduxjs/toolkit';

const usersSlice = createSlice({
    name: 'users',
    initialState: {
        users: []
    },
    reducers: {
        getUsersAction(state, action) {
            state.users = [...state.users, ...action.payload]
        },

        addUserAction(state, action) {
            state.users.push(action.payload)
        },

        deleteUserAction(state, action) {
            const index = state.users.findIndex(user => user.id === action.payload)
            state.users.splice(index, 1)
        }
    }
})

export default usersSlice.reducer;
export const { getUsersAction, addUserAction, deleteUserAction } = usersSlice.actions;
```


</details>
