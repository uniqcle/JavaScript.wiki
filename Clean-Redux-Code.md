### Structuring Files and Folders

```
 src/
    store/
       feature/
           actions.js
           actionTypes.js
           reducer.js
       auth/
       bugs/
```
```
//ducks pattern 
 src/
    store/
       auth.js
       bugs.js
       project.js
```

### Ducks Pattern

> ```bugs.js```

```js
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

export const bugResolved = id => ({
    type: BUG_RESOLVED,
    payload: {
        id
    }
})

export function bugRemoved(id) {
    return {
        type: BUG_REMOVED,
        payload: {
            id
        }
    }
}


//Reducer
let lastId = 0;

function reducer(state = [], action) {

    switch (action.type) {
        case BUG_ADDED:
            return [
                ...state,
                {
                    id: ++lastId,
                    description: action.payload.description,
                    resolved: false
                }
            ]

        case BUG_REMOVED:
            return state.filter(bug => bug.id !== action.payload.id)

        case BUG_RESOLVED:
            return state.map(bug =>
                bug.id !== action.payload.id ? bug : { ...bug, resolved: true }
            )

        default:
            return state;
    }
}

export default reducer; 
```

> ```configureStore.js```

```js
import { createStore } from 'redux'
import { devToolsEnhancer } from 'redux-devtools-extension'
import reducer from './bugs'

export default function configureStore() {
    const store = createStore(
        reducer,
        devToolsEnhancer({ trace: true })
    );
    return store;
}
```
> ```index.js```
```js
import configureStore from './store/configureStore'
import * as actions from './store/bugs'

const store = configureStore();

store.subscribe(() => {
    console.log('subscribe...')
})

store.dispatch(actions.bugAdded("bugging 1"))
store.dispatch(actions.bugAdded("bugging 2"))
store.dispatch(actions.bugAdded("bugging 3"))
store.dispatch(actions.bugResolved(1))

console.log(store.getState())
```