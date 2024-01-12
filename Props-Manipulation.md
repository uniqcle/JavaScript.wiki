### Props Types


### Props Children

> ```Модификация внутренних компонентов```

```js
const DynamicGreating = (props) => {
  return (
    <div className={"mb-3 p-3 border border-" + props.color}>
      {props.children}
    </div>
  );
};

function App() {
  return (
    <Wrapper>
      <StrictMode>
        <Header />
        <DynamicGreating color={"primary"}>
          <h2>This is good...</h2>
        </DynamicGreating>
...
```

> ```Модификация каждого внутреннего компонента```

```js

const DynamicGreating = (props) => {
  return (
    <div className={"mb-3 p-3 border border-" + props.color}>
      {React.Children.map(props.children, (child) => {
        return React.cloneElement(child, {
          className: "shadow p-3 m-3 border rounded",
        });
      })}
    </div>
  );
};

function App() {
  return (
    <Wrapper>
      <StrictMode>
        <Header />
        <DynamicGreating color={"primary"}>
          <h2>This is good...</h2>
          <p>Hello, world</p>
        </DynamicGreating>
...
```

