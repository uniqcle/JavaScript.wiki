Состояние в классовом компоненте описывается как поле класса с именем ```state```, в которое записывается объект с свойствами данного состояния.

В примере ниже, у компонента объявлено состояние с свойствами ```important``` и ```done```. 

```js
import React from 'react';

class ListItem extends React.Component {

	state = {
		important: false,
		done: false
	}

	render() {
		return (
			<li className="todo-item">{this.props.title}</li>
		);
	}
}

<ListItem title="Задача номер раз" />
```

Обращаться к состоянию компонента можно через ```this.state```. Используем состояние чтобы задавать определенные классы для разметки:

```js
class ListItem extends React.Component {

	state = {
		important: false,
		done: false
	}

	render() {

		let classNames = 'todo-item';

		if (this.state.important) {
			classNames += ' important';
		}

		if (this.state.done) {
			classNames += ' done';
		}

		return (
			<li className={classNames}>{this.props.title}</li>
		);
	}
}
```