### API 

```js
//pure reducer. No side affects
function reducer(state, action){
	return newState; 
}

//side effects in actionCreator
function actionCreator(){
	return {type: ".."}
}

//thunk
function actionCreator(){
	return function(dispatch, getState){
        ...
	}
}

function actionCreator(){
	return (dispatch, getState) => {
        ...
	}
}

const actionCreator = () => {
	return (dispatch, getState) => {
        ...
	}
}

//in one line
const actionCreator = () = (dispatch, getState) => {
	//Call API
	//Resolved: dispatch(success)
	//Rejected: dispatch(error)
}
```

### Naming conventions for naming actions

```js
//Present
GET_BUGS_REQUEST
GET_BUGS_SUCCESS
GET_BUGS_FAIL

//Past
bugsRequested
bugsReceived
bugsRequestFailed
```
> ```configureStore.js```

```js
import { configureStore, getDefaultMiddleware } from '@reduxjs/toolkit'
import reducer from './reducer'
import logger from './middleware/logger'
import func from './middleware/func'
import toast from './middleware/toast'
import api from './middleware/api'

export default function () {
    return configureStore({
        reducer,
        middleware: [
            ...getDefaultMiddleware(),
            logger({ destination: "console" }),
            //func
            toast,
            api
        ]
    });
}
```

> ```api.js```

```js
import { createAction } from '@reduxjs/toolkit'

export const apiCallBegan = createAction("api/callBegan");
export const apiCallSuccess = createAction("api/callSuccess")
export const apiCallFailed = createAction("api/callFailed")
```

> ```/middleware/api.js```

```js
import axios from 'axios'
import * as actions from '../api'

const api = ({ dispatch }) => next => async action => {
    if (action.type !== actions.apiCallBegan.type) return next(action)

    next(action)

    const { url, method, data, onSuccess, onError } = action.payload;

    try {
        const response = await axios.request({
            baseURL: 'http://localhost:9001/api',
            url,
            method,
            data
        })
        //General
        dispatch(actions.apiCallSuccess(response.data))

        if (onSuccess) dispatch({ type: onSuccess, payload: response.data })

    } catch (error) {
        //General
        dispatch(actions.apiCallFailed(error))
        //Specific
        if (onError) dispatch({ type: onError, payload: error })
    }
}

export default api;
```

> ```index.js```

```js
...
const store = configureStore();

store.dispatch(actions.apiCallBegan({
    url: "/bugs",
    onSuccess: "bugsReceived",
    onError: actions.apiCallFailed.type
}))
```