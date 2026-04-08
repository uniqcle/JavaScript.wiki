Context — это сквозной канал данных внутри React-дерева.

1. Создаёшь: ```createContext()```
2. Раздаёшь: ```<Provider value={...}>```
3. Читаешь: ```useContext()```

> ```Base```

```js
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
 

const initialState = 0;

const reducer = (state = 0, action) => {
  switch (action.type) {
    case "INC": 
      return state + 1; 
    
    default:
      return state; 
  }

 
};

let state = reducer(initialState, { type: "INC" });
state = reducer(state, { type: "INC" });
state = reducer(state, { type: "INC" });
state = reducer(state, { type: "INC" });

console.log(state);

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(
  <React.StrictMode>
    <></>
  </React.StrictMode>
);
```

> ```with JS```

```html
<div  class="jumbotron">
  <h1 id="counter">0</h1>
  <button id="dec" class="btn btn-primary">DEC</button>
  <button id="inc" class="btn btn-primary">INC</button>
    <button id="rnd" class="btn btn-primary">RND</button>
</div>
```

```js
import { createStore } from "redux";

const initialState = { value: 0 };

const reducer = (state = initialState, action) => {
  switch (action.type) {
    case "INC":
      return { ...state, value: state.value + 1 };
    case "DEC":
      return { ...state, value: state.value - 1 };
    case "RND":
      return { ...state, value: state.value * action.payload };
    default:
      return state;
  }
};

const store = createStore(reducer);

const update = () => {
  document.getElementById("counter").textContent = store.getState().value;
};

store.subscribe(update);

const inc = () => {
  return {
    type: "INC",
  };
};

const dec = () => ({ type: "DEC" });

document.getElementById("inc").addEventListener("click", () => {
  store.dispatch(inc());
});

document.getElementById("dec").addEventListener("click", () => {
  store.dispatch(dec());
});

document.getElementById("rnd").addEventListener("click", () => {
  const value = Math.floor(Math.random() * 10);

  store.dispatch({ type: "RND", payload: value });
});
```