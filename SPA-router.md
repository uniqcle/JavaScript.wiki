> ```index.html```

```html
...
<nav>
    <a href="/">Главная</a>
    <a href="#/item">Объект</a>
    <a href="#/favourites">Избранное</a>
    <a href="#/bids">Заявки</a>
</nav>


<section id="app"></section>
...
```

> ```app.js```

```js
const HomeComponent = {
    render: function () {
        return `
            <section>Home page</section>
            <p>Lorem ipsum dolor sit, amet consectetur adipisicing elit. Atque optio placeat distinctio quasi rerum qui eaque similique dolor tenetur est aspernatur laboriosam dolorum tempora, aliquid quia accusamus numquam facere nesciunt.</p>
        `;
    }
}

const ItemComponent = {
    render: function () {
        return `
            <section>Объекты</section>
            <p>Lorem ipsum dolor sit amet consectetur, adipisicing elit. Amet quaerat suscipit doloremque possimus sed totam.</p>
        `
    }
}

const FavComponent = {
    render: function () {
        return `
            <section>Избранное</section>
            <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Modi, sint.</p>
        `
    }
}

const BidsComponent = {
    render: function () {
        return `
            <section>Заявки</section>
            <p>Lorem ipsum dolor sit, amet consectetur adipisicing elit. Cupiditate laboriosam officiis quibusdam repudiandae molestias voluptate omnis saepe tempore magni quod!</p>
        `
    }
}

const ErrorComponent = {
    render: function () {
        return `
            <section>Error Component</section>
            <p>Error text</p>
        `;
    }
}

// Маршруты
const routes = [
    { path: '/', component: HomeComponent },
    { path: 'item', component: ItemComponent },
    { path: 'favourites', component: FavComponent },
    { path: 'bids', component: BidsComponent }
]

function findComponentByPath(currentPath, routes) {

    return routes.find(route => {
        return route.path === currentPath
    })
}

//ф-ия роутер, в зависимости от маршрута подставляет нужный компонент
function router() {
    const pathArray = location.hash.split('/')
    console.log("🚀 ~ file: app.js:64 ~ router ~ pathArray:", pathArray)

    let currentPath = pathArray[1];

    currentPath = pathArray[0] === '' ? '/' : pathArray[1];
    currentPath = currentPath === '' ? '/' : currentPath;

    const { component = ErrorComponent } = findComponentByPath(currentPath, routes) || {}

    document.querySelector('#app').innerHTML = component.render();
}

window.addEventListener('load', router);
window.addEventListener('hashchange', router)
```
