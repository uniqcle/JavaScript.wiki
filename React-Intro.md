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
import { Component } from "react";

import { StrictMode } from "react";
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

class WhoAmI extends Component {
  constructor(props) {
    super(props);
    this.state = {
      years: 39,
      text: "some text",
    };
  }

  nextYear = () => {
    // this.setState({
    //   years: this.state.years + 1,
    // });

    this.setState((state) => ({
      years: state.years + 1,
    }));
  };

  render() {
    const { name, surname } = this.props;

    return (
      <div>
        <h1>
          My name is {name} {surname}, age - {this.state.years}
        </h1>
        <button onClick={this.nextYear}>{this.state.text}</button>
      </div>
    );
  }
}

function App() {
  return (
    <div className="App">
      <StrictMode>
        <Header />
        <WhoAmI
          name={() => {
            return "Andrey";
          }}
          surname={() => {
            return "Anuchkin";
          }}
        />
      </StrictMode>
      <Field />
      <Btn />
    </div>
  );
}

export default App;
```