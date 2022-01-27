```https://redux-toolkit.js.org/```

```npm i @reduxjs/toolkit@1.2.5```

### Creating and configure the store

> ```configureStore.js```

```js
import { configureStore } from '@reduxjs/toolkit'
import reducer from './bugs'

export default function () {
    return configureStore({
        reducer
    });
}
```

### Creating actions

> ```bugs.js```

```js
import { createAction } from '@reduxjs/toolkit'

//Action creators
export const bugAdded = createAction("bugAdded")
export const bugResolved = createAction("bugResolved")
export const bugRemoved = createAction("bugRemoved")

//Reducer
let lastId = 0;

function reducer(state = [], action) {

    switch (action.type) {
        case bugAdded.type:
            return [
                ...state,
                {
                    id: ++lastId,
                    description: action.payload.description,
                    resolved: false
                }
            ]

        case bugRemoved.type:
            return state.filter(bug => bug.id !== action.payload.id)

        case bugResolved.type:
            return state.map(bug =>
                bug.id !== action.payload.id ? bug : { ...bug, resolved: true }
            )

        default:
            return state;
    }
}

export default reducer; 
```

<details>
<summary> redux toolkit заменяет стандартный actions redux </summary>

```js
import { createAction } from '@reduxjs/toolkit'

const bugUpdated = createAction("bugUpdated")
console.log(bugUpdated({ id: 1 }))

//Action types
const BUG_ADDED = "bugAdded"
const BUG_REMOVED = "bugRemoved"
const BUG_RESOLVED = "bugResolved"

//Action creators
export const bugAdded = description => ({
    type: BUG_ADDED,
    payload: {
        description
    }
})
...
/*
{type: 'bugUpdated', payload: {…}}
payload: {id: 1}
type: "bugUpdated"
[[Prototype]]: Object
*/ 
```

</details>

> ```index.js```

```js
import configureStore from './store/configureStore'
import * as actions from './store/bugs'

const store = configureStore();

store.subscribe(() => {
    console.log('subscribe...')
})

store.dispatch(actions.bugAdded({ description: "bugging 1" }))
store.dispatch(actions.bugAdded({ description: "bugging 2" }))
store.dispatch(actions.bugAdded({ description: "bugging 3" }))
store.dispatch(actions.bugResolved({ id: 1 }))

console.log(store.getState())
```

### Creating Reducers

```js
import { createAction, createReducer } from '@reduxjs/toolkit'

const bugUpdated = createAction("bugUpdated")
console.log(bugUpdated({ id: 1 }))

//Action creators
export const bugAdded = createAction("bugAdded")
export const bugResolved = createAction("bugResolved")
export const bugRemoved = createAction("bugRemoved")

//Reducer
let lastId = 0;


export default createReducer([], {
    //key: value
    //actions: function(event => event handler)
    [bugAdded.type]: (bugs, action) => {
        bugs.push({
            id: ++lastId,
            description: action.payload.description,
            resolved: false
        })
    },

    [bugResolved.type]: (bugs, action) => {
        const index = bugs.findIndex(bug => bug.id === action.payload.id)
        bugs[index].resolved = true;
    },

    [bugRemoved.type]: (bugs, action) => {
        return bugs.filter(bug => bug.id !== action.payload.id)
    }
})


/*
function reducer(state = [], action) {

    switch (action.type) {
        case bugAdded.type:
            return [
                ...state,
                {
                    id: ++lastId,
                    description: action.payload.description,
                    resolved: false
                }
            ]

        case bugRemoved.type:
            return state.filter(bug => bug.id !== action.payload.id)

        case bugResolved.type:
            return state.map(bug =>
                bug.id !== action.payload.id ? bug : { ...bug, resolved: true }
            )

        default:
            return state;
    }
}

export default reducer; 
*/ 
```