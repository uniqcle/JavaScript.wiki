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

