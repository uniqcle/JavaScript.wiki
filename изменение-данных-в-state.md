```js
state = {
	todoData: [
		{ id: 0, title: 'Выпить кофе', important: false, done: false },
		{ id: 1, title: 'Сделать React приложение', important: false, done: true },
		{ id: 2, title: 'Позавтракать', important: true, done: false },
	]
}

// создаем метод, кот. будет менять стейт по заданному id
onToggleImportant = (id) => {
	this.setState(state => {
		//1. Найти индекс задачи в массиве todoData
		const index = state.todoData.findIndex(item => { return item.id === id })

		//2. Сформировать новый {}, но с новым значением important
		const oldItem = state.todoData[index];
		const newItem = { ...oldItem, important: !oldItem.important }

		//3. Формируем новый массив todos внедряя в него новый {} с задачей на тоже место, 
                // где был предшествующий
		const part1 = state.todoData.slice(0, index)
		const part2 = state.todoData.slice(index +1 )
		const newTodoData = [...part1, newItem, ...part2]; 

		// возвращаем нов. объект для установки setState
		return {
			todoData: newTodoData
		}
	})
}
```

<details>
<summary> App.js </summary> 

```js
import React from 'react';

import Header from './Header';
import Search from './Search';
import List from './List';
import Footer from './Footer';

class App extends React.Component {

state = {
	todoData: [
		{ id: 0, title: 'Выпить кофе', important: false, done: false },
		{ id: 1, title: 'Сделать React приложение', important: false, done: true },
		{ id: 2, title: 'Позавтракать', important: true, done: false },
	]
}

// создаем метод, кот. будет менять стейт по заданному id
onToggleImportant = (id) => {
	this.setState(state => {
		//1. Найти индекс задачи в массиве todoData
		const index = state.todoData.findIndex(item => { return item.id === id })

		//2. Сформировать новый {}, но с новым значением important
		const oldItem = state.todoData[index];
		const newItem = { ...oldItem, important: !oldItem.important }

		//3. Формируем новый массив todos внедряя в него новый {} с задачей на тоже место, где был предшествующий
		const part1 = state.todoData.slice(0, index)
		const part2 = state.todoData.slice(index +1 )
		const newTodoData = [...part1, newItem, ...part2]; 

		// возвращаем нов. объект для установки setState
		return {
			todoData: newTodoData
		}
	})
}


	render() {
		return (
			<div>
				<Header />
				<Search />
				<List data={this.state.todoData} onToggleImportant={this.onToggleImportant} />
				<Footer />
			</div>
		);
	}
}


export default App;
```

</details>

<details>
<summary> List.js </summary>

```js
import ListItem from './ListItem';

function List(props) {

	const render = props.data.map((task) => {
		// Пробрасываем дальше во внутренний компонент ч/з св-во onToggleImportant
		return <ListItem key={task.id} task={task} onToggleImportant={props.onToggleImportant} />;
	});

	const emptyList = (
		<li className="todo-item justify-content-center">
			<span className="todo-item-text">Список дел пуст</span>
		</li>
	);

	return <ul className="todo-list">{props.data.length > 0 ? render : emptyList}</ul>;
}

export default List;
```

</details>

<details>
<summary> listItem.js </summary>

```js
import React from 'react';

class ListItem extends React.Component {

	render() {

		let classNames = "todo-item";

		if (this.props.task.important) {
			classNames += " important"
		}

		if (this.props.task.done) {
			classNames += " done"
		}

		return (
			<li className={classNames}>
				<span className="todo-item-text" onClick={this.changeStatusDone} >{this.props.task.title}</span>

				<div className="btn-group">
					<button onClick={() => { this.props.onToggleImportant(this.props.task.id) }} role="button" className="btn btn-outline-dark btn-sm">
						Важное
					</button>
					<button role="button" className="btn btn-outline-danger btn-sm">
						Удалить
					</button>
				</div>
			</li>
		);
	}
}


export default ListItem;
```

</details>