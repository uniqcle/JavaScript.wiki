```js
const loggerMiddleware = (store) => (next) => (action) => {
  console.log("action", action);
  action.payload = 3;
  next(action);
};
```
Each of the functions has ```store```, ```next```, and ```action``` as argument.

- ```Store``` is the store instance.

- ```next``` is the next middleware function.

- ```action``` is the dispatched action.

Executing the line of code below will execute the next middleware with dispatched action.