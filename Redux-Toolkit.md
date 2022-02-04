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
import { createAction, createReducer } from '@reduxjs/toolkit'

//Action creators
export const bugAdded = createAction("bugAdded")
export const bugResolved = createAction("bugResolved")
export const bugRemoved = createAction("bugRemoved")

//Reducer
...
```

<details>
<summary> createAction change redux action </summary>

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

### Creating Reducers

```js
...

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
```

<details>
<summary>reducer switch/case </summary>

```js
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

</details>

### Creating Slices

> ```bugs.js```

```js
import { createSlice } from '@reduxjs/toolkit'

let lastId = 0;

const slice = createSlice({
    name: 'bugs',
    initialState: [],
    reducers: {
        //actions => action handlers
        bugAdded: (bugs, action) => {
            bugs.push({
                id: ++lastId,
                description: action.payload.description,
                resolved: false
            })
        },

        bugResolved: (bugs, action) => {
            const index = bugs.findIndex(bug => bug.id === action.payload.id)
            bugs[index].resolved = true;
        },

        bugRemoved: (bugs, action) => {
            bugs.filter(bug => bug.id !== action.payload.id)
        }
    }
})

export const { bugAdded, bugRemoved, bugResolved } = slice.actions;
export default slice.reducer;
```

### Calling store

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

<details>
<summary>Project Slice</summary>

> ```configureStore.js```

```js
import { configureStore } from '@reduxjs/toolkit'
import reducer from './projects'

export default function () {
    return configureStore({
        reducer
    });
}
```

> ```projects.js```

```js
import { createSlice } from '@reduxjs/toolkit'

const slice = createSlice({
    name: 'projects',
    initialState: [],
    reducers: {
        projectAdded: (projects, action) => {
            projects.push({
                id: action.payload.id,
                name: action.payload.name,
                inHand: false
            })
        },

        projectRemoved: (projects, action) => {
            //projects.filter((pro) => pro.id == action.payload.id)
            const index = projects.findIndex(p => p.id === action.payload.id);
            if (index !== -1) {
                projects.splice(index, 1);
            }
        },

        projectInHand: (projects, action) => {
            const index = projects.findIndex(p => p.id === action.payload.id)
            projects[index].inHand = true;
        }
    }
})

export const { projectAdded, projectInHand, projectRemoved } = slice.actions;
export default slice.reducer; 
```

> ```index.js```

```js
import configureStore from './store_projects/configureStore'
import * as actions from './store_projects/projects'

const store = configureStore();

const unsubscribe = store.subscribe(() => {
    console.log("store is changing...")
})

store.dispatch(actions.projectAdded({ id: 3 }))
store.dispatch(actions.projectAdded({ id: 4 }))
store.dispatch(actions.projectAdded({ id: 5 }))
store.dispatch(actions.projectAdded({ id: 6 }))
store.dispatch(actions.projectAdded({ id: 7 }))

store.dispatch(actions.projectInHand({ id: 3 }))
store.dispatch(actions.projectRemoved({ id: 3 }))

console.log(store.getState())
```


</details>

 


<details>
<summary> Configuring @reduxjs/toolkit</summary>

> ```index.js```
```js
import store from './reduxsettings/store'
import {Provider} from 'react-redux' //Показывает кому из компонентов давать доступ

ReactDOM.render(
  <React.StrictMode>
    <Provider store={store}>  
    <App />
    </Provider>
  </React.StrictMode>,
  document.getElementById('root')
);
```

> ```reduxsetting/store.js```

```js
import {configureStore} from '@reduxjs/toolkit'; 
import counterReducer from '../Counter/counterSlice'
import myTextReducer from '../DataDesk/mytextSlice'

export default configureStore ({
    reducer: {
        counter: counterReducer, 
        mytext: myTextReducer
    }
})
```

> ```App.js```

```js
import Counter from './Counter/Counter'
import DataDesk from './DataDesk/DataDesk'

function App() {
  return (
    <div className="App">
        <Counter />
        <DataDesk /> 
    </div>
  );
}

export default App;
```

> ```counterSlice.js```

```js
import {createSlice} from '@reduxjs/toolkit'

export const counterSlice = createSlice({
    name: 'counter', //имя хранилища кот. хотим использовать
    initialState: {
        value: 0, 
        text: 'privet'
    },
    reducers: { //ф-ии, кот. доступны для данного хранилища
        increment: state => {
            state.value += 15; 
        }, 
        showConsole : state => {
            state.text = 'hello'
        }
    }

}); 

export const {increment, showConsole} = counterSlice.actions; 
export const selectCount = state => state.counter.value; 
export const selectText = state => state.counter.text; 

export default counterSlice.reducer; 
```

> ```Counter.js```

```js
import React from 'react'
import {useSelector, useDispatch} from 'react-redux'
import {
    increment, 
    selectCount, 
    selectText
} from './counterSlice'

export default function Counter(){
    const count = useSelector(selectCount); 
    const text = useSelector(selectText); 
    const dispatch = useDispatch(); 

    const buttonHandler = () => {
        dispatch( increment() )
    }

    return(
        <>
            <button onClick={buttonHandler}>+</button>
            <h2>{count}</h2>
            <h2>{text}</h2>
        </>
    )
}
```

> ```mytextSlice.js```

```js
import {createSlice} from '@reduxjs/toolkit'

export const mytextSlice = createSlice({
    name: 'mytext', //имя хранилища кот. хотим использовать
    initialState: {
        text: 'mytext data'
    },
    reducers: { //ф-ии, кот. доступны для данного хранилища
        increment: state => {
            state.text += '!'; 
        }, 
        showConsole : state => {
            state.text = 'hello, its my textslice'
        }
    }

}); 

export const {increment, showConsole} = mytextSlice.actions; 
export const selectMytext = state => state.mytext.text; 

export default mytextSlice.reducer; 
```

> ```DataDesk.js```

```js
import React from 'react'
import {useSelector, useDispatch} from 'react-redux'
import {
    selectCount, 
    selectText
} from '../Counter/counterSlice'

import {
    increment, 
    selectMytext
} from './mytextSlice'

export default function DataDesk(){
    const count = useSelector(selectCount); 
    const text = useSelector(selectText); 
    const t = useSelector(selectMytext); 

    const dispatch = useDispatch(); 

    const changeText = () => {
        dispatch( increment() )
    }

    return(
        <>
        <hr/>
        <h1>Data Desk</h1>
            <h2>{count}</h2>
            <h2>{text}</h2>
            <h2 onClick={changeText}>{t}</h2>
        </>
    )

}
```

</details>