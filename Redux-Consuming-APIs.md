```js
//pure reducer. No side affects
function reducer(state, action){
	return newState; 
}

//side effects in actionCreator
function actionCreator(){
	return {type: ".."}
}

//thunk
function actionCreator(){
	return function(dispatch, getState){
        ...
	}
}

//thunk
function actionCreator(){
	return (dispatch, getState) => {
        ...
	}
}

const actionCreator = () => {
	return (dispatch, getState) => {
        ...
	}
}

//in one line
const actionCreator = () = (dispatch, getState) => {
	//Call API
	//Resolved: dispatch(success)
	//Rejected: dispatch(error)
}
```