* [Structuring a Redux Store](https://github.com/uniqcle/JavaScript/wiki/Designing-the-Store#structuring-a-redux-store)
* [Combining Reducers](https://github.com/uniqcle/JavaScript/wiki/Designing-the-Store#combining-reducers)
* [Selectors](https://github.com/uniqcle/JavaScript/wiki/Designing-the-Store#selectors)
* [Memoizing Selectors with Reselect](https://github.com/uniqcle/JavaScript/wiki/Designing-the-Store#memoizing-selectors-with-reselect)

### Structuring a Redux Store

```js
//Objects
{
 1: {id: 1, desc: "", resulved: false}, 
 2: {...}, 
 3: {...} 
}
//more fast
state[1]

//Arrays
[
 1: {id: 1, desc: "", resulved: false}, 
 2: {...}, 
 3: {...} 
]
const idx = state.findIndex(bug => bug.id === 1)
state[idx]

//Both
{
  byId: {
   1: {}, 
   2: {}, 
   3: {}
  }, 
  addIds: [3,1,2]
}

//slices
{
 entities: {
  bugs: [], 
  projects: [], 
  tags: []	
 }, 
 auth: {userId: 1, name: "Uniqcle"}, 
 ui: {
  bugs: {query: "", sortBy: ""}
 }

}
```

### Combining Reducers

> ```configureStore.js```

```js
import { configureStore } from '@reduxjs/toolkit'
import reducer from './reducer'

export default function () {
    return configureStore({
        reducer
    });

}
```

> ```reducer.js```

```js
import { combineReducers } from 'redux'
import entitiesRducer from './entities'

export default combineReducers({
    entities: entitiesRducer
})
```

> ```entities.js```

```js
import { combineReducers } from 'redux'
import bugsReducer from './bugs'
import projectsReducer from '../store_projects/projects'

export default combineReducers({
    bugs: bugsReducer,
    projects: projectsReducer
})
```

> ```projects.js```

```js
import { createSlice } from '@reduxjs/toolkit'
import { createSelector } from 'reselect'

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

// export const getInHandProjects = state =>
//     state.entities.projects.filter(p => p.inHand)

export const getInHandProjects = createSelector(
    state => state.entities.projects,
    projects => projects.filter(p => p.inHand)
)

export const { projectAdded, projectInHand, projectRemoved } = slice.actions;
export default slice.reducer; 
```

> ```index.js```

```js
import configureStore from './store/configureStore'
import { projectAdded, projectInHand, projectRemoved, getInHandProjects } from './store_projects/projects'
import { bugAdded, bugRemoved, bugResolved } from './store/bugs'

const store = configureStore();

const unsubscribe = store.subscribe(() => {
    console.log("store is changing...")
})

store.dispatch(projectAdded({ id: 3 }))
store.dispatch(projectAdded({ id: 4 }))
store.dispatch(projectAdded({ id: 5 }))
store.dispatch(projectAdded({ id: 6 }))
store.dispatch(projectAdded({ id: 7 }))

store.dispatch(projectInHand({ id: 3 }))
//store.dispatch(actions.projectRemoved({ id: 3 }))

store.dispatch(bugAdded({ description: "test1" }))
store.dispatch(bugAdded({ description: "test2" }))
store.dispatch(bugResolved({ id: 1 }))

const unresolvedBugs = store.getState().entities.bugs.filter(bug => !bug.resolved)
const unresolvedProjects = getInHandProjects(store.getState())

console.log(unresolvedProjects)
```

### Selectors

> ```bugs.js```

```js
...
export const getUnresolvedBugs = state =>
    state.entities.bugs.filter(bug => !bug.resolved)
```

> ```index.js```

```js
...
const unresolvedBugs = store.getState().entities.bugs.filter(bug => !bug.resolved)
...
//new
const unresolvedBugs = getUnresolvedBugs(store.getState())
```

### Memoizing Selectors with Reselect

> ```bugs.js```

```js
import { createSlice } from '@reduxjs/toolkit'
import { createSelector } from 'reselect'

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
        },

        bugAssignedToUser: (bugs, action) => {
            const { bugId, userId } = action.payload;
            const index = bugs.findIndex(bug => bug.id === bugId)
            bugs[index].userId = userId;
        }
    }
})

//expensive funtion
// export const getUnresolvedBugs = state =>
//     state.entities.bugs.filter(bug => !bug.resolved)

//Memoization
export const getUnresolvedBugs = createSelector(
    state => state.entities.bugs,
    state => state.entities.projects,
    (bugs, projects) => bugs.filter(b => !b.resolved)
)


export const getBugsByUser = userId => createSelector(
    state => state.entities.bugs,
    bugs => bugs.filter(b => b.userId === userId)
)

export const { bugAdded, bugRemoved, bugResolved, bugAssignedToUser } = slice.actions;
export default slice.reducer;
```
> ```index.js```
```js
store.dispatch(bugAssignedToUser({ bugId: 1, userId: 1 }))

const unresolvedBugs = getUnresolvedBugs(store.getState())
const unresolvedProjects = getInHandProjects(store.getState())

const bugs = getBugsByUser(1)(store.getState())
```