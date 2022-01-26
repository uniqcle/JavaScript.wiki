### Redux Architecture

```js
//store
{
  categories: [], //slice
  products: [],   //slice
  cart: {}, 
  user: {}
}
```
```js
function reducer(store){
  //return updated store
  const updated = {...store}
}
```
```npm i redux@4.0```

### Designing the store

```js
[
    {
        id: 1, 
        description: "...", 
        resolved: false
    }, 
    {...},
    {...},
]
```

### Defining the Actions

```js
{
  type: "bugAdded", 
  payload: {
    description: "..."
  }
}

{
  type: "bugRemoved", 
  payload: {
    id: 1
  }
}
```
### Creating a Reducer

> if/else

```js
let lastId = 0;
// [] array of bugs

export default function reducer(state = [], action) {
    if (action.type === 'bugAdded') {
        return [
            ...state,
            {
                id: ++lastId,
                description: action.payload.description,
                resolved: false
            }
        ]
    }
    else if (action.type === 'bugRemoved')
        return state.filter(bug => bug.id !== action.payload.id)

    return state;
}
```

> switch/case

```js
//import { BUG_ADDED, BUG_REMOVED } from './actionTypes'
import * as actions from './actionTypes'

let lastId = 0;
// [] array of bugs

function reducer(state = [], action) {

    switch (action.type) {
        case actions.BUG_ADDED:
            return [
                ...state,
                {
                    id: ++lastId,
                    description: action.payload.description,
                    resolved: false
                }
            ]

        case actions.BUG_REMOVED:
            return state.filter(bug => bug.id !== action.payload.id)

        default:
            return state;
    }
}

export default reducer; 
```

> action types

```js
export const BUG_ADDED = "bugAdded"
export const BUG_REMOVED = "bugRemoved"
```

### Creating the Store
```js
import { createStore } from 'redux'
import reducer from './reducer'

const store = createStore(reducer);

export default store; 
```
### Dispatching Actions

```js
import store from './store'
import * as actions from './actionTypes'

const unsubscribe = store.subscribe(() => {
    console.log("Store changed! ", store.getState())
});

store.dispatch({
    type: actions.BUG_ADDED,
    payload: {
        description: "Bug1"
    }
})

unsubscribe();

store.dispatch({
    type: actions.BUG_REMOVED,
    payload: {
        id: 1
    }
})

console.log(store.getState())
```

### Subscribing to the Store

```js
import store from './store'

const unsubscribe = store.subscribe(() => {
    console.log("Store changed! ", store.getState())
});

store.dispatch({
    type: "bugAdded",
    payload: {
        description: "Bug1"
    }
})

unsubscribe();

store.dispatch({
    type: "bugRemoved",
    payload: {
        id: 1
    }
})

console.log(store.getState())
```
### Action Creators

```js
import * as actions from './actionTypes'

export const bugAdded = description => ({
    type: actions.BUG_ADDED,
    payload: {
        description
    }
})

/*
export function bugAdded(description) {
    return {
        type: actions.BUG_ADDED,
        payload: {
            description
        }
    }
}
*/

export function bugRemoved(id) {
    return {
        type: actions.BUG_REMOVED,
        payload: {
            id
        }
    }
}
```
> Calling

```js
import store from './store'
import { bugAdded, bugRemoved } from './actions';

const unsubscribe = store.subscribe(() => {
    console.log("Store changed! ", store.getState())
});

store.dispatch(bugAdded("Bug 1"))

unsubscribe();

store.dispatch(bugRemoved(1))

console.log(store.getState())
```