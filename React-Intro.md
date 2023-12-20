> ```index.js```

```js
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import App from './App';

const text = "Hello, world!";

const elem = <h1>Hello, world!</h1>;
const elem = React.createElement('h2', { className: 'greeting' }, 'Hello, world!')

const elem = (
  <div>
    <h2>{ text }</h2>
    <input type="text" />
    <button>Click</button>
  </div>
)

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

> ```App.js```

```js
import { Component, StrictMode } from "react";
import "./App.css";

const Header = () => {
  return <h2>Header!</h2>;
};

// const Field = () => {
//   return <input placeholder="Type here" type="text" />;
// };

class Field extends Component {
  holder = "Type here";

  render() {
    //const holder = "Type here";
    const styled = {
      width: "300px",
    };
    return <input placeholder={this.holder} type="text" style={styled} />;
  }
}

function Btn() {
  const res = () => {
    return "Click me";
  };
  return <button>{res()}</button>;
}

function App() {
  return (
    <div className="App">
      <StrictMode>
        <Header />
      </StrictMode>
      <Field />
      <Btn />
    </div>
  );
}

export default App;
```