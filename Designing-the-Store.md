### Structuring a Redux Store

```js
//Objects
{
 1: {id: 1, desc: "", resulved: false}, 
 2: {...}, 
 3: {...} 
}
//more fast
state[1]

//Arrays
[
 1: {id: 1, desc: "", resulved: false}, 
 2: {...}, 
 3: {...} 
]
const idx = state.findIndex(bug => bug.id === 1)
state[idx]

//Both
{
  byId: {
   1: {}, 
   2: {}, 
   3: {}
  }, 
  addIds: [3,1,2]
}

//slices
{
 entities: {
  bugs: [], 
  projects: [], 
  tags: []	
 }, 
 auth: {userId: 1, name: "Uniqcle"}, 
 ui: {
  bugs: {query: "", sortBy: ""}
 }

}
```