> ```store/index.js```

```js
import { createStore, combineReducers, applyMiddleware } from 'redux'
import { cashReducer } from './cashReducer'
import { customerReducer } from './customerReducer'
import { composeWithDevTools } from 'redux-devtools-extension'
import thunk from 'redux-thunk'

const rootReducer = combineReducers({
    cash: cashReducer,
    customer: customerReducer
})

export const store = createStore(rootReducer, composeWithDevTools(applyMiddleware(thunk)))
```
> ```cashReducer.js```

```js
const defaultState = {
    cash: 0
}

export const cashReducer = (state = defaultState, action) => {
    switch (action.type) {
        case "ADD_CASH":
            return { ...state, cash: state.cash + action.payload }

        case "GET_CASH":
            return { ...state, cash: state.cash - action.payload }

        default: return state;
    }
}
```
> ```customerReducer.js```

```js
const defaultState = {
    customers: []
}

const ADD_CUSTOMER = "ADD_CUSTOMER"
const REMOVE_CUSTOMER = "REMOVE_CUSTOMERS"
const ADD_MANY_CUSTOMERS = "ADD_MANY_CUSTOMERS"

export const customerReducer = (state = defaultState, action) => {
    switch (action.type) {
        case ADD_MANY_CUSTOMERS:
            return { ...state, customers: [...state.customers, ...action.payload] }
        case ADD_CUSTOMER:
            return { ...state, customers: [...state.customers, action.payload] }

        case REMOVE_CUSTOMER:
            return { ...state, customers: state.customers.filter(customer => customer.id !== action.payload) }

        default: return state;
    }
}

export const addCustomerAction = payload => ({ type: ADD_CUSTOMER, payload })
export const removeCustomersAction = payload => ({ type: REMOVE_CUSTOMER, payload })
export const addManyCustomersAction = payload => ({ type: ADD_MANY_CUSTOMERS, payload })
```

> ```customers.js```

```js
import { addManyCustomersAction } from "../store/customerReducer"

export const fetchCustomers = () => {
    return dispatch => {
        fetch('https://jsonplaceholder.typicode.com/users')
            .then(response => response.json())
            .then(json => dispatch(addManyCustomersAction(json)))
    }
}
```

> ```index.js```

```js
import { useDispatch, useSelector } from 'react-redux';
import { addCustomerAction, removeCustomersAction } from './store/customerReducer'
import { fetchCustomers } from './asyncActions/customers';

function App() {
  const dispatch = useDispatch();
  const cash = useSelector(state => state.cash.cash)
  const customers = useSelector(state => state.customer.customers)

  const addCash = (cash) => {
    dispatch({ type: "ADD_CASH", payload: cash })
  }

  const getCash = (cash) => {
    dispatch({ type: "GET_CASH", payload: cash })
  }

  const addCustomer = name => {
    const customer = {
      name,
      id: Date.now()
    }
    dispatch(addCustomerAction(customer))
  }

  const removeCustomer = customer => {
    dispatch(removeCustomersAction(customer.id))
  }

  return (
    <div className="App">
      <div className="btns">
        <button onClick={() => addCash(Number(prompt()))}>Add cash</button>
        <button onClick={() => getCash(Number(prompt()))}>Get cash</button>
        <button onClick={() => addCustomer(prompt())}>Add Client</button>
        <button onClick={() => getCash(Number(prompt()))}>Remove Client</button>
        <button onClick={() => dispatch(fetchCustomers())}>Get Clients from DB</button>
      </div>
      <div className="cash">{cash}</div>
      {customers.length > 0 ?
        <div>
          {customers.map(customer =>
            <div onClick={() => removeCustomer(customer)}>{customer.name}</div>
          )}
        </div>
        :
        <div>
          Клиенты отсутствуют!
        </div>
      }
    </div>
  );
}

export default App;
```