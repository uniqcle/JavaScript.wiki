```npm i redux react-redux```

```npm i redux-devtools-extension```

```js
// при создании store
import { composeWithDevTools } from 'redux-devtools-extension'
...
export const store = createStore(rootReducer, composeWithDevTools())
```