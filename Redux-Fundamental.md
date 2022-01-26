```js
//store
{
  categories: [], //slice
  products: [],   //slice
  cart: {}, 
  user: {}
}
```
```js
function reducer(store){
  //return updated store
  const updated = {...store}
}
```
```npm i redux@4.0```

> Designing the store

```js
[
    {
        id: 1, 
        description: "...", 
        resolved: false
    }, 
    {...},
    {...},
]
```

> Defining the Actions

```js
{
  type: "bugAdded", 
  payload: {
    description: "..."
  }
}

{
  type: "bugRemoved", 
  payload: {
    id: 1
  }
}
```
> Creating a Reducer

 