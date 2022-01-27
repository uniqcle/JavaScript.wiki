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

### Tracing

```npm i redux-devtools-extension```

```js
import { createStore } from 'redux'
import { devToolsEnhancer } from 'redux-devtools-extension'
import reducer from './reducer'

const store = createStore(
    reducer,
    devToolsEnhancer({ trace: true })
);

export default store; 
```
> ```webpack.config.js```

```js
module.exports = {
  entry: "./src/index.js",
  output: {
    filename: "app.js",
    path: path.resolve(__dirname, "dist")
  },
  devServer: {
    contentBase: path.join(__dirname, "dist"),
    port: 9000
  },
  mode: "development",
  devtools: "source-map"
};
```
