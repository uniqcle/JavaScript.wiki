```js
const loggerMiddleware = (store) => (next) => (action) => {
  console.log("action", action);
  action.payload = 3;
  next(action);
};
```
Each of the functions has ```store```, ```next```, and ```action``` as argument.

- ```Store``` is the store instance.

- ```next``` is the next middleware function.

- ```action``` is the dispatched action.

Executing the line of code below will execute the next middleware with dispatched action.

### Dispatching functions

> ```logger.js```

```js
const logger = param => store => next => action => {
    console.log("store", store)
    console.log("next", next)
    console.log("action", action)
    next(action)
}

export default logger; 
```

> ```func.js```

```js
//Thunk
const func = ({ dispatch, getState }) => next => action => {
    if (typeof action === 'function')
        action(dispatch, getState);
    else next(action)
}

export default func; 
```

> ```configureStore.js```

```js
import { configureStore } from '@reduxjs/toolkit'
import reducer from './reducer'
import logger from './middleware/logger'
import func from './middleware/func'

export default function () {
    return configureStore({
        reducer,
        middleware: [
            logger({ destination: "console" }),
            func
        ]
    });

}
```

> ```index.js```

```js
...
const store = configureStore();

store.dispatch((dispatch, getState) => {
    //call an API
    //When the promise is resolved => dispathc()
    //If the promise is rejected => dispathc()
    dispatch(bugAdded({ description: "name" }))
    console.log(getState())
})
```