```js
import { useState } from 'react';
import Counter from './Counter'
import Controls from './Controls'


function App() {

	const [counter, setCounter] = useState(0)

	const reset = () => {
		// если основывается на текущем состоянии, передаем ф-ию
		// в качестве параметра текущее значение и отталкиваясь от него
		// раcсчитываем новое
		setCounter(0)
	}

	const increase = () => {
		// если основывается на текущем состоянии
		setCounter(value => {
			return value + 1
		})
	}

	return (
		<div className="App">
			<h1>Counter</h1>
			<Counter counter={counter} />
			<Controls reset={reset} increase={increase} />
		</div>
	);
}
```