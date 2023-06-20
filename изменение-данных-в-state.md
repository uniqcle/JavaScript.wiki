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