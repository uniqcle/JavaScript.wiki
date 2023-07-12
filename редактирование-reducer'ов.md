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