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
