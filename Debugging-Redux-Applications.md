Redux Dev Tools

```https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd```

```https://github.com/reduxjs/redux-devtools```

> Configuring 

```js
import { createStore } from 'redux'
import reducer from './reducer'

const store = createStore(
    reducer,
    window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__()
);

export default store; 
```

```npm i redux-devtools-extension```
