### Props Types

```
npm i prop-types@15.6.2
```

```js
import PropTypes from 'prop-types';
...
Pagination.propTypes = {
    itemsCount: PropTypes.number.isRequired,
    pageSize: PropTypes.number.isRequired,
    currentPage: PropTypes.number.isRequired,
    onPageChange: PropTypes.func.isRequired
}

export default Pagination;
```
```https://www.npmjs.com/package/prop-types```

```https://ru.reactjs.org/docs/typechecking-with-proptypes.html```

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

> Передача компонента в качестве ```props```

```js
function App() {
  return (
    <Wrapper>
      <StrictMode>
        <Header />
        <Bootstrap
          left={
            <DynamicGreating color={"primary"}>
              <h2>This is good...</h2>
              <p>Hello, world</p>
            </DynamicGreating>
          }
          right={"Для правой колонки текст"}
        />
...
```
```js
const Bootstrap = (props) => {
  return (
    <Container>
      {props.left}
      {props.right}
...
```

> Прием ```Render Props``` передача ф-ии в компонент

```js
const Message = (props) => {
  return <h2>The counter is {props.counter} </h2>;
};

class Counter extends Component {
  state = {
    counter: 0,
  };

  changeCounter = () => {
    this.setState(({ counter }) => ({
      counter: counter + 1,
    }));
  };

  render() {
    return (
      <>
        <button className={"btn btn-primary"} onClick={this.changeCounter}>
          click me
        </button>
        {this.props.render(this.state.counter)}
      </>
    );
  }
}

function App() {
  return (
    <Wrapper>
      <Counter render={(counter) => <Message counter={counter} />} />
...
```