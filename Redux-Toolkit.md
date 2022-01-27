```https://redux-toolkit.js.org/```

```npm i @reduxjs/toolkit@1.2.5```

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

> redux toolkit заменяет стандартный actions redux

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