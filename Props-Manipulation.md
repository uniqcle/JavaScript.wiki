### Props Types


### Props Children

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

